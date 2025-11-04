# Why MC/DC Exists  
*Smart compression for a world where RAM still costs money.*

---

## 1. The Context: Memory Is the New Performance Bottleneck
Caching systems haven’t evolved much in 20 years.  
Memcached and Redis were built for a world where:
- CPUs were slow but predictable.  
- RAM was cheap compared to developer time.  
- Compression was “too expensive” to run inline.  

That world no longer exists.  
Today, the limiting factor in most systems isn’t CPU—it’s *memory*.  
Every gigabyte of RAM in AWS, GCP, or Azure costs real dollars per hour and burns real watts.  
If your dataset grows faster than your budget, you’re RAM-bound—not CPU-bound.

---

## 2. The Observation: Compression Was Always the Right Idea—Just in the Wrong Form
Classic caching compression (like Redis’ `rdbcompression` or Memcached’s client-side LZ4) failed because it was too coarse:
- It compressed *every object*, regardless of content.
- It trained *no dictionary*—so each value was compressed in isolation.
- It cost *too many CPU cycles* for *too little gain*.

MC/DC changes that balance.  
It uses **server-side dictionary compression**, where shared patterns—JSON keys, metric names, field prefixes—are compressed once, not a thousand times.  
The result: *10× smaller values, at almost zero incremental CPU cost.*

---

## 3. The Reality: Encryption Makes Some Data Uncompressible—and That’s Fine
Many large-scale systems (Netflix, AWS, financial institutions) encrypt part of their data. Encrypted bytes have maximum entropy; no compressor can help.  
MC/DC doesn’t fight that—it adapts.

It works where compression makes sense:
- **Plaintext structured data** (JSON, logs, configs, metrics)
- **Feature stores and ML caches**
- **Edge deployments and developer environments**
- **Analytics and read-heavy workloads**

And it transparently skips what doesn’t compress well.  
Compression becomes *selective, not ideological.*

---

## 4. The Philosophy: Memory Efficiency Is the Next Sustainability Layer
Every byte you compress:
- Saves money.
- Reduces data movement and I/O.
- Lowers energy use and CO₂ footprint.  

In the “scale down” era of cloud computing, MC/DC offers a simple truth:  
> **The greenest gigabyte is the one you don’t allocate.**

---

## 5. The Vision: Smart, Namespace-Aware Caching
MC/DC is built for selective intelligence:
- **Namespace isolation:** Each key prefix can have its own dictionary.  
- **Hot reload:** New dictionaries can be trained and swapped at runtime.  
- **Transparency:** No client changes required.  
- **Replication-safe:** Works across replicas and Sentinels.

This isn’t another compression flag—it’s *an adaptive memory system.*

---

## 6. Personal Notes — Lessons from Memcarrot
Before MC/DC, we built [**Memcarrot**](https://www.github.com/carrotdata/memcarrot)—a Memcached-compatible server with the same compression core. Technically, it worked beautifully: lower memory use, high performance, and clean design.  
But the market wasn’t ready.  

We tried to promote it, wrote about it, and reached out to the community, but faced skepticism:  
> “Nobody really needs this.”  
> “Compression is too slow.”  

Memcarrot’s biggest obstacle wasn’t technology—it was **trust and recognition**.  
It wasn’t Redis or Memcached; it was “just another cache,” and that label made adoption almost impossible.  
Without traction, we couldn’t raise money. Without funding, we couldn’t hire developers or polish it to production-grade.  
It was a classic *chicken-and-egg* problem.

MC/DC is our way of breaking that loop—  
taking the same proven technology and **embedding it into the ecosystem that already has trust**.  
This time, instead of building another server, we’re upgrading the ones people already use.

---

## 7. The Mission
To bring **data density** and **cost efficiency** to modern caches—without sacrificing simplicity.  
For teams that can’t just “throw more memory” at a problem, MC/DC is the missing layer between raw speed and sustainable scale.

---

### In short:
Redis and Memcached taught us how to go fast.  
Memcarrot proved we could go smaller.  
MC/DC teaches them how to go *farther*—on the same memory.