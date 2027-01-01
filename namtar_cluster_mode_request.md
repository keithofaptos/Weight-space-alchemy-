# Request to James: Lightweight Cluster / Distributed Mode for Namtar

Hey James — Namtar is already perfect for the pure-CPU, master-weight-free, receipted GGUF cuts.

I have a rack of mostly-CPU nodes (shared NFS/NAS for the GGUF shards). Could you add a lightweight **cluster / distributed mode** so the cut work can be farmed out?

## What would be most useful

- **Shard-aware or tensor-aware splitting**  
  Ability to run `namtar cut` (or the library equivalent) on a subset of shards or a subset of residual-stream writers, writing a partial `.namtar.diff` + SHA-256 receipt.

- **Simple head/worker pattern**  
  Either:
  - CLI flags like `--shards 2,3` or `--layers 10-20` or `--tensor-list file.txt`, plus a small coordinator that collects and verifies the partial receipts, **or**
  - MCP tools that already let an agent request “process these shards/tensors and return the receipt.”

- **Shared-filesystem friendly**  
  Assume the GGUFs live on a common mount; workers just write their diffs/receipts into a results directory. No requirement for Ray/Dask unless you already like it.

- Keep everything else the same: pure NumPy, 0 extra VRAM, bit-exact rollback, 6-Gate crucible still applies to the final assembled result.

## Main workloads

- Multi-shard models (like the 35B MoE)
- Multi-trial evolutionary search (many directions / alphas / gears in parallel)

Experiment-level parallelism already helps; shard- or tensor-level would let the whole rack contribute to a single large cut.

Happy to test on the rack and send receipts if that helps. Thanks for cooking on this — the geometry + receipt design is excellent.
