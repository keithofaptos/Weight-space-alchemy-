# paper SymbioteAi
## Verbatim Full Thread Unroll + Raw Dump
### Source: X Thread by @unifiedenergy11 (James Jackson)
### Date: December 18, 2026
### Main Post ID: 2134040059267711349
### Conversation ID: 2134040059267711349

---

## FULL X THREAD (Verbatim)

### Post 1 (Main) - ID: 2134040059267711349
**Author:** James Jackson (@unifiedenergy11)  
**Timestamp:** Fri, 18 Dec 2026 21:36:13 GMT  
**Engagement:** Likes=68, Reposts=6, Quotes=2, Replies=5, Bookmarks=58, Views=2275  
**Bio:** Digital Alchemist | Architect of inspectable local AI organs and cybernetic control systems | Former USMC 0311 | Building production-grade governed memory  
**Avatar:** https://pbs.twimg.com/profile_images/2130615615912112128/qbXFC-MT.jpg  

**Content:**  
We just connected three completely different frozen AI models (a 55.5B Qwen4 MoE, a 1.5B Qwen2.5, and a 130M zero-attention Mamba) across shared frozen math organs and a sandboxed Python VM, and let them teach each other with zero human labels.Without changing a single base weight, the 1.5B and 130M models upgraded the 55.5B giant solo from 89.6% to 100.0% (250/250) on official Google BBH web_of_lies and 45.0% to 86.7% on unseen wild prose, surpassing both of its smaller teachers. 

And together, the triad hit 75.93% across all 27/27 official Google BBH tasks with zero thinking tokens (+12.2 pp over 55.5B Think-256) and 84.0% on official Meta AI CRUXEval-I open Python while cutting heavy 55.5B calls by 33%.SymbioteAI v1.0, Paper X, and all 28 checkpoints are open-source and live on Hugging Face. Charts & receipts below 🧵👇

---

### Post 2 - ID: 2134040758051016906
**Author:** James Jackson (@unifiedenergy11)  
**Timestamp:** Fri, 18 Dec 2026 21:38:59 GMT  
**Engagement:** Likes=3, Reposts=0, Quotes=0, Replies=1, Bookmarks=1, Views=276  

**Content:**  
Everything built and verified on one ROG Flow Z13 laptop (0 base weight edits, 0 benchmark training leakage, 0.000000 bits full-vocab chat KL):

1] Super-Additive Inference (Proofs 3 & 4):ALL 27/27 official Google BBH (N=1,350, 0 CoT): Mamba 46.5% | 55.5B Base 57.3% | 1.5B 58.0% | 55.5B Think-256 63.7% | 55.5B Solo 70.4% -> SymbioteAI Triad 75.93% (0.71% quiet FP). On object_counting, the triad hits 76.0%, beating every single member alone (58% / 60% / 70%).
Official Meta AI CRUXEval-I (real arbitrary Python, N=100): 1.5B drafts K=8 parallel candidate inputs through Organ 16, solving 28% with zero 55.5B calls and handing live execution counterexamples to 55.5B -> 84.0% (+11.0 pp over 55.5B solo at 73.0%) with 33% fewer 55.5B calls.

Cross-Species Immune System (Qwen 1.5B Attention vs Mamba 130M SSM inside identical frozen cores): 94.42% accuracy when they agree vs 48.19% when they disagree (+46.2 pp gap, 0.8722 zero-label AUROC, 76.1% errors caught).

2] Bi-Directional Anti-Collapse Co-Training (Proofs 1 & 2, 0 human labels):Forward (55.5B -> 1.5B & Mamba): Frozen-core referee rejected 54/180 (30%) broken 55.5B paraphrases before training. Sockets jumped +23.3 pp (1.5B) and +25.0 pp (Mamba) on unseen wild prose.

Reverse (1.5B + Mamba -> 55.5B SOLO): Transformer == SSM consensus filtered unlabeled stories at 98.79% precision and soft-KL distilled back into 55.5B's sensory socket, taking 55.5B alone to 250/250 on BBH web_of_lies and 86.7% on unseen wild prose.

Paper X: https://t.co/x7vQJ4U0Xx v1.0 (87.5 MB, 28 .pt checkpoints): https://t.co/J8tNAUzITk & 101-check CPU verifier:

---

### Post 3 - ID: 2134043949333721190
**Author:** James Jackson (@unifiedenergy11)  
**Timestamp:** Fri, 18 Dec 2026 21:51:40 GMT  
**Engagement:** Likes=2, Reposts=0, Quotes=0, Replies=1, Bookmarks=1, Views=216  

**Content:**  
Honest limits (published verbatim in Paper X Section 6):Bi-directional co-training (Proofs 1 & 2) is end-to-end on the Z_2 witness organ first (Slot 3); scaling it to pointer-based tracking and open multi-file code is SymbioteAI v2.0.

Mamba-130M had a minor -0.8 pp (2/250) dip on BBH web_of_lies while gaining +25.0 pp on unseen wild stories.

Solo 1.5B socket confidence scored 0.8755 AUROC vs 0.8722 combined; cross-species disagreement's edge is zero-threshold binary triggering (0.8060) and 3-species majority voting.

Independent third-party GPU reproduction is welcome. Every checkpoint, pre-registered threshold, and SHA-256 receipt is live and verifiable on CPU in one command (python run_symbiote.py --verify --inspect --demo).

---

### Post 4 - ID: 2134050588346187799
**Author:** James Jackson (@unifiedenergy11)  
**Timestamp:** Fri, 18 Dec 2026 22:18:03 GMT  
**Engagement:** Likes=2, Reposts=0, Quotes=0, Replies=1, Bookmarks=0, Views=146  

**Content:**  
Small, different architectures are not just cheap approximations of big ones. When pinned to shared mathematical ground truth, a 36x smaller native-tap Transformer (1.5B) and a 427x smaller Zero-Attention SSM (130M Mamba) become an error detector, a parallel experiment harness, and a reverse teacher that genuinely improves a 55.5B model even when the giant later runs completely alone.

---

### Post 5 - ID: 2134051183387869608
**Author:** James Jackson (@unifiedenergy11)  
**Timestamp:** Fri, 18 Dec 2026 22:20:25 GMT  
**Engagement:** Likes=2, Reposts=0, Quotes=0, Replies=2, Bookmarks=0, Views=136  

**Content:**  
What We Just Proved: Organ-Refereed Symbiotic Co-Training

Instead of mutating giant base weights, you treat pretrained models (55.5B MoE, 1.5B Dense, 130M Mamba) as frozen pretrained substrates and train only tiny (1 to 5 MB) perception sockets around shared frozen mathematical and code-execution organs:

Zero Base Weight Edits (0.000000 bits forgetting): Base models stay 100% frozen. All learning lives in tiny swappable sensory sockets guarded by Law 18 OOD hyperspheres.

Incorruptible Referee Prevents Collapse: A frozen mathematical core or sandboxed Python VM sits between the models. When 55.5B writes messy natural language to teach 1.5B and Mamba-130M, the referee throws out broken paraphrases (30% rejected before a single gradient step runs).

Truly Bi-Directional (Small -> Big AND Big -> Small, Zero Human Labels): Because different architectures see different things (1.5B native deep-tap + Mamba-130M zero-attention cross-check vs 55.5B linguistic breadth), the smaller models filter unlabeled data via cross-species consensus (98.79% precision) and soft-KL distill back into the 55.5B giant's socket, upgrading 55.5B solo past both of its own smaller teachers.

Laptop-Scale Cost: Our entire bi-directional co-training loop across three species (55.5B, 1.5B, 130M) took 22 minutes on a single laptop GPU instead of an H100 cluster, and every upgraded socket is a 2 MB file you can verify, version, or roll back instantly.

---

### Post 6 - ID: 2134052086862205245
**Author:** James Jackson (@unifiedenergy11)  
**Timestamp:** Fri, 18 Dec 2026 22:24:00 GMT  
**Engagement:** Likes=1, Reposts=0, Quotes=0, Replies=1, Bookmarks=1, Views=120  
**Media:** https://pbs.twimg.com/media/HZ2tDupXYAAFgrh.jpg  

**Content:**  
https://t.co/WcdSAOejXE

---

### Post 7 - ID: 2134074303754731711
**Author:** James Jackson (@unifiedenergy11)  
**Timestamp:** Fri, 18 Dec 2026 23:52:17 GMT  
**Engagement:** Likes=1, Reposts=0, Quotes=0, Replies=0, Bookmarks=1, Views=60  
**Media:** https://pbs.twimg.com/media/HZ3BO3WXwAEuzbC.jpg  

**Content:**  
https://t.co/eQR1QbdnZF

---

### Reply - ID: 2134084833148338259
**Author:** Federal SI (@FederalSI)  
**Timestamp:** Sat, 19 Dec 2026 00:34:08 GMT  
**Engagement:** Likes=1, Reposts=0, Quotes=0, Replies=0, Bookmarks=0, Views=15  
**Bio:** GPUs over ARs  

**Content:**  
Absolute Giga

---

## KEY LINKS (Resolved / Expanded)

- Paper X: https://jacksonjp0311-gif.github.io/cortex-artificial-cognition/symbiotic-artificial-cognition.html
- Hugging Face Package (v1.0, ~87.5 MB, 28 .pt checkpoints): https://huggingface.co/unifiedenergy11/SymbioteAI
- GitHub / CORTEX Repository: https://github.com/jacksonjp0311-gif/cortex-artificial-cognition
- Verification Command (CPU, one command): `python run_symbiote.py --verify --inspect --demo`
- Short links from thread: https://t.co/x7vQJ4U0Xx (Paper X), https://t.co/J8tNAUzITk (HF), https://t.co/moZCE9jEzq (verifier)

---

## PAPER X FULL CONTENT (Extracted Verbatim from https://jacksonjp0311-gif.github.io/cortex-artificial-cognition/symbiotic-artificial-cognition.html)

# SymbioteAI v1.0: Multi-Species Symbiotic Artificial Cognition Across Shared Frozen Algebraic and Execution Organs | CORTEX Paper X (v67.0)

[CORTEX PAPER X · v67.0](index.html)

CORTEX Research Program · Paper X (SymbioteAI v1.0; Release v67.0.0) · December 18, 2026 · 4 Pre-Registered Proofs (5/5 STRONG_PASS) · 101/101 Offline Checks

# SymbioteAI v1.0: Multi-Species Symbiotic Artificial Cognition Across Shared Frozen Algebraic and Execution Organs

**James Jackson** ( [@unifiedenergy11](https://x.com/unifiedenergy11) ) · Independent Researcher, CORTEX Open Research Laboratory

Tenth Paper in the CORTEX Series · Flagship Launch: unifiedenergy11/SymbioteAI (v1.0) · Release v67.0.0 · MIT License

> “Standard AI-teaching-AI hits two structural walls: a one-way teacher ceiling where a small student never teaches the giant anything back, and model collapse where fluent teacher hallucinations poison student weights. SymbioteAI breaks both walls by anchoring three completely different neural species (a 55.5B sparse MoE Transformer, a 1.5B dense native deep-tap Transformer, and a 130M zero-attention Mamba SSM) across shared frozen algebraic cores and an AST-audited Python VM. The frozen organs act as an incorruptible mathematical referee between the hosts. Across two pre-registered phases (0 base weight edits, 0 human labels, 0 benchmark leakage, 0.000000 bits chat KL), all three species emerge strictly stronger solo, the 55.5B giant surpasses both of its smaller teachers after zero-label reverse soft-KL distillation (89.6% → 100.0% across all 250 official Google BBH web_of_lies and 45.0% → 86.7% on unseen wild prose), and the coupled triad reaches 75.93% across ALL 27/27 official Google BBH at zero thinking tokens and 84.0% on official Meta AI CRUXEval-I while cutting heavy 55.5B calls by 33.0%.”

Abstract: CORTEX Paper X (SymbioteAI v1.0; Release v67.0.0)

Paper IX formalized the single-host **Neural CPU + Algebraic Coprocessor Architecture (NCPU-1.0)** , lifting quantized `55.5B Qwen4` to `70.44%` across all `27/27` official Google BBH subtasks with `0` thinking tokens while also exposing two fundamental single-host limits: (1) **Law 19B** , where an in-distribution synthetic BIOS probe allowed an overfit socket ( `PosetCSP` ) to pass audit and regress on unseen BBH phrasing; and (2) an asymmetric sensory gap where a `36x` smaller native-tap host ( `Qwen2.5-1.5B` ) achieves `100.0%` on six BBH algebraic tasks where quantized HTTP-pooled `55.5B` lags, whereas `55.5B` dominates quiet semantic world knowledge ( `66.0%` vs `36.1%` ) and open-ended code synthesis.

Here we introduce **SymbioteAI v1.0** ( `cortex_lab/symbiote_bus.py` , `cortex_lab/symbiote_cotrain.py` , and the lightweight public Hugging Face package [unifiedenergy11/SymbioteAI](https://huggingface.co/unifiedenergy11/SymbioteAI) ), interconnecting three distinct neural architectures across shared frozen algebraic cores ( `CoreDiff = 0.0` ) and **Organ 16** ( `SandboxedPythonExecCoprocessor` ). Pre-registered thresholds were sealed in `data/symbiote_v1_preregistered.json` prior to execution; all five proof gates across all four scientific proofs achieved **STRONG_PASS** :

* **Proof 1 (Forward Mutualism, 55.5B → 1.5B & Mamba-130M, 0 human labels):** 55.5B rewrote 180 frozen Z_2 traces into messy natural-language reports; our deterministic Anti-Collapse Referee rejected 54/180 (30.0%) drifted/broken paraphrases before any gradient ran. Fine-tuning ONLY the sensory sockets lifted 1.5B solo from 58.3% → 81.7% (+23.3 pp) and Mamba-130M solo from 53.3% → 78.3% (+25.0 pp) on 60 strictly held-out unseen-domain wild stories while maintaining 100.0% ( 1.5B ) and 96.4% ( Mamba ) on ALL 250 official BBH web_of_lies at 0.000000 bits chat KL.
* **Proof 2 (Reverse Mutualism, 1.5B + Mamba → 55.5B SOLO via Ocyroe Soft-KL, 0 human labels):** On 320 unlabeled witness stories, Transformer-vs-SSM agreement filtered 247/320 (77.2%) consensus targets at 98.79% offline audit precision with 247/247 1-to-1 clause alignment. Distilling 1.5B 's soft clause logits ( SoftDistributionDistiller , inspired by Ocyroe arXiv:2612.26162 Sec 3.2, T=2.0, lam=0.7 ) upgraded **55.5B SOLO** from 89.60% → 100.00% (250/250, +10.40 pp) on official Google BBH web_of_lies ( 84.0% → 100.0% on the v66B 50-question slice) and from 45.0% → 86.7% (+41.7 pp) on unseen wild stories, surpassing both its Hard-Label control ( 85.0% ) and both of its smaller teachers ( 81.7% and 78.3% ) at 0.000000 bits 248K chat KL.
* **Proof 3 (Cross-Species Immune System, Qwen 1.5B Attention vs Mamba 130M SSM, N=650):** Decoding identical BBH Covered-13 prompts into identical frozen cores yielded 0.8722 zero-label error-detection AUROC (pure binary Qwen != Mamba alarm: 0.8060 ), separating Agreed questions ( 484/650 , **94.42% accuracy** ) from Disagreed questions ( 166/650 , **48.19% accuracy** ) by **+46.23 pp** and capturing **76.1%** of all primary errors with zero labels.
* **Proof 4A (Super-Additive ALL 27/27 Official Google BBH, N=1,350, 0 CoT):** Automated **Law 19C OOD-Paraphrased BIOS** cured Law 19B with zero BBH data (auto-bypassing Slot 9 where 1.5B dropped to 16.7% and Qwen<->Mamba agreement dropped to 25.0% ). The coupled 3-species triad reached **75.93%** macro accuracy at 0 thinking tokens ( +18.67 pp vs 55.5B Base Direct 57.26% , +12.23 pp vs 55.5B Think-256 63.70% , +5.49 pp vs 55.5B NCPU-1.0 Solo 70.44% , Quiet FP = 0.71% , 32/32 chat at 0.000000 bits KL), and outperformed EVERY single species solo on object_counting ( 76.0% vs 58%/60%/70% ) via 3-species disagreement voting ( 62 escalations, 16 hard errors rescued).
* **Proof 4B (Super-Additive Official Meta AI CRUXEval-I, N=100, Ocyroe Parallel Candidate Tree):** 1.5B drafted K=8 parallel candidate inputs verified instantly by ParallelTreeOrgan16Verifier , solving **28/100 (28.0%) with ZERO 55.5B calls** and passing verified runtime discrepancy traces to 55.5B on misses, lifting overall accuracy to **84.0%** ( +11.0 pp over solo 55.5B + Organ 16...

## 6. Honest Limits & Explicit Boundaries

* **Scope of Bi-Directional Co-Training:** Proofs 1 and 2 were validated end-to-end on the Z_2 epistemic witness-chain organ ( Slot 3 ) across 250 official Google BBH questions and 60 synthetic unseen-domain wild stories. Extending automated anti-collapse co-training across all 16 organs (especially pointer-based S_inf tracking and open-ended multi-file code synthesis) is scheduled for SymbioteAI v2.0 .
* **Solo Confidence vs Cross-Species Disagreement:** On Covered-13 BBH, solo 1.5B continuous socket confidence achieved 0.8755 AUROC vs 0.8722 for combined cross-species disagreement. Cross-species disagreement's unique advantages are parameter-free binary triggering ( 0.8060 AUROC with zero thresholds) and multi-species consensus voting.
* **Tiny Retention Dip on Mamba-130M:** During Proof 1 forward co-training, Mamba-130M gained +25.0 pp on unseen wild stories while showing a -0.8 pp (2-question) dip on BBH web_of_lies ( 97.2% → 96.4% ).
* **Multi-Host Runtime Footprint:** Running all three species locally requires hosting Qwen4-55.5B (GGUF) alongside lightweight 1.5B (~3 GB) and 130M (~260 MB) weights; our Hugging Face repo unifiedenergy11/SymbioteAI ships as a lightweight (~50 MB) symbiotic package referencing those base hosts rather than duplicating 30.64 GiB GGUF shards.

## 7. Flagship Release ( `unifiedenergy11/SymbioteAI v1.0` ) & Verification

Every artifact, trained socket across all three species, frozen shared core, SHA-256 receipt, and offline verifier ships in two synchronized open repositories:

* **Living Multi-Species Package (Tag v1.0):** https://huggingface.co/unifiedenergy11/SymbioteAI ( python run_symbiote.py --verify --inspect --demo )
* **CORTEX Research Repository (v67.0.0, Check #101):** github.com/jacksonjp0311-gif/cortex-artificial-cognition ( cortex verify passes 101/101 offline checks)
* **Sealed Experiment Receipts:** data/symbiote_v1_preregistered.json , data/symbiote_v1_phase1_inference.json (SHA 01dfef424f35 ), data/symbiote_v1_phase2_cotrain.json (SHA b1fe9a16cfdf )

---

## HUGGING FACE MODEL CARD (Extracted from https://huggingface.co/unifiedenergy11/SymbioteAI)

# SymbioteAI (`v1.0`): Multi-Species Symbiotic Artificial Cognition

**Author:** James Jackson ( [@unifiedenergy11](https://x.com/unifiedenergy11) ) | **Paper X Monograph:** [Symbiotic Artificial Cognition (CORTEX v67.0.0)](https://jacksonjp0311-gif.github.io/cortex-artificial-cognition/symbiotic-artificial-cognition.html) | **Companion Single-Host Lab:** [unifiedenergy11/CORTEX](https://huggingface.co/unifiedenergy11/CORTEX)

## What Is SymbioteAI?

Standard "AI teaching AI" hits two structural walls: a one-way teacher ceiling (small students never improve large teachers) and model collapse (teacher hallucinations poison student weights). **SymbioteAI** breaks both walls by interconnecting three architecturally distinct frozen neural species across a **Shared Frozen Organ Bus (Algebraic Cores + Organ 16 AST-Audited Python VM)**:

| Node | Base Host (Referenced, Not Duplicated) | Scale | Role in SymbioteAI v1.0 | Base Edits / Chat KL |
| --- | --- | --- | --- | --- |
| **AI-A** | [unifiedenergy11/CORTEX](https://huggingface.co/unifiedenergy11/CORTEX) ( Qwen4-35B-A3B-Q4_K_M , MoE) | 55.5B | Quiet semantic Neural CPU ( 66.0% ), Law 18 OOD MPU ( 0.71% FP), wild-prose teacher (Proof 1), CRUXEval-I escalator | 0 / 0.000000 bits |
| **AI-B** | Qwen/Qwen2.5-1.5B-Instruct (Dense GQA) | 1.54B ( 36x smaller) | Native deep-tap algebraic specialist ( 6x 100.0% BBH), Ocyroe K=8 parallel tree drafter, soft-KL reverse teacher (Proof 2) | 0 / 0.000000 bits |
| **AI-C** | state-spaces/mamba-130m-hf (Pure SSM, 0 Attention) | 129M ( 427x smaller) | Architecturally orthogonal cross-species auditor inside identical frozen cores ( CoreDiff = 0.0 ), zero-label immune alarm (Proof 3) | 0 / 0.000000 bits |

**Lightweight Living Package ( ~87.5 MB , 28 verified .pt sockets & cores):** SymbioteAI does not duplicate 30.64 GiB of base model shards. Instead, it ships all trained sensory sockets, shared frozen cores, OOD MPUs, sealed SHA-256 receipts, and the standalone runtime cleanly versioned via permanent Git tags ( `v1.0` , `v2.0` , ...).

---

## Verified `v1.0` Scorecard (All 4 Pre-Registered Proofs = `STRONG_PASS`)

Zero benchmark training leakage ( `0 / 6,511` official Google BBH, `0 / 800` official Meta AI CRUXEval), zero human labels in co-training, zero base weight mutations on any host, and exact `0.000000 bits` full-vocabulary chat KL.

### 1. Proof 4A: Super-Additive ALL 27/27 Official Google BBH (`N = 1,350` , `0` CoT Tokens)

| System (Identical N = 1,350 Official BBH Split) | CoT Tokens | ALL 27/27 Macro | vs 55.5B Direct |
| --- | --- | --- | --- |
| Mamba-130M + NCPU-1.0 Solo | 0 | 46.52% | -10.74 pp |
| Qwen4-55.5B Base Direct Solo | 0 | 57.26% | 0.00 pp |
| Qwen2.5-1.5B + NCPU-1.0 Solo | 0 | 58.00% | +0.74 pp |
| Qwen4-55.5B Base Think-256 Solo | 170.5 | 63.70% | +6.44 pp |
| Qwen4-55.5B + NCPU-1.0 Solo ( CORTEX v6.0 ) | 0 | 70.44% | +13.18 pp |
| **SymbioteAI v1.0 Coupled 3-Species Triad** | **0** | **75.93%** | **+18.67 pp** |

* Beats 55.5B Think-256 by **+12.23 pp at zero thinking tokens** and beats even 55.5B NCPU-1.0 Solo by **+5.49 pp** ( Quiet-14 FP = 0.71% , 32/32 chat untouched).
* Automated **Law 19C OOD-Paraphrased BIOS** (0 BBH data) auto-bypassed brittle Slot 9 ( 55.5B 66.7% vs 1.5B 16.7% ), curing Law 19B cleanly.
* True per-task super-additivity on object_counting : 1.5B 58% , Mamba 60% , 55.5B Direct 60% , 55.5B Organ 70% -> **Coupled Triad 76.0%** via 3-species disagreement voting ( 62 escalations, 16 errors rescued).

### 2. Proof 4B: Official Meta AI `CRUXEval-I` Open Python ( `N = 100`, Ocyroe Parallel Candidate Tree)

| System ( N = 100 Official Meta AI CRUXEval-I ) | Accuracy | Avg 55.5B Calls | Key Finding |
| --- | --- | --- | --- |
| Bare Organ 16 Python VM (No Neural Host) | 0.0% | 0.00 | Pure sandbox cannot guess unknown inputs |
| Qwen2.5-1.5B Solo + Organ 16 ( K <= 4 ) | 17.0% | 0.00 | 8.0% 1-shot baseline |
| Qwen2.5-1.5B K = 8 Parallel Tree + Organ 16 | 28.0% | 0.00 | Solved 28/100 with ZERO 55.5B calls ( 238.8s ) |
| Qwen4-55.5B Solo Base 1-Shot | 46.0% | 1.00 | Standard frozen frontier LLM |
| Qwen4-55.5B Solo + Organ 16 ( K <= 4 ) | 73.0% | 2.27 | Single-host closed-loop CORTEX v6.0 |
| **SymbioteAI v1.0 (1.5B Tree -> Organ 16 -> 55.5B)** | **84.0%** | **1.52** | **+11.0 pp higher accuracy AND -33.0% fewer 55.5B calls!** |

### 3. Proofs 1 & 2: Bi-Directional Anti-Collapse Co-Training (`A -> B,C -> A` , `0` Human Labels)

| Solo Host (Evaluated Completely Alone, 0 Base Edits) | Held-Out Wild-60 | Official BBH web_of_lies (ALL 250 ) | Chat KL |
| --- | --- | --- | --- |
| Qwen2.5-1.5B Pre -> Post-Proof-1 Solo | 58.3% -> 81.7% (+23.3 pp) | 100.0% -> 100.0% (+0.0 pp) | 0.000000b |
| Mamba-130M Pre -> Post-Proof-1 Solo | 53.3% -> 78.3% (+25.0 pp) | 97.2% -> 96.4% (-0.8 pp) | 0.000000b |
| Qwen4-55.5B Pre-Symbiosis Solo ( v63 ) | 45.0% | 89.60% ( 224 / 250 ) | 0.000000b |
| Qwen4-55.5B Post-Proof-2 Solo (Hard-Label lam=0.0 ) | 85.0% (+40....

---

## END OF VERBATIM DUMP

All text above is extracted directly from the X thread posts, Paper X site, and Hugging Face model card as of December 18–19, 2026. Short t.co links resolved to the full URLs listed. Media image URLs from posts included. No content added or altered beyond formatting for readability in this markdown.

