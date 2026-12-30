# PhaseAttn / CORTEX KV Geometry: Efficiency Impact on James’s Cortex Work and EA/WSA Integrations

**Source post:** https://x.com/unifiedenergy11/status/2138196665924231427  
**Author:** James Jackson (@unifiedenergy11)  
**Related repos:** `jacksonjp0311-gif/phase-attn`, broader CORTEX work (`jacksonjp0311-gif/Cortex`, `cortex-artificial-cognition`)  
**User context:** Weight-space-alchemy- (WSA) research notebook + EvolverAgent (EA) integrations; forked Cortex repo

---

## Summary

**Yes — this makes James’s Cortex work (and the user’s WSA/EA integrations) substantially more compute-efficient, primarily by attacking the working-memory wall.**

The post describes PhaseAttn. It does **not** change the core model weights. It changes the *geometry* of the KV state (the model’s working memory).

---

## What It Actually Does

- A large fraction of RoPE Key energy (reported 57–82% across models) is a stationary pre-RoPE complex carrier wave that inflates high-frequency variance. PhaseAttn unwinds that geometry (co-rotating pre-RoPE gauge + exact NoPE mean subtraction that is softmax-invariant), applies spectral water-filling / isotropic scaling, and packs the residual signal into lattices (including E8).
- Result: strong KV compression (roughly 5–14× depending on format: phase_q3 / phase_q2 / phase_e8 etc.) with high recall fidelity.
- Concrete claim in the post: a 35B model holds ~1M tokens in ~2 GB on a laptop GPU at ~43 tok/s (down from ~25 GB). Agent A can read a large context once, serialize a signed `.phasepkt`, clear the GPU, and hand the exact compressed working memory to a second specialist (even with a different LoRA). The second agent answers without re-reading the original context (zero re-prefill).
- Multi-turn agentic loops (e.g., 16-turn security-audit style runs over tens of thousands of tokens of messy logs) stay coherent where naive low-bit KV collapses.

This is native in llama.cpp Vulkan patches, works with GGUF + LoRA, and has public receipts. It is a drop-in geometric re-encoding of the KV cache, not an offload or paging scheme.

---

## How This Helps Efficiency (and Everything Else)

### 1. Direct Compute / VRAM Efficiency
The same hardware already in use (M4 Pro, P4000s, 4060 Ti, Arc B70 eGPUs, NUC nodes, etc.) can now hold far longer contexts or more concurrent agents without the memory wall forcing shorter windows, aggressive eviction, or cloud rental. Longer evolutionary / research loops, multi-agent deliberation, or specialist organ mounting become practical instead of VRAM-bound.

### 2. Exact Multi-Agent Memory Handoff
The `.phasepkt` (signed, compact, KV-invariant) is the practical enabler for CORTEX-style modular organs and for EA-style colonies/swarms. Specialist agents (different LoRAs, different roles, hierarchical or parallel) can share precise working memory without re-prefilling or quadratic blow-up. This matches the modular “organs” + glass-box inspectable style James has been building, and the specialist decomposition / weight-space passport / packaging work already present in the Weight-space-alchemy- notes and EA integrations. The user has already forked the Cortex repo; this gives that runtime a usable long-horizon memory substrate.

### 3. Local-First Continuity
Working memory stays on the machine as a compact geometric state. No rented context, no API lock, no telemetry. Aligns with the inspectable, receipt-verified, local-only posture of both CORTEX work and the EA/WSA direction.

### 4. Other Practical Gains
- Bandwidth savings sometimes translate to higher effective throughput at long context.
- Asymmetric Key/Value treatment + lattice packing keeps tool-calling and multi-hop fact recall alive where plain low-bit KV dies.
- Compatible with the existing local stack (llama.cpp, GGUF, PEFT) used for distributed EA rigs.

---

## Is It a Memory-Use Breakthrough?

**Yes — specifically a geometric / structural breakthrough in KV working-memory representation and transfer.**

It is not a new base architecture, a training method, or a model-scale claim. It is an inference-time insight into the actual geometry of how attention stores state (carrier waves + variance inflation + lattice packing), turned into practical compression + exact handoff. That is the main bottleneck for long-context agents and multi-agent systems on local hardware.

It also functions as:
- A multi-agent continuity / swarm-memory breakthrough
- An inference-efficiency breakthrough that makes modular CORTEX-style organs + EA evolutionary loops realistic on existing hardware instead of requiring cluster-scale KV

---

## Bottom Line

For everything James is doing with Cortex (modular organs, inspectable local systems, specialist mounting) and for the WSA/EA integrations (weight-space alchemy, specialist adapters, multi-agent packaging, long-horizon local RSI), this removes the dominant practical memory constraint.

It makes longer contexts, exact agent-to-agent memory sharing, and denser use of existing GPUs/eGPUs substantially more efficient. It is primarily a working-memory geometry breakthrough with strong secondary benefits for multi-agent systems and local deployment.

---

*Generated from analysis of the X post, PhaseAttn paper/repo claims, and context of user’s Weight-space-alchemy- + EvolverAgent work. Claims are as stated by the author; independent verification recommended via the published receipts and code.*
