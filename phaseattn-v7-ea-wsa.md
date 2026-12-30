# PhaseAttn v7.0 (Gemma 4 31B 256K) — Utility for EvolverAgent (EA) and Weight-Space Architecture (WSA)

**Source post:** https://x.com/unifiedenergy11/status/2138327553890791718  
**Author:** James Jackson (@unifiedenergy11)  
**Date:** 2026-12-30  

## Original Post Summary

A 31-billion-parameter model at full 256K context is supposed to lock out every 24 GB GPU on earth.

Today we cut Google's Gemma 4 31B 256K memory cache from 21.17 GiB down to 2.02 GiB with zero retraining. Total footprint drops to 19.09 GiB. Full 256K now fits inside a single 24 GB consumer GPU.

We found 384 untouched dimensions inside Gemma 4's global layers that were being stored twice. Fused them algebraically into one zero-copy Vulkan buffer for a 1.60x lossless cut before quantization even starts, then paired it with PhaseAttn v7.0.

Live on a Radeon 8060S:

- 22/24 blind Python coding tasks at exact stock FP16 parity, 25.5 seconds faster.
- 10/10 exact needle recall across a wiped-GPU .phasepkt handoff, 9.15x faster, zero re-prefill.
- Global 256K KV down to 0.928 GiB in extreme E8 mode. Zero regression on Qwen4-35B at 1M context.

Everything is open-source with 10 Rust-verified SHA-256 receipts.

**Links:**
- Hugging Face: https://t.co/wMHHSeLnaH (resolves to unifiedenergy11/PhaseGemma4-31B and related)
- GitHub: https://t.co/tQgUK4V6C4 → https://github.com/jacksonjp0311-gif/phase-attn

## Key Technical Details (from repo and related posts)

**Repo:** https://github.com/jacksonjp0311-gif/phase-attn  
**HF models:**
- https://huggingface.co/unifiedenergy11/PhaseGemma4-31B
- https://huggingface.co/unifiedenergy11/PhaseQwen4-35B-A3B

**PhaseAttn core capabilities:**
- Extreme KV cache compression (phase_q3 / phase_q2 / phase_e8 formats; up to ~14x)
- Algebraic K=V fusion for Gemma 4 global layers (384 NoPE dims → single 640-dim zero-copy buffer, 1.60x lossless pre-quant cut)
- `.phasepkt` swarm memory packets (exact KV state handoff, zero re-prefill, high recall)
- PhaseLoRA-E8 (tiny ~0.28% param self-distilled adapter, ~4.8 min training)
- Native llama.cpp Vulkan patches (universal GQA/ISWA support)
- MIT license

**Notable related posts by same author:**
- PhaseAttn introduction and Qwen2.5-7B needle results: https://x.com/unifiedenergy11/status/2137981368399192126
- PhaseAttn v4.0 (swarm .phasepkt + PhaseLoRA): https://x.com/unifiedenergy11/status/2138146796660465770

## Utility Assessment

### For EvolverAgent (EA) — Strongly useful
- Long-context local inference on consumer/edge hardware (fits 256K/1M on 16–24 GB class cards)
- Swarm/agent memory handoff via `.phasepkt` (exact working memory transfer between specialists, zero re-prefill)
- Agentic fidelity under compression (multi-turn tool calls, coding, needle recall)
- Local-first, MIT, llama.cpp Vulkan + Python paths — matches EA's efficiency, multi-agent, and edge goals
- Enables denser agent swarms and longer-horizon evaluation loops on existing hardware (4060 Ti, P4000s, Arc B70, NUC/eGPU, etc.)

### For Weight-Space Architecture / Orchestration (WSA) — Useful as enabling infrastructure
- Primarily runtime KV/attention optimization, not pure weight-space editing
- PhaseLoRA is a lightweight weight adapter that can participate in weight-space work
- Algebraic K=V fusion provides an architecture-level insight
- Makes larger/longer-context models practical to run and iterate on locally, removing the inference bottleneck for weight-space experiments, distillation, and evolutionary trials

**Bottom line:** High value for EA; supporting infrastructure for WSA.

## Integration into EA to Assist WSA Retraining

**Yes — integrate as supporting infrastructure** so EA can more effectively drive WSA-style retraining/evolution loops. It does not replace weight-space methods; it removes inference and multi-agent coordination bottlenecks.

### How it assists WSA retraining loops

| Capability | Benefit |
|------------|---------|
| Extreme KV compression | Larger models / longer contexts during evaluation trials on limited VRAM |
| `.phasepkt` swarm handoff | Exact working-memory transfer between agents (reader → WSA specialist) with zero re-prefill |
| PhaseLoRA-E8 | Cheap, lightweight weight-space primitive that coexists with shared memory |
| Algebraic K=V fusion | Architecture insight usable in structural/weight-space work on hybrid-attention models |
| llama.cpp Vulkan + PEFT paths | Fits existing local stack; lower overhead for production agent loops |

### Practical integration points

1. **Inference backend (preferred for production)**  
   Use the llama.cpp Vulkan patch from the repo. Build with `LLAMA_VULKAN=ON`. Run with flags such as `-ctk phase_q2 -ctv phase_e8` or Gemma-specific `PHASEATTN_GEMMA4_KEQV=1`.

2. **Agent memory / swarm layer**  
   Thin wrapper around `.phasepkt`:
   ```python
   from phase_attn import PhaseAttnCache

   # Agent A
   cache = PhaseAttnCache.from_model(model_a, preset="phase-1.5bit-asym")
   cache.save_packet("agent_a.phasepkt", metadata={"role": "reader", "task": "..."})

   # Agent B (WSA specialist)
   cache_b, info = PhaseAttnCache.from_packet("agent_a.phasepkt", device="cuda")
   # Run B with its own LoRA / weight-space delta — zero re-prefill
   ```

3. **WSA evaluation gate**  
   Evaluate proposed weight-space changes (LoRA, edits, distillation candidates, tiny experts) under PhaseAttn compression so they remain effective in the efficient regime actually deployed.

4. **Hardware notes**  
   - Strong fit for Arc / Vulkan-native paths and 4060 Ti / P4000 cards.  
   - Recent NVIDIA coopmat2 prefill bug was fixed in later patches; use latest if hitting zeroed attention on NVIDIA.

### Recommended starting point
Start with the swarm memory handoff (`.phasepkt`) + llama.cpp Vulkan backend. This alone accelerates multi-agent EA → WSA pipelines by allowing longer-context specialists and exact working-memory transfer on limited VRAM.

---

**Repo structure highlights (from README):**
- `llamacpp/` — Vulkan patches
- `python/phase_attn/` — PhaseAttnCache, PhaseLoRA, .phasepkt
- `paper/` — Technical paper
- Benchmarks and SHA-256 receipts included

All claims are from the author's posts and the public GitHub repository as of 2026-12-30. Verify on target hardware before production use.