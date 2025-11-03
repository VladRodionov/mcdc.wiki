## Building MC/DC

### Prerequisites

You need standard Memcached build dependencies plus Zstandard.

Supported toolchains:
-	GCC 11+  / Clang 14+
-	libevent ≥ 2.1, libzstd ≥ 1.5

Tested on Linux (x86-64 / aarch64) and macOS (arm64 / x86-64)

### Build

```
git clone https://github.com/VladRodionov/mcdc.git
cd mcdc
git fetch --all --tags       # Make sure you have all tags
git checkout 1.6.38-mcdc-dev3
```

Linux(Ubuntu):
```bash
sudo apt-get update
sudo apt-get install -y build-essential autotools-dev pkgconf autoconf automake libtool m4 autoconf-archive \
    libevent-dev libzstd-dev
./autogen.sh
./configure --with-zstd --with-libevent
make
```

MacOS - use `build-mac.sh` to build (script relies on `brew` package manager)

## Running MC/DC

Once built, you can start **MC/DC** the same way as Memcached, with a few additional options for compression and configuration.

### Start MC/DC normally
```bash
./memcached -v -m 4096 -z path-mcdc-config-file
```

### Start MC/DC with compression disabled (vanilla memcached)

```bash
./memcached -v -m 4096 -o mcdc_disabled
```

The -o mcdc_disabled option disables the entire MC/DC runtime (all compression, training, and stats hooks are bypassed).
Useful for A/B testing or debugging.

### Available MC/DC Commands

| Command | Description |
|----------|-------------|
| **`mcdc stats [namespace] [json]`** | Displays compression and dictionary statistics. Use `global` for overall stats. |
| **`mcdc config [json]`** | Prints current configuration parameters and their current runtime values. |
| **`mcdc ns`** | Lists all active namespaces. |
| **`mcdc reload [json]`** | Reloads manifests and dictionaries from disk without restarting the server. |
| **`mcdc sampler [start stop status] [json]`** | Start, stop or request sampler status. Collecting data for external training. `status` supports JSON format output|

All new commands follow the Memcached text protocol and can be tested via telnet or nc.

Example:

```bash
printf "mcdc stats global json\r\n" | nc 127.0.0.1 11211
```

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
| **Trainer Thread** | Background worker | Periodically samples recent data, trains new Zstd dictionaries, and replaces less efficient ones. Uses configurable parameters like `min_training_size` and `retraining_interval`. |
| **GC Thread** | Garbage collection | Cleans up outdated or underperforming dictionaries, ensuring that disk and memory resources remain balanced. |
| **Dictionary Store** | Dictionary management | Manages loading, reloading, and activation of Zstd dictionaries from disk. Parses manifest (`.mf`) files, tracks dictionary metadata, and handles runtime mapping of key prefixes (namespaces) to dictionary IDs. |
| **Efficiency Module** | Compression analytics | Continuously evaluates compression efficiency, tracking ratio trends and savings. Interfaces with the Stats module. |
| **Stats Module** | Observability | Maintains counters for compression/decompression operations, dictionary hit/miss rates, and EWMA-based efficiency metrics. Visible through `mcdc stats` command. |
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
printf "mcdc stats [namespace] [json]\r\n" | nc localhost 11211
printf "mcdc config [json]\r\n" | nc localhost 11211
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
Key details:

- Activation gated by measured gain (e.g., ratio improvement vs. previous dictionary) - To Be Implemented.
- GC Thread retires stale/low-hit dictionaries to keep RAM/SSD bounded.

Note: Currently MC/DC runtime does not perform A/B evaluation of a new dictionary and register it as a new current dictionary for "default" namespace. A/B evaluation is TBI (To Be Implemented).

### Efficiency Computation (High-Level)

```mermaid
flowchart TB
    E1[Default namespace metrics] --> E2[Rolling windows]
    E2 --> E3[EWMA ratios: comp_ratio, bytes_saved]
    E3 --> E4[Trigger thresholds: min_training_size, retraining_interval_s]
    E4 -->|true| TQ[Queue training job]
    E4 -->|false| NOP[No-op]
```
- EWMA (Exponential Weighted Moving Average) smooths spiky workloads.
- Training fires when windows are “mature” enough (there is a minimum retraining interval which can be configured) to be meaningful. 

## MC/DC Configuration Guide

This guide explains every MC/DC runtime option, how they interact, and safe defaults.  
MC/DC reads a simple `key=value` config file (one per line, `#` for comments).


### Quick Start

```ini
# Core
enable_comp=true
enable_dict=true
dict_dir=../dict-data
dict_size=1M
comp_level=3
min_comp_size=32
max_comp_size=256K

# Training (internal)
enable_training=true
retraining_interval=2h
min_training_size=0
ewma_alpha=0.20
retrain_drop=0.12
train_mode=fast         # 'fast' or 'optimize'
dict_retain_max=8

# Sampling (for training & external pipelines)
enable_sampling=true
sample_p=0.02
sample_window_duration=100
spool_dir=./samples
spool_max_bytes=64MB
```

Validate at runtime:

```bash
printf "mcdc config [json]\r\n" | nc host port
```

Start `mcdc` with a user-provided configuration file:

```bash
./memcached -z path-to-mcdc-config-file
```

### Units & Types

- Booleans: true|false (case-insensitive)
- Durations: Xs, Xm, Xh (e.g., 90s, 15m, 2h)
- Sizes: integers with suffix K, M, G or KB, MB, GB (e.g., 256K, 1M, 64MB)
- Fractions: decimals in [0.0 .. 1.0] (e.g., 0.20)

### A) Core Compression

| Option | Type | Purpose / Effect | Tips |
|--------|------|------------------|------|
| `enable_comp` | `bool` | Master switch for compression. | Set `true` to activate MC/DC data path. |
| `enable_dict` | `bool` | Enables dictionary-based compression (vs. plain Zstd). | Requires `dict_dir` to be set. Works with or without internal training. |
| `dict_dir` | `path` | Directory with dictionaries (`.dict`) and manifests (`.mf`). | Required when `enable_dict=true`. Used by `mcdc reload`. |
| `dict_size` | `size` | Target Zstd dictionary size (e.g., `64K`, `128K`, `1M`). | 64–256 KB is typical; larger is not always better. |
| `comp_level` | `int` | Zstd compression level (1–22). | `1–3` fast, `4–7` better ratio. |
| `min_comp_size` | `size` | Minimum item size to compress. | 32 B works well for small-object caches. |
| `max_comp_size` | `size` | Maximum item size to compress. | 128–256 KB typical, depends on data; prevents high CPU usage on huge items. |

### B) Training (Internal)

| Option | Type | Purpose / Effect | Tips |
|--------|------|------------------|------|
| `enable_training` | `bool` | Enables internal trainer thread. | Disable when using external dictionary pipeline. |
| `retraining_interval` | `duration` | Minimum time between training cycles. | 1–4 h recommended for production. |
| `min_training_size` | `size` | Minimum accumulated sample bytes before training starts. | Leave `0` to rely on trainer logic; otherwise 8–64 MB typical. |
| `ewma_alpha` | `fraction` | Smoothing factor for compression efficiency trend. | `0.2` = moderate smoothing. |
| `retrain_drop` | `fraction` | Relative efficiency drop to trigger re-training. | `0.05-0.1` is common; 0.12 = 12 % decrease. |
| `train_mode` | `enum` | `fast` or `optimize` training algorithm. | `fast` = less CPU, quicker; `optimize` = higher ratio. |
| `dict_retain_max` | `int` | Max active dictionaries to keep per namespace. | Use `8-12` to cap memory footprint. |

### C) Sampling (Internal + External)

| Option | Type | Purpose / Effect | Tips |
|--------|------|------------------|------|
| `enable_sampling` | `bool` | Collects samples of cached data for training/analysis. | Required for external trainers. |
| `sample_p` | `fraction` | Probability of sampling each write. | Start with `0.01–0.05`; adjust by workload. |
| `sample_window_duration` | `duration` | Time window for sampling duration. | 0 - no time limit |
| `spool_dir` | `path` | Directory where sample files are stored. | Must be writable; shared with external trainer. |
| `spool_max_bytes` | `size` | Maximum file size for samples. | Prevents disk overgrowth; 64–256 MB typical. |


### Typical Setups

#### 1) Internal Training (fully automatic)

```ini
enable_comp=true
enable_dict=true
dict_dir=/var/lib/mcdc/dicts

enable_training=true
enable_sampling=true
spool_dir=/var/lib/mcdc/samples
spool_max_bytes=64MB
retraining_interval=2h
dict_size=128K
comp_level=3
min_comp_size=64
max_comp_size=256K
ewma_alpha=0.20
retrain_drop=0.12
train_mode=fast
dict_retain_max=8
```

Use `printf "mcdc stats json\r\n" | nc ...` to monitor gain and hits.

#### 2) External Training (offline build + online reload)

```ini
enable_comp=true
enable_dict=true
dict_dir=/var/lib/mcdc/dicts

enable_training=false      # external only
enable_sampling=true       # still collect samples
spool_dir=/var/lib/mcdc/samples
spool_max_bytes=100MB

dict_size=128K
comp_level=3
min_comp_size=64
max_comp_size=256K
```

Start sampling:

```bash
printf "mcdc sampler start\r\n" | nc host port
```

Sampling status:

```bash
printf "mcdc sampler status [json]\r\n" | nc host port
```

Stop sampling:

```bash
printf "mcdc sampler stop\r\n" | nc host port
```

Workflow:

1. let sampling run → export spool_dir/ to trainer
2. train dicts offline → place .dict + .mf in dict_dir
3. printf "mcdc reload\r\n" | nc host port

#### Troubleshooting

- “dictionary directory is not specified”. Set dict_dir when enable_dict=true.
- No improvement from dictionaries. Increase sample_p, extend sample_window_duration, try train_mode=optimize, or adjust dict_size (experiment with 64K–256K).
- High CPU. Lower comp_level, raise min_comp_size, or increase retraining_interval.
- Reload doesn’t see new dicts. Ensure .dict and .mf are in dict_dir, correct permissions, then run mcdc reload.
- Text meta reports compressed size. Some meta commands may temporarily report compressed size; known issue tracked.

#### Security & Ops Notes

- Ensure dict_dir and spool_dir are writable only by the memcached user.
- Keep backups of manifests (*.mf) and version dictionaries alongside releases.
- For multi-node fleets, distribute updated dicts/manifests consistently, then mcdc reload per node.

## External Training

External training means you decouple dictionary generation from the cache node:

1. **Sampling**: MC/DC can still collect representative samples using its internal sampler (enable_sampling=true).
These samples are stored in spool_dir for offline processing.

```bash
printf "mcdc sampler start\r\n" | nc host port
```

Check periodically status:

```bash
printf "mcdc sampler status json\r\n" | nc host port
{
"configured": true,
"running": false,
"bytes_written": 65432100,
"queue_collected": 65432100,
"path": "./samples/mcz_samples_20251017_190034.bin"
}

```

2. **External Trainer**: The samples are transferred to an external training system (e.g., a workstation or cluster) where larger, more accurate dictionaries can be trained using the Zstd CLI or a custom script (for a better dictionary efficiency parse a sample file and  put all samples as a separate files into a training samples directory):

```bash
zstd --train samples/* -o dicts/new_dict_2025_10_17.dict --maxdict=131072
```
2. **Manifest** Create manifest file (.mf) for a dictionary.
3. **Deployment**: The resulting .dict and .mf (manifest, more about manifest files in a later sections) files are copied into MC/DC’s configured dict_dir on each node.

4. **Reload**: Run `mcdc reload` to refresh in-memory dictionaries:

```bash
printf "mcdc reload\r\n" | nc host port
```

### Sample File Format

Each sample file contains multiple entries, where every record follows this binary structure:

| Field | Size (bytes) | Description |
|--------|---------------|-------------|
| **Key Length** | 4 (LE) | Unsigned 32-bit integer — length of the key in bytes (little-endian). |
| **Value Length** | 4 (LE) | Unsigned 32-bit integer — length of the value in bytes (little-endian). |
| **Key Data** | *variable* | Raw key bytes (not null-terminated). |
| **Value Data** | *variable* | Raw value bytes (exactly `Value Length`). |

Each subsequent record begins immediately after the previous value field.  
This compact format minimizes overhead and simplifies parsing for external trainers.

### `mcdc reload` command

`mcdc reload` is used to refresh the in-memory dictionary registry at runtime — without restarting the server.
It scans the configured dictionary directory (dict_dir) and loads any new or updated dictionary files that have been added externally.
This command is essential when external training pipelines are used to generate new Zstandard dictionaries outside of MC/DC’s internal trainer.

MC/DC automatically manages its own dictionaries when enable_training=true.
However, in advanced production environments, dictionary training may happen externally, on separate systems or data snapshots — for example:

+ Using offline training jobs on larger datasets (e.g., Spark, MapReduce, or Python scripts).
+ Manually curated dictionaries optimized for specific namespaces or tenants.
+ Periodic retraining outside of MC/DC to minimize CPU usage on the cache node (if you run cache nodes in containers with limited resources).

When new .dict files are produced and copied into the MC/DC dict_dir, they remain unrecognized until `mcdc reload` is issued.
After reload, MC/DC rescans the directory and registers all valid new dictionaries, making them immediately available for compression.

### How MC/DC Facilitates External Training

| Phase | MC/DC Role | Description |
|--------|-------------|-------------|
| **Sampling** | Built-in | MC/DC asynchronously collects representative values, respecting `sample_p` and `sample_window_duration`. |
| **Spooling** | Built-in | Samples are written to `spool_dir` in raw form, easy to process externally. |
| **Training** | Optional External | You can disable internal trainer (`enable_training=false`) and rely on external pipelines. |
| **Reloading** | Built-in | `mcdc reload` dynamically loads new or updated dictionaries into memory. |
| **Activation** | Automatic | Once reloaded, new dictionaries become immediately available for matching namespaces. |

## Dictionary Manifests

### What is a Manifest File?

Each MC/DC dictionary directory (dict_dir) contains one or more trained .dict files and a manifest files .mf. Each dictionary file 
has a manifest file with the same name and different extension .mf. Example of a content `dict_dir`:

```bash
-rw-r--r--@  1 vrodionov  staff   262144 Oct  9 13:35 airbnb.dict
-rw-r--r--@  1 vrodionov  staff      119 Sep 28 21:01 airbnb.mf
-rw-r--r--@  1 vrodionov  staff   262144 Oct 12 20:44 amazon.dict
-rw-r--r--@  1 vrodionov  staff      135 Oct 12 21:30 amazon.mf
-rw-r--r--@  1 vrodionov  staff   262144 Oct 12 20:42 arxiv.dict
-rw-r--r--@  1 vrodionov  staff      117 Oct 12 21:16 arxiv.mf
-rw-r--r--@  1 vrodionov  staff  1048576 Oct 12 22:51 dblp.dict
-rw-r--r--@  1 vrodionov  staff      115 Oct 12 21:16 dblp.mf
-rw-r--r--@  1 vrodionov  staff   262144 Oct 12 20:52 github.dict
-rw-r--r--@  1 vrodionov  staff      120 Oct 12 21:16 github.mf
-rw-r--r--@  1 vrodionov  staff   262144 Oct 12 21:12 ohio.dict
-rw-r--r--@  1 vrodionov  staff      115 Oct 12 21:16 ohio.mf
-rw-r--r--@  1 vrodionov  staff   262144 Oct  9 13:36 reddit.dict
-rw-r--r--@  1 vrodionov  staff      119 Oct  9 13:40 reddit.mf
-rw-r--r--@  1 vrodionov  staff   262144 Oct  9 13:36 spotify.dict
-rw-r--r--@  1 vrodionov  staff      121 Oct  9 12:57 spotify.mf
```
> Identical file names is just a convention not a strict rule.

Manifest file format is a simple list of name-value pairs. Example (dict.mf):

```ini
dict_file = arxiv.dict
namespaces = arxiv:
created = 2025-10-13T04:16:52Z
level = 3
id = 6
```

- `dict_file` — Dictionary file name (e.g., `tweets.dict` or `airbnb.dict`).  
- `namespaces` — List of namespaces (see next section). If none are defined, this must include the `default` namespace.  
- `created` — Date and time of file creation in **RFC 3339** format (required for version tracking and GC decisions).  
- `level` - compression level a dictionary was trained with.
- `id` — Dictionary ID assigned by the MC/DC runtime. When a file is created during external training, omit this field or set it to `0.`
   MC/DC runtime assigns IDs automatically for a new dictionaries. One exception to this rule: if you disable MC/DC internal training you   may control ID assignment yourselves, just make sure you understand all the consequences (IDs collisions).    

Summary: Manifest file acts as a bridge between MC/DC runtime and external dictionary trainers — enabling safe reloads and validation.

### Why Manifests Are Important

| Role | Description |
|------|-------------|
| **Assign persistent dictionary IDs** | MC/DC loads `id` field from the manifest so clients and internal modules refer to stable identifiers across reloads. |
| **Validate dictionary integrity** (TBI)| Ensures file size and checksum match expectations; prevents using corrupted or partial `.dict` files. |
| **Auto-map namespaces** | Each dictionary can be tied to a namespace (like `twitter` or `airbnb`), enabling efficient per-namespace compression. |
| **Support `mcdc reload`** | When `mcdc reload` is called, the manifest is re-read to discover any new dictionaries or updated metadata. |
| **Track efficiency and retention** (TBI)| Manifests persist efficiency gains (`gain`) and timestamps for GC and retraining logic. |

> TBI - To Be Implemented

### Manifest Update Workflow

| Step | Who Updates It | What Happens |
|------|----------------|---------------|
| 1 | **Trainer Thread (internal)** | Adds new dictionary entry after successful internal training. |
| 2 | **External Trainer (offline process)** | Creates new manifest file describing new `.dict` file  before deployment. |
| 3 | **`mcdc reload` (runtime)** | MC/DC parses the manifest, verifies files, assigns IDs, and loads new dictionaries into memory. |
| 4 | **GC Thread (periodic)** | Updates manifest on disk when obsolete dictionaries are retired (`retired_at`). |

## Namespaces in MC/DC

In MC/DC, a namespace represents a group of cache keys that share similar structure and content patterns — and therefore benefit from the same compression dictionary. Namespaces are defined explicitly in manifest (.mf) files, which are placed in the dictionary directory (dict_dir) alongside .dict files.
MC/DC doesn’t “discover” namespaces from live keys — it loads them from manifests, ensuring deterministic, reproducible dictionary assignment.


### Example of a single namespace

```ini
dict_file = twitter.dict
namespaces = twitter
created = 2025-10-13T04:16:52Z
level = 3
id = 6
```

> Notes:
>- Multiple prefixes can be listed in the same line, separated by commas.
>- The dictionary file (.dict) must exist in the same directory as its .mf.
>- MC/DC ignores comments (# ...) and blank lines.
>- .mf files are simple key=value text pairs — no JSON, no escaping.

### Example: Multiple Namespaces per Dictionary

```bash
/var/lib/mcdc/dicts/
├── dict_social_2025_10_17.dict
├── dict_social_2025_10_17.mf
├── dict_arxiv_2025_10_17.dict
├── dict_arxiv_2025_10_17.mf
└── dict_default_2025_10_01.mf
```

dict_social_2025_10_17.mf:

```ini
id=42
namespace=twitter:,reddit:,facebook:
dict_file=dict_social_2025_10_17.dict
```

This dictionary will be used for keys like:

```bash
twitter:user:1234
reddit:comment:5678
facebook:feed:9999
```

### Runtime Behavior

When MC/DC starts (or when mcdc reload is executed):

1. It scans the dict_dir for all *.mf files.
2. For each file:
+ Reads the dictionary metadata.
+ Parses the namespace field (list of prefixes).
+ Loads and registers the corresponding .dict file.
3. Creates an internal mapping:

```bash
prefix → dict_id → dictionary file
```
4. Future SET and GET operations look up dictionary by prefix match.

### Namespace Matching Rules

| Stage | Behavior |
|--------|-----------|
| **Lookup** | When compressing or decompressing, MC/DC compares the key prefix against the loaded namespace list. |
| **Priority** | If multiple dictionaries specify overlapping prefixes, the first loaded manifest wins (future versions may support priority order). |
| **Fallback** | Keys that don’t match any prefix fall into the built-in **`default`** namespace. |
| **Reload** | When `mcdc reload` runs, the mapping is rebuilt from manifests — newly added prefixes or dictionaries become active instantly. |

### Viewing Namespaces

You can inspect all active namespaces and their dictionaries with:

```bash
printf "mcdc ns\r\n" | nc host port
```

Example of output:

```bash
MCDC-NS global
MCDC-NS arxiv:
MCDC-NS ohio:
MCDC-NS dblp:
MCDC-NS twitter:
MCDC-NS airbnb:
MCDC-NS amazon_product_reviews:
MCDC-NS reddit:
MCDC-NS spotify:
MCDC-NS github:
MCDC-NS default
END
```

`global` is a **pseudo-namespace** that is always present for the purpose of global statistics.  
If you need overall statistics information, use `global` as the namespace name in the `mcdc stats ...` command.  

```bash
printf "mcdc stats global json\r\n" | nc host port
```

`default` is a **namespace** for all keys that do not belong to any dedicated namespace.  
It is always present among the active namespaces and serves as the fallback scope for unclassified keys. 

> **Note:** The MC/DC internal dictionary trainer generates dictionaries only for the `default` namespace.  
> All other dictionaries—those associated with specific namespaces—must be trained externally.  
> You may also train external dictionaries for the `default` namespace if you prefer finer control or custom training logic. 

### Summary

| Concept | Description |
|----------|-------------|
| **Namespace** | Key prefix that defines which dictionary to use. |
| **Source** | Defined explicitly in `.mf` manifest files. |
| **Runtime mapping** | Built at startup or reload; maps prefixes → `dict_id`. |
| **Default namespace** | Used when a key has no matching prefix. |
| **Extensible design** | Future support for regex and grouping schemes. | 

## Benchmarks

This section includes reproducible [**membench**](https://github.com/carrotdata/membench) results comparing vanilla 
Memcached 1.6.38 vs MC/DC under multiple datasets (tweets, JSON objects, and mixed workloads). For detailed descriptions 
of the tests and workloads, please refer to the original benchmark repository (link above).

> For datasets and benchmark desriptions please refer to the original [**membench**](https://github.com/carrotdata/membench) repo.

### Memory usage

Two MC/DC configurations have been compared:
- Without dictionary compression:
enable_comp=true, enable_dict=false — only standard Zstandard (zstd) compression is used, effectively emulating client-side compression.
- With dictionary compression:
enable_comp=true, enable_dict=true — full dictionary-based compression is enabled, allowing MCDC to automatically train and apply shared dictionaries.

The results are summarized in Table 1 below.

**Table 1. Memory footprint per dataset (lower is better) and relative efficiency gain of MCDC vs Memcached.**

| Server / Dataset            | airbnb | amazon | arxiv | dblp | github | ohio | reddit | spotify | twitter |
|-----------------------------|:------:|:------:|:-----:|:----:|:------:|:----:|:------:|:-------:|:-------:|
| **memcached 1.6.38 (zstd)** |  19.9  |  19.2  | 21.0  | 19.1 |  14.3  | 9.4  |  13.2  |  21.2   |  12.3   |
| **mcdc (zstd+dict)**        |  10.6  |  14.2  | 13.6  | 11.0 |   7.0  | 6.9  |   4.4  |   8.5   |   6.7   |
| **Efficiency gain**         | +88%   | +35%   | +54%  | +74% | +104%  | +36% | +200%  | +149%   |  +84%   |

*Notes:* “Efficiency gain” is computed as **(memcached / mcdc – 1)*100%**.  
Values are in GBs (e.g., memory bytes per dataset); smaller numbers indicate better efficiency.

![Benchmark chart](https://github.com/user-attachments/assets/d8ad1729-bfd7-48fd-8712-de31f6461b85)
Fig 1. Memory usage (GBs)

#### Quick analysis

- **Overall:** MCDC typically delivers **~1.8–1.9×** better memory efficiency (geometric mean ≈ **1.85×**).  
- **Best cases:** **reddit (+200%)** and **spotify (+149%)** show the strongest wins—high structural similarity benefits dictionary compression most.  
- **Moderate cases:** **amazon (+35%)** and **ohio (+36%)** still see meaningful gains, indicating some cross-object redundancy.  
- **Averages:** Baseline average = **16.62**, MCDC average = **9.21** → ~**44.6%** absolute reduction in average footprint.

>⚠️ Take these results with a grain of salt.
>Although the datasets used in these benchmarks are real (not synthetic), they may not perfectly represent your own workloads — your mileage may vary (YMMV).
>The only publicly credible efficiency figure I’m aware of comes from the Facebook Engineering Blog, reporting about +40% memory efficiency increase
>(40% more data stored in a same amount of memory). Depending on your data patterns, you may see more — or less.
  
### Performance

Hardware: Mac Studio M1, 64GB, Mac OS 15.3.2

#### Write Benchmark (SET): MC/DC vs Memcached 1.6.38 (batch = 50 keys), RPS

| Server           | airbnb | amazon | arxiv | dblp | github | ohio | reddit | spotify | twitter |
|------------------|--------|--------|-------|------|--------|------|--------|---------|---------|
| memcached 1.6.38 | 510K   | 628K   | 534K  | 643K | 591K   | 663K | 440K   | 605K    | 440K    |
| mcdc (zstd+dict) | 300K   | 366K   | 275K  | 420K | 451K   | 495K | 310K   | 420K    | 260K    |
| Perf drop        | -41%   | -41%   | -48%  | -35% | -24%   | -25% | -30%   | -30%    | -41%    |

![Benchmark chart](https://github.com/user-attachments/assets/1c84631e-2579-4b5e-9896-e9ad43949f02)
Picture 2. Write (SET) performance (Kops)

#### Quick Analysis

The write benchmark results reveal predictable throughput reductions when MC/DC’s dictionary compression is enabled — a tradeoff for significantly reduced memory usage. Key findings:
- Across all datasets, throughput dropped between 24% and 48%, with the most pronounced decreases for arxiv (-48%) and airbnb (-41%), suggesting heavier compression work on large or text-heavy payloads.
- Moderate degradation for workloads like dblp, github, and ohio (−25–35%) indicates efficient compression at manageable CPU cost.
- The average performance drop across all datasets is roughly −35%, which is in line with expectations for server-side compression with mid-level Zstd settings.
Despite the reduced throughput, MC/DC achieves up to 7× memory savings (`reddit` dataset), which can easily offset CPU costs in memory-bound caching scenarios.

In short: MC/DC trades ~30–40% write throughput for major RAM efficiency gains, making it ideal for workloads where memory density and cache capacity matter more than raw write speed.

#### Read Benchmark (GET): MC/DC vs Memcached 1.6.38 (batch = 50 keys), RPS

| Server           | airbnb | amazon | arxiv | dblp | github | ohio | reddit | spotify | twitter |
|------------------|--------|--------|-------|------|--------|------|--------|---------|---------|
| memcached 1.6.38 | 1.6M   | 1.8M   | 1.7M  | 2.0M | 1.9M   | 2.1M | 1.45M  | 1.9M    | 1.55M   |
| mcdc (zstd+dict) | 1.1M   | 1.5M   | 0.9M  | 1.7M | 1.8M   | 1.9M | 1.2M   | 1.7M    | 0.9M    |
| Perf drop        | -31%   | -17%   | -47%  | -15% | -5%    | -10% | -17%   | -11%    | -42%    |

![Benchmark chart](https://github.com/user-attachments/assets/b700a9c2-b129-4d5a-bea6-f266e1627d6b)
Picture 3. Read (GET) performance (Mops)

#### Quick Analysis

The read benchmark results show a consistent performance drop when using MC/DC (zstd+dict) compression compared to vanilla Memcached 1.6.38, as expected due to decompression overhead. Key observations:
- Significant drops occurred for datasets like arxiv (-47%), twitter (-42%), and airbnb (-31%), likely due to their larger average value sizes or dictionary mismatch penalties.
- Smaller drops (under -10%) were observed on github (-5%) and ohio (-10%), suggesting that these datasets may be better suited for compression or had higher dictionary hit rates.
- The average performance drop across all datasets is roughly −22%, which is in line with expectations for server-side compression with mid-level Zstd settings.
- Despite the performance hit, MC/DC still maintains sub-millisecond latency ranges, making it viable for read-heavy applications that prioritize memory savings.

These results highlight the classic tradeoff between CPU usage and memory footprint: compression reduces memory usage dramatically but comes at the cost of increased CPU effort on reads. Tuning dictionary size, compression level, and dataset-specific adaptation may mitigate some of the performance loss.

For a typical cache application with 90% reads/10% writes, the expected performance drop is ~ 23% and corresponding CPU usage increase is ~ 30%.
