## System Design

MC/DC extends Memcached with dictionary-based compression, enabling higher memory efficiency with minimal overhead.
It adds a lightweight background subsystem that continuously monitors data patterns, trains new compression dictionaries, and optimizes resource usage — all without interrupting normal cache operations.

### Architecture Overview

Below is a simplified diagram showing how the main MC/DC components interact inside the Memcached runtime:

```mermaid
flowchart TD

  %% --- MC/DC first so B1 belongs here ---
  subgraph MCDC_Core["MC/DC Core Engine"]
    B1[Compression / Decompression]
    B2[Efficiency Module]
    B3[Stats Module]
    B4[GC Thread]
    B5[Trainer Thread]

    B1 --> B2
    B1 --> B3
    B2 --> B3
    B1 --> B4
    B1 --> B5
    B5 --> B3
  end

  subgraph Memcached_Core["Memcached Core"]
    A1[Network Threads]
    A2[Item Storage Engine]
    A1 -->|GET/SET requests| A2
  end

  subgraph Support_Modules["Support Modules"]
    D1[Dictionary Store]
    E1[Stats API]
  end

  %% Internal links within support modules
  B5 -->|Trains dictionaries from samples| D1
  B4 -->|Reclaims old or low-efficiency dicts| D1
  B3 -->|Reports compression ratio, memory savings| E1

  %% Cross-subgraph links (placed AFTER subgraphs so nodes don't get mis-assigned)
  A2 -.->|Hooks| B1
  E1 -->|Visible via CLI commands| U1[User / Admin]
  D1 -->|Reload via CLI command| U1 
```


### Core Components


| **Component** | **Role** | **Description** |
|----------------|----------|-----------------|
| **Core Engine** | Data path | Integrates compression/decompression logic directly into Memcached’s item storage layer. Intercepts `set`, `get`, `replace`, `add`, etc  commands. |
| **Trainer Thread** | Background worker | Periodically samples recent data, trains new Zstd dictionaries, and replaces less efficient ones. Uses configurable parameters like `min_training_size` and `retraining_interval_s`. |
| **GC Thread** | Garbage collection | Cleans up outdated or underperforming dictionaries, ensuring that disk and memory resources remain balanced. |
| **Dictionary Store** | Dictionary management | Manages loading, reloading, and activation of Zstd dictionaries from disk. Parses manifest (`.mf`) files, tracks dictionary metadata, and handles runtime mapping of key prefixes (namespaces) to dictionary IDs. |
| **Efficiency Module** | Compression analytics | Continuously evaluates compression efficiency, tracking ratio trends and savings. Interfaces with the Stats module. |
| **Stats Module** | Observability | Maintains counters for compression/decompression operations, dictionary hit/miss rates, and EWMA-based efficiency metrics. Visible through `mcz stats` command. |
| **Integration Hooks** | Memcached link points | MC/DC integrates into the Memcached protocol handlers, storage engine/extstore, and slab allocator. Compression hooks are invoked transparently during item allocation and I/O. |

### Threading Model

MC/DC introduces two persistent background threads:

- Trainer Thread: Handles sample aggregation and dictionary generation.
- GC Thread: Reclaims obsolete dictionaries and performs lightweight maintenance.

Both run asynchronously and use atomic state sharing with the core compression engine, avoiding locks on the main I/O path.


### Lifecycle of a data

The lifecycle of compressed data follows this sequence:
+ Incoming item (set) → Compressed via latest dictionary.
+ Dictionary miss → Fallback to standard Zstd compression.
+ Trainer thread → Collects samples → Builds next dictionary generation.
+ Efficiency module → Tracks compression ratio, updates stats.
+ GC thread → Cleans up low-performing or outdated dictionaries.


### Observability

You can inspect MC/DC state at runtime using:

```bash
printf "mcdc stats json\r\n" | nc localhost 11211
printf "mcdc config json\r\n" | nc localhost 11211
printf "mcdc ns\r\n" | nc localhost 11211
```

### Request Flow: SET (Write Path)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant N as Memcached Net Thread
    participant S as Storage/Items
    participant E as MC/DC Core Engine
    participant D as Dictionary Store
    participant T as Trainer Thread
    participant M as Stats Module

    C->>N: SET key, value, flags, ttl
    N->>E: compress_if_enabled(value)
    E->>D: dict = select_best_dictionary(ns, size)
    alt dictionary available
        E->>E: zstd_compress_with_dict(value, dict)
        E-->>S: store compressed blob (+ MCZ header)
        M-->>M: incr(compressed_ok)
    else fallback path
        E->>E: zstd_compress(value)  (no dict)
        E-->>S: store compressed blob
        M-->>M: incr(dict_miss_fallback)
    end
    par sampling
        E-->>T: push_sample(ns, value_metadata)
    and stats
        E-->>M: record(size_in,size_out,ratio,ns)
    end
    N-->>C: STORED
```

Notes:

- MC/DC stores compressed values (with a tiny MCZ header in Memcached `item` header containing method/dict id).
- Samples are queued to the Trainer Thread asynchronously; no write-path stalls.

### Request Flow: GET (Read Path)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant N as Memcached Net Thread
    participant S as Storage/Items
    participant E as MC/DC Core Engine
    participant D as Dictionary Store
    participant M as Stats Module

    C->>N: GET key
    N->>S: locate item
    S-->>E: item blob (+ MCZ header)
    alt value is dictionary-compressed
        E->>D: dict = get_dict_by_id(header.dict_id)
        E->>E: zstd_decompress_with_dict(blob.payload, dict)
        E-->>N: value (text adds CRLF, binary does NOT)
        M-->>M: incr(decomp_ok)
    else plain zstd (no dict) or uncompressed
        E->>E: decompress_or_passthrough()
        E-->>N: value
        M-->>M: incr(decomp_plain_or_bypass)
    end
    N-->>C: VALUE (text: flags+bytes+CRLF, binary: flags as extras, no CRLF)
```

### Dictionary Lifecycle (Train → Activate → GC)

```mermaid
flowchart TB
    %% Define top-down flow
    subgraph Observe["Observe & Sample"]
        S1["Efficiency Module (EWMA)"]
        S2["Sampler → Collect values"]
        S1 --> S2
    end

    subgraph Train["Trainer Thread"]
        T1["Build Training Set"]
        T2["Train New Zstd Dict"]
        T3{"Gain ≥ threshold?"}
        T1 --> T2 --> T3
    end

    subgraph Activate["Activate & Serve"]
        A1["Register Dictionary (dict_id)"]
        A2["Use in Compression / Decompression"]
        A1 --> A2
    end

    subgraph GC["Garbage Collection"]
        G1["Scan for Old Dicts"]
        G2["Quarantine / Retire"]
        G1 --> G2
    end

    %% Cross-stage flow
    S2 --> T1
    T3 -->|Yes| A1
    T3 -->|No| G2
    A2 --> G1
```

Note: Currently MC/DC runtime does not perform A/B evaluation of a new dictionary and register it as a new current dictionary for "default" namespace. This feature is TBI (To Be Implemented).

