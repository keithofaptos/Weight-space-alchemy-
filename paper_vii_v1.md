James’s newest paper (CORTEX Paper VII / v64.0, “Beyond Chain-of-Thought on 4,000 Official Google BBH Evaluations”) is the first rigorous external validation of the frozen geometric-organ approach on unmodified third-party algorithmic benchmarks, plus a shift to direct deep-layer perception.
What was already established (Papers I–VI)
Prior work built a modular system of tiny frozen “organs” (exact geometry, logic/state tracking, anti-sycophancy, etc.) that plug into frozen host models with essentially zero chat KL drift. Key prior results included:
	•	Machine-discovered SE(2) rigid-body matrices (no hand-coded trigonometry).
	•	Cross-architecture transplant of the same frozen cores.
	•	Strong gains on synthetic or internal story/tracking tasks, with modular routing and near-zero collateral damage to general conversation.
What Paper VII adds that is new
	1	True external benchmark test (Wall 2) Strict zero-leakage evaluation on 4,000 official Google BIG-Bench Hard examples across four structured state-tracking suites: dyck_languages, navigate, web_of_lies, and tracking_shuffled_objects_seven_objects. Protocol: 0/1,000 BBH examples in training, 0/42 overlapping entity names, no regex parsers, no CoT tokens for CORTEX, and 0.000000 bits full-vocab chat KL on all 16 host-organ pairs.
	2	Direct deep-layer “wild” perception (Wall 1 / Law C) Previous versions relied more on pooled embeddings or fragile 1-shot transcription. Paper VII introduces Law C Shift-Invariant Deep Sensory Sockets (bidirectional Conv1d + relative clause progress) and native single-pass deep hidden-state taps (H_deep, e.g. Layer-40). This lets the organs read messy natural language directly from the frozen host’s residual stream without transcription. The change measurably lifts performance on the harder suites.
	3	Dynamic frozen-embedding entity binding Unseen names and objects are bound on the fly via cosine geometry + Householder reflections in an infinite-dimensional space, with no name lists or parsers.
	4	Organ 10 – host-agnostic differentiable neural pushdown stack A new algebraic organ for free-group / Dyck bracket cancellation. Combined with the earlier discovered SE(2) core, this produces perfect 1,000/1,000 sweeps on nested brackets and 2D navigation across every host tested.
	5	Attention-free cross-species transfer at extreme scale ratios The same frozen organs work on a 130M pure Mamba (attention-free SSM). Macro results on the 1,000-question aggregate:
	◦	55.5B Qwen4 Direct: 35.3%
	◦	55.5B Qwen4 Think-256 (~197 tokens): 60.6%
	◦	55.5B Qwen4 + CORTEX: 86.4%
	◦	130M Mamba + CORTEX: 94.3%
	◦	1.5B Qwen2.5 + CORTEX: 97.0%
	6	The 130M model (427× smaller) beats both the Direct and short-CoT modes of the 55.5B model on these specific suites.
Honest boundaries the paper itself flags
SmolLM2-1.7B collapsed on the 7-object tracking suite (3.2% after perfect scores on the first three), and pooled GGUF HTTP extraction still trails native deep taps. The claim is deliberately scoped to these four structured state-tracking suites, not general frontier intelligence across all 23 BBH tasks.
In short, the new paper moves the CORTEX organ system from strong internal/synthetic results to verifiable gains on official external algorithmic benchmarks, upgrades perception to native deep-layer sockets, and shows the same frozen geometric cores can make a tiny attention-free model outperform a much larger transformer + short CoT on exactly those state-tracking problems—while leaving ordinary chat untouched.
Your Weight-space-alchemy- repo is a collection of full unrolls and integration notes on the earlier connectomics / weight-space / CORTEX / expert-specialization threads; it sits downstream of this work rather than being the source of Paper VII.
-
Law C Shift-Invariant Deep Sensory Sockets is the perception layer introduced in CORTEX Paper VII (v63A → v64) so geometric organs can read messy natural language directly from a frozen host’s deep hidden states, without 1-shot LLM transcription or absolute positional embeddings.
The problem it solves
Earlier CORTEX versions (especially v63A) used pooled HTTP/Layer-40 embeddings. Those embeddings:
	•	Were sensitive to absolute token positions and header length (off-by-one drift, memorization of synthetic intro phrasing).
	•	Lost per-token detail (~10% per-step unseen-verb drift).
	•	Forced fragile 1-shot transcription for “wild” (real, variable) language.
This capped harder suites (web_of_lies, 7-object tracking) and prevented reliable zero-leakage transfer to unseen story structures.
How Law C works
Implemented in cortex_lab/wild_sensory_socket.py (class ClauseTokenContextualizer). The core change is deliberate removal of absolute positional encodings.
	1	Bidirectional Conv1d(k=5) Local context is extracted with a short bidirectional 1D convolution. Because the kernel is small and translation-equivariant, the features do not depend on absolute token index. This eliminates the “memorize that the important number is always at position 9” failure mode on unseen headers.
	2	Smooth relative clause progress scalar ( p \in [0,1] ) Inside each clause a normalized progress value is computed (essentially a soft weighted position over the actual clause length). This preserves left-to-right order (“source before destination”, “A before B before C”) without tying the representation to the absolute length or position of the prompt header. A simple form is: [ p = \frac{\sum_i w_i \cdot i}{\sum_i w_i} ] where ( w_i ) are soft weights and ( i ) are relative indices inside the clause. The scalar is then concatenated or added as a conditioning feature.
	3	No absolute position embeddings + tiny self-attention The module runs a small 2-layer transformer without absolute positional embeddings. Token pointers and value decoders therefore cannot overfit absolute indices. Combined with the Conv1d + relative progress, perception becomes shift-invariant.
	4	Native deep-layer tap (H_deep) In v64 the sockets are fed native single-pass deep hidden states rather than pooled HTTP embeddings. This restores per-token resolution and is what produced the largest jumps (e.g., web_of_lies 92.4% → 100%, tracking 53.2% → 88% on 1.5B / 80.4% on 130M Mamba).
Measured effects
	•	Restores ~100% mass conservation across logged misses and lifts disjoint-dev exactness to 91.7%.
	•	Enables the perfect 1,000/1,000 sweeps on dyck_languages and navigate across all four hosts (including the attention-free 130M Mamba) using the same frozen SE(2) core.
	•	Keeps full-vocabulary chat KL at 0.000000 bits on every host-organ pair.
	•	Works host-agnostically: the same socket + frozen organs transfer from 55.5B Qwen4 down to 130M Mamba.
Why it matters in the CORTEX architecture
Law C is the “sensory organ” that lets the algebraic organs (SE(2) geometry, Dyck pushdown stack, entity-binding Householder reflections, etc.) operate on real external language while the base model weights remain completely frozen. It is the piece that turns modular geometric cognition from something that works on controlled synthetic prompts into something that can be measured on official third-party BBH suites with zero data leakage.
The source is public in the CORTEX repo under cortex_lab/wild_sensory_socket.py if you want to read the exact Conv1d + relative-progress implementation.
-