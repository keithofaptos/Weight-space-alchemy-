# SLMCoach: Context-Adaptive LM-Head Caching with Cross-Turn Reuse  
**arXiv:2612.49216** (accepted ICLR 2027)  
Authors: Shih-Hsuan Chiu, Ming-Syan Chen (National Taiwan University)

**Reference Link:**  
https://arxiv.org/abs/2612.49216  
https://arxiv.org/pdf/2612.49216  
https://arxiv.org/html/2612.49216v1

---

## Abstract (own-words summary)

Small language models are attractive for private, low-latency edge deployment, but the vocabulary-sized LM-head is a major memory and data-movement bottleneck. Existing vocabulary-reduction methods treat each query independently and therefore miss the strong temporal locality that exists in multi-turn dialogue (the same tokens keep reappearing across turns).  

SLMCoach formulates the *cross-turn LM-head caching* problem and solves it with a context-adaptive cache. It maintains a small, budget-constrained set of LM-head rows resident on the GPU, ranks candidate rows by a utility that combines offline prevalence, online recency, query relevance, and a residency bonus, and only transfers the rows that are missing. On MultiWOZ 2.2 the method cuts the LM-head footprint by ~99.2 %, peak GPU memory by ~51.5 %, and LM-head data movement by ~7.5× while preserving response fidelity.

---

## Core Technical Ideas

### Problem
In a multi-turn session the model repeatedly needs only a small, overlapping subset of the vocabulary. Loading the full LM-head (or re-selecting rows from scratch every turn) wastes H2D bandwidth and GPU memory.

### SLMCoach Components
1. **Dialogue-specific base vocabulary**  
   Offline profiling extracts residual output tokens (tokens that appear in the response but not in the serving context). These are turned into a service-conditioned prior.

2. **Context- and reuse-aware ranking**  
   Utility of a vocabulary row \(v\) combines:
   - global / service prevalence
   - recency-weighted frequency inside the current session
   - pointwise mutual information between query tokens and residual outputs
   - a residency bonus if the row is already in the previous cache

3. **Budgeted incremental cache management**  
   - Mandatory rows (special tokens, service-critical tokens, recently reused tokens) are always kept.  
   - Remaining budget is filled by the highest-utility candidates.  
   - Only the delta (rows present in the new set but absent from the previous cache) is transferred.  
   - Eviction removes the lowest-utility rows when the budget is exceeded.

The policy is causal: the cache for turn \(k\) depends only on dialogue history, the current query, and the previous cache.

### Reported Results (MultiWOZ 2.2)
- LM-head rows reduced from 262 144 → 2 048 (99.2 % footprint reduction)
- Peak GPU memory 0.575 GiB → 0.2785 GiB (51.5 % reduction)
- LM-head data movement 2.50 MiB/query → 0.3343 MiB/query (~7.5×)
- Fidelity (BERTScore, ROUGE-L, exact recovery, etc.) matched or slightly better than query-isolated baselines (VocabTailor, static vocabulary pruning)

No official code repository is linked in the paper.

---

## Integration Analysis with Weight-space-alchemy- Repo

**Repo:** https://github.com/keithofaptos/Weight-space-alchemy-

The repository is a living collection of markdown unrolls focused on:
- structural weight-space connectomics
- expert → specialist decomposition
- modular organs (CORTEX-style)
- Looped weight-space programming
- PEFT / spectral editing and versioning
- progressive integration of papers into EvolverAgent / RSI workflows

### Fit

| Dimension                        | WSA Repo Emphasis                          | SLMCoach                                      | Integration Strength |
|----------------------------------|--------------------------------------------|-----------------------------------------------|----------------------|
| Primary goal                     | Mapping, editing, modularization, RSI     | Temporary row residency for inference         | Low–Medium          |
| Treatment of weights             | Structural analysis + permanent/versioned edits | Dynamic selection of existing rows (no weight change) | Medium (row-level) |
| Edge / local deployment          | Present (“smaller and wiser”, resource notes) | Explicitly designed for edge SLMs            | High                |
| Multi-turn / agent loops         | Agent and EA workflows appear              | Explicit multi-turn dialogue reuse            | Medium              |
| Novelty relative to existing notes | —                                        | Systems optimization, not alchemy/connectomics | Additive            |

### Practical Takeaway
SLMCoach is useful as a **deployment / runtime layer** for the small models, specialists, or distilled students produced by WSA work—especially on edge nodes or inside multi-turn agent loops. It does not introduce a new weight-space research primitive (no new editing method, no connectomics, no modular organ, no weight writing).  

If added to the repo, the natural home is a short deployment/efficiency note rather than a full alchemy unroll.

**Bottom line:**  
- **Yes** for practical edge efficiency on models you already generate.  
- **No** as a core weight-space alchemy technique.

---

## Suggested Placement (if you decide to keep a note)

- New file name idea: `SLMCoach_Edge_LMHead_Cache_Deployment_Note.md`  
- Cross-link from any existing “smaller and wiser” or edge-deployment unrolls.  
- Optionally mention it as a post-specialist or post-distillation runtime optimization.

---

*Generated 2027-01-01. Analysis based on the public Weight-space-alchemy- repository and the SLMCoach paper.*
