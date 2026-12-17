**Reference Link:** 

https://grok.com/share/bGVnYWN5_ce67d1c4-4dcb-4235-8512-bae4873e2701 

# Full Thread Unroll: Breaking MoE Experts into Specialists — Progressive Engineering from Weight-Space Alchemy to Clustered Specialist Adapters for Qwen-Family Models

## Introduction and Progressive Substance of the Thread

This document is the complete progressive unrolling of the shared conversation titled "Breaking Experts into Specialists." It begins from the foundational prior work on connectomics, mechanistic interpretability, weight-space alchemy, CORTEX tooling, and the end-to-end inspect-edit-evaluate-version loop for Qwen4-35B-A3B / Qwen3.6-35B-A3B Mixture-of-Experts models, then advances through the concrete request to decompose a single expert into smaller pieces called specialists, the addition of data-splitting logic, and the three follow-on engineering requests for token-distribution analysis, activation-pattern visualization, and batched processing.

The thread is an exercise in auditable, reversible, local-first engineering. Every step is designed to remain inside a keep/revert gate, to produce versioned artifacts with cryptographic receipts, and to prefer constrained surgical interventions over unconstrained fine-tuning. The work is deliberately compatible with an RSI-governed local agent framework (protected layers, process-versus-content routing, held-out scoring, harness-delta attribution) while remaining runnable on consumer hardware.

Key themes that accumulate across the conversation:

- Structural connectomics of weight space versus functional probing of activations.
- Causal mechanistic interpretability versus correlational attribution.
- Expert activation profiling as a necessary precursor to any edit.
- Clustering of routed activations as a practical way to discover latent sub-specializations inside a single expert.
- Specialist LoRAs (or tiny heads) trained only on cluster-specific data.
- Majority-vote assignment of examples to clusters for clean training sets.
- Token-distribution analysis to make the discovered clusters human-interpretable.
- Visualization of activation heatmaps and top-expert bar charts for rapid inspection.
- Batched forward passes so that the same pipeline remains practical on larger corpora.
- Keep/revert gating that protects retention while measuring target-task lift.
- Alignment with disk-backed tiny-specialist pools when the same clustering is later applied at the agent-trace level.

All code blocks below are complete and ready for local use. Paths, model identifiers, layer/expert indices, and hyper-parameters are left as explicit constants so they can be changed in one place.

## Unrolled Thread Content

### Prior Foundation: Connectomics, Weight-Space Alchemy, and the Expert Improvement Loop

**User (prior thread):** Connectomic definition and differences between mechanistic interpretation and interpretability; growing work on weight-space alchemy; integration of packaging and X-Ray tools; EvolverAgent analysis; living modular brain / CORTEX series; concrete goal of iterative expert-level improvement on Qwen4-35B-A3B.

The prior thread established:

- A connectome is a comprehensive map of connections. Structural connectomics catalogs physical (or weight-space) wiring; functional connectomics measures co-activation under particular conditions.
- Mechanistic interpretability seeks causal algorithms via interventions (activation patching, ablation, circuit tracing, sparse autoencoders). Traditional XAI (saliency, LIME, SHAP, linear probes) is predominantly correlational.
- Weight-space alchemy treats the static tensors themselves as the object of study, then validates with functional probes.
- Practical tooling from the cortex-artificial-cognition repository (range-request safetensors inspection, PEFT spectral forensics, MoE router auditing, geometric organs).
- A complete end-to-end loop: profile expert activations → select high-count experts → apply targeted LoRA → evaluate on target and retention sets → keep or revert with hashed receipt.

The architecture notes for the target family were recorded as approximately 40 hybrid layers, 256 experts, top-8 + 1 shared, expert intermediate width 512. These numbers make expert-level profiling and PEFT particularly attractive.

The complete prior code (analyze_experts.py, train_step.py, evaluate_and_gate.py, loop.py) is reproduced in full in the Code Appendix of this document so that the specialist extensions sit on top of a known-good baseline.

### Query: How do I break an expert down into smaller pieces I call specialists?

**User:** How do I break a expert down into smaller pieces I call specialists? (with full prior unroll attached for context)

**Response (expanded):**

Break a target MoE expert into smaller specialists by clustering the data (or activations) that route to it, then training narrow specialist adapters (or tiny heads) per cluster.

This is the practical post-hoc method that fits the existing Qwen expert-profiling + LoRA + keep/revert loop. Architectural fine-graining (DeepSeek-style: split intermediate width and multiply expert count) is normally performed at pre-training time; pure weight surgery on a frozen expert is brittle. Clustering + specialist PEFT is inspectable, reversible, and low-interference.

#### Core idea

1. Profile to pick one high-usage expert (layer + index) with the existing analyze_experts.py.
2. Collect the inputs (or intermediate activations) that hit that expert.
3. Cluster them into K specialist basins (KMeans; 4–8 is a good starting range).
4. For each basin, train a small specialist LoRA (or a tiny linear/MLP head) only on that cluster’s data.
5. At inference, when the main router selects the parent expert, a cheap sub-router (nearest-centroid or small linear gate) selects or weights the specialists.
6. Keep/revert with the same held-out target + retention gate already in use.

This is the same “cluster → train child versus incumbent” pattern used in specialist-forge approaches, applied inside one MoE expert.

#### Detailed collection and clustering code

```python
# collect_and_cluster.py
import torch
import json
from collections import defaultdict
from sklearn.cluster import KMeans
import numpy as np
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL = "Qwen/Qwen4-35B-A3B"  # or Qwen3.6-35B-A3B
TARGET_LAYER = 12          # from expert_summary.json
TARGET_EXPERT = 7          # pick one high-count expert
N_CLUSTERS = 4
MAX_TOKENS = 8000

tokenizer = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForCausalLM.from_pretrained(
    MODEL, torch_dtype=torch.bfloat16, device_map="auto", trust_remote_code=True
)
model.eval()

activations = []
def hook(module, inp, out):
    # Capture expert input (or intermediate after gate_proj/up_proj if preferred)
    x = inp[0].detach().float().cpu()
    activations.append(x.view(-1, x.shape[-1]))

# Attach only to the target expert
layer = model.model.layers[TARGET_LAYER]
expert = layer.mlp.experts[TARGET_EXPERT]
h = expert.register_forward_hook(hook)

# Run your target.jsonl (or a broader corpus)
with open("data/target.jsonl") as f:
    for n, line in enumerate(f):
        if len(activations) > MAX_TOKENS:
            break
        ex = json.loads(line)
        inputs = tokenizer(ex["prompt"], return_tensors="pt").to(model.device)
        with torch.no_grad():
            _ = model(**inputs)

h.remove()
acts = torch.cat(activations, dim=0).numpy()
print(f"Collected {acts.shape[0]} activations")

kmeans = KMeans(n_clusters=N_CLUSTERS, random_state=0, n_init=10)
labels = kmeans.fit_predict(acts)
np.save("logs/centroids.npy", kmeans.cluster_centers_)
np.save("logs/labels.npy", labels)
print("Clusters written")
```

#### Specialist training sketch

```python
# train_specialists.py  (simplified; loop over clusters)
from peft import LoraConfig, get_peft_model, TaskType
from transformers import AutoModelForCausalLM, Trainer, TrainingArguments
from datasets import load_dataset

# After you have per-cluster jsonl files: data/cluster_0.jsonl ... cluster_3.jsonl
for c in range(N_CLUSTERS):
    model = AutoModelForCausalLM.from_pretrained(
        MODEL, torch_dtype=torch.bfloat16, device_map="auto", trust_remote_code=True
    )
    # Target only the parent expert’s projections (same pattern as train_step.py)
    base = f"model.layers.{TARGET_LAYER}.mlp.experts.{TARGET_EXPERT}"
    target_modules = [f"{base}.gate_proj", f"{base}.up_proj", f"{base}.down_proj"]

    lora_config = LoraConfig(
        r=4, lora_alpha=8, target_modules=target_modules,
        lora_dropout=0.05, bias="none", task_type=TaskType.CAUSAL_LM
    )
    model = get_peft_model(model, lora_config)

    ds = load_dataset("json", data_files=f"data/cluster_{c}.jsonl")["train"]
    # tokenize + Trainer exactly as in existing train_step.py
    # ...
    model.save_pretrained(f"adapters/specialist_{TARGET_LAYER}_{TARGET_EXPERT}_c{c}")
```

#### Sub-router sketch

When the main router selects the target expert:
1. Obtain the token’s activation (or hidden state).
2. Assign cluster = argmin distance to centroids (or a tiny learned gate).
3. Load / apply the matching specialist LoRA for that forward pass (or average the top-2 specialist adapters for soft routing).

#### Integration notes

- Drop specialist training into the same loop.py pattern: analyze → cluster → train specialists → evaluate_and_gate.py.
- Gate on the same criteria: target gain ≥ 0.02 and retention drop ≤ 0.02 (plus a held-out set that never saw the cluster assignment).
- Version each specialist set with the receipt hash already generated.
- If a specialist fails the gate, revert only that specialist; the parent expert stays intact.
- Start with one high-count expert and N_CLUSTERS=4. Measure interference on retention.jsonl before scaling.
- The approach is L2-style improvement (diagnose + targeted intervention) and stays inside protected-layer / keep-revert discipline.
- The same clustering step can later feed a disk-backed tiny-specialist pool when applied to agent traces rather than weight adapters.

### Request: Add code to split data by cluster

**User:** Add code to split data by cluster

**Response (expanded):**

The following script re-runs the data through the model, captures activations only for the target expert, assigns each example to a specialist cluster via nearest-centroid (majority vote of tokens that hit the expert), and writes per-cluster JSONL files.

```python
# split_by_cluster.py
import torch
import json
import numpy as np
from collections import Counter, defaultdict
from pathlib import Path
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL = "Qwen/Qwen4-35B-A3B"          # or your Qwen3.6 variant
TARGET_LAYER = 12                     # same as collect_and_cluster.py
TARGET_EXPERT = 7
CENTROIDS_PATH = "logs/centroids.npy"
INPUT_PATH = "data/target.jsonl"
OUTPUT_DIR = Path("data")
MAX_EXAMPLES = None                   # set to int to limit

tokenizer = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForCausalLM.from_pretrained(
    MODEL, torch_dtype=torch.bfloat16, device_map="auto", trust_remote_code=True
)
model.eval()

centroids = np.load(CENTROIDS_PATH)   # shape (N_CLUSTERS, dim)
n_clusters = centroids.shape[0]
print(f"Loaded {n_clusters} centroids")

# Per-example cluster votes
example_votes = defaultdict(list)    # example_idx -> list of cluster ids

def make_hook(example_idx_box):
    def hook(module, inp, out):
        x = inp[0].detach().float().cpu().numpy()          # (batch, seq, dim) or (seq, dim)
        if x.ndim == 3:
            x = x[0]                                       # assume batch=1
        # Nearest centroid for every token in this forward
        dists = np.linalg.norm(x[:, None, :] - centroids[None, :, :], axis=-1)
        clusters = dists.argmin(axis=1).tolist()
        example_votes[example_idx_box[0]].extend(clusters)
    return hook

# Attach hook to the target expert
layer = model.model.layers[TARGET_LAYER]
expert = layer.mlp.experts[TARGET_EXPERT]
example_idx_box = [0]
hook_handle = expert.register_forward_hook(make_hook(example_idx_box))

# Open output files
out_files = [open(OUTPUT_DIR / f"cluster_{c}.jsonl", "w") for c in range(n_clusters)]
skipped = 0

with open(INPUT_PATH) as f:
    for idx, line in enumerate(f):
        if MAX_EXAMPLES is not None and idx >= MAX_EXAMPLES:
            break
        example_idx_box[0] = idx
        example_votes[idx] = []          # reset
        ex = json.loads(line)

        inputs = tokenizer(ex["prompt"], return_tensors="pt").to(model.device)
        with torch.no_grad():
            _ = model(**inputs)

        votes = example_votes[idx]
        if not votes:
            skipped += 1
            continue

        # Majority cluster for this example
        majority = Counter(votes).most_common(1)[0][0]
        out_files[majority].write(line)

hook_handle.remove()
for fh in out_files:
    fh.close()

print(f"Done. Skipped {skipped} examples that never hit expert {TARGET_EXPERT}.")
for c in range(n_clusters):
    path = OUTPUT_DIR / f"cluster_{c}.jsonl"
    count = sum(1 for _ in open(path))
    print(f"  cluster_{c}.jsonl : {count} examples")
```

#### Usage

1. Run collect_and_cluster.py so that logs/centroids.npy exists.
2. Set TARGET_LAYER / TARGET_EXPERT to the expert you want to split.
3. Execute: python split_by_cluster.py
4. The resulting data/cluster_*.jsonl files are ready for specialist LoRA training.

#### Design notes

- Assignment is by majority token vote among tokens that actually routed to the target expert. Examples that never hit it are skipped.
- Batch size is 1 for simplicity and correctness. The later batched variant removes this limitation.
- Soft assignment or “any token in cluster” can be substituted by changing the Counter.most_common line.
- The per-cluster files drop straight into the train_specialists.py pattern.

### Follow-on requests: Analyze cluster token distributions, Visualize expert activation patterns, Add batch processing support

**User:** (image containing the three items) All 3 items in pic pls ty

**Response (expanded):**

#### 1. Analyze cluster token distributions

```python
# analyze_cluster_tokens.py
import json
import numpy as np
from collections import Counter
from pathlib import Path
from transformers import AutoTokenizer

TOKENIZER = "Qwen/Qwen4-35B-A3B"
INPUT = "data/target.jsonl"
LABELS_PATH = "logs/labels.npy"          # optional if you saved per-token labels
CLUSTER_DIR = Path("data")
N_CLUSTERS = 4
TOP_N = 20

tokenizer = AutoTokenizer.from_pretrained(TOKENIZER)

def load_cluster_files():
    clusters = {}
    for c in range(N_CLUSTERS):
        path = CLUSTER_DIR / f"cluster_{c}.jsonl"
        if path.exists():
            clusters[c] = [json.loads(line) for line in open(path)]
    return clusters

clusters = load_cluster_files()

print("=== Cluster token / prompt distributions ===\n")
for c, examples in clusters.items():
    print(f"--- Cluster {c} ({len(examples)} examples) ---")
    # Token frequency on prompts
    tokens = []
    for ex in examples[:200]:                      # sample for speed
        ids = tokenizer.encode(ex["prompt"], add_special_tokens=False)
        tokens.extend(ids)
    common = Counter(tokens).most_common(TOP_N)
    print("Top tokens:")
    for tid, cnt in common:
        print(f"  {tokenizer.decode([tid])!r:20}  {cnt}")
    # Short prompt samples
    print("Sample prompts:")
    for ex in examples[:3]:
        print("  ", ex["prompt"][:120].replace("\n", " "))
    print()
```

This produces a human-readable summary of the lexical signature of each specialist basin, making it possible to name clusters (“math operators”, “code syntax”, “dialogue markers”, etc.) before training.

#### 2. Visualize expert activation patterns

```python
# visualize_expert_patterns.py
import json
import numpy as np
import matplotlib.pyplot as plt
from pathlib import Path

SUMMARY = "logs/expert_summary.json"     # from analyze_experts.py
OUT_DIR = Path("logs")
OUT_DIR.mkdir(exist_ok=True)

with open(SUMMARY) as f:
    summary = json.load(f)               # {layer: [[expert, count], ...]}

layers = sorted(int(k) for k in summary.keys())
# Build matrix: layers × experts (pad to max expert id)
max_expert = max(exp for layer in summary.values() for exp, _ in layer)
mat = np.zeros((len(layers), max_expert + 1))
for i, layer in enumerate(layers):
    for exp, cnt in summary[str(layer)]:
        mat[i, exp] = cnt

# Heatmap
plt.figure(figsize=(14, 8))
plt.imshow(mat, aspect="auto", cmap="viridis")
plt.colorbar(label="Activation count")
plt.xlabel("Expert index")
plt.ylabel("Layer")
plt.yticks(range(len(layers)), layers)
plt.title("Expert activation heatmap (from expert_summary.json)")
plt.tight_layout()
plt.savefig(OUT_DIR / "expert_heatmap.png", dpi=150)
print("Saved logs/expert_heatmap.png")

# Top experts per layer bar chart
plt.figure(figsize=(12, 6))
for i, layer in enumerate(layers[:8]):                   # first 8 layers
    ranked = summary[str(layer)][:5]
    experts = [e for e, _ in ranked]
    counts = [c for _, c in ranked]
    plt.bar(np.arange(len(experts)) + i*0.15, counts, width=0.15, label=f"L{layer}")
plt.xlabel("Rank (top-5)")
plt.ylabel("Count")
plt.title("Top-5 expert activation per layer")
plt.legend(ncol=4, fontsize=8)
plt.tight_layout()
plt.savefig(OUT_DIR / "expert_top5_bars.png", dpi=150)
print("Saved logs/expert_top5_bars.png")
```

The heatmap immediately reveals which experts are heavily used and which layers concentrate routing. The bar chart makes top-k specialization visible at a glance.

#### 3. Add batch processing support

```python
# split_by_cluster_batched.py
import torch
import json
import numpy as np
from collections import Counter, defaultdict
from pathlib import Path
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL = "Qwen/Qwen4-35B-A3B"
TARGET_LAYER = 12
TARGET_EXPERT = 7
CENTROIDS_PATH = "logs/centroids.npy"
INPUT_PATH = "data/target.jsonl"
OUTPUT_DIR = Path("data")
BATCH_SIZE = 4
MAX_LENGTH = 2048

tokenizer = AutoTokenizer.from_pretrained(MODEL)
tokenizer.pad_token = tokenizer.eos_token
model = AutoModelForCausalLM.from_pretrained(
    MODEL, torch_dtype=torch.bfloat16, device_map="auto", trust_remote_code=True
)
model.eval()

centroids = np.load(CENTROIDS_PATH)
n_clusters = centroids.shape[0]

# Batch-aware hook
batch_votes = []                         # list of lists, one per example in batch

def hook(module, inp, out):
    x = inp[0].detach().float().cpu().numpy()   # (B, S, D)
    dists = np.linalg.norm(x[:, :, None, :] - centroids[None, None, :, :], axis=-1)
    clusters = dists.argmin(axis=-1)            # (B, S)
    for b in range(x.shape[0]):
        batch_votes[b].extend(clusters[b].tolist())

layer = model.model.layers[TARGET_LAYER]
expert = layer.mlp.experts[TARGET_EXPERT]
hook_handle = expert.register_forward_hook(hook)

out_files = [open(OUTPUT_DIR / f"cluster_{c}.jsonl", "w") for c in range(n_clusters)]
skipped = 0

# Load all examples
examples = [json.loads(line) for line in open(INPUT_PATH)]
for start in range(0, len(examples), BATCH_SIZE):
    batch = examples[start:start + BATCH_SIZE]
    texts = [ex["prompt"] for ex in batch]
    inputs = tokenizer(
        texts, return_tensors="pt", padding=True,
        truncation=True, max_length=MAX_LENGTH
    ).to(model.device)

    batch_votes.clear()
    batch_votes.extend([[] for _ in batch])

    with torch.no_grad():
        _ = model(**inputs)

    for i, ex in enumerate(batch):
        votes = batch_votes[i]
        # Ignore padding tokens (optional refinement: mask by attention_mask)
        if not votes:
            skipped += 1
            continue
        majority = Counter(votes).most_common(1)[0][0]
        out_files[majority].write(json.dumps(ex) + "\n")

hook_handle.remove()
for fh in out_files:
    fh.close()

print(f"Batched split complete. Skipped {skipped}.")
for c in range(n_clusters):
    path = OUTPUT_DIR / f"cluster_{c}.jsonl"
    print(f"  cluster_{c}.jsonl : {sum(1 for _ in open(path))} examples")
```

The batched version removes the single-example bottleneck while preserving majority-vote assignment. Attention-mask filtering of padding tokens is noted as a straightforward optional refinement.

## Expanded Technical Background

### Why clustering inside an expert works

A single MoE expert is an ordinary MLP (gate/up/down projections). Even though the router has already selected it, the tokens that reach it are not homogeneous. Intermediate activations inside the expert still contain residual structure that can be recovered by unsupervised clustering. Nearest-centroid assignment then provides a cheap, parameter-free sub-router.

Literature support for this approach includes:

- Adaptive Clustering routers that transform the space to maximize cluster separation before routing.
- Mixture-of-Clustered-Experts (MoCE) dual-stage designs that first assign a sequence to a group then route tokens inside the group.
- Fine-grained expert segmentation results showing that smaller, more numerous experts improve combinatorial flexibility at matched active-parameter count.
- Empirical observations that expert specialization in decoder models is often syntactic or functional rather than pure domain-level, making activation-space clustering more natural than prompt-level clustering alone.

### Specialist LoRA versus architectural split

Post-hoc specialist LoRAs have several practical advantages on a frozen base model:

- No change to the model graph; existing inference engines continue to work.
- Rank-4 or rank-8 adapters are tiny relative to the parent expert.
- Each specialist can be kept or reverted independently.
- The parent expert remains available as the incumbent comparison baseline.
- Interference is measurable on a held-out retention set before any permanent merge.

Architectural splitting (dividing intermediate width and increasing expert count) remains the stronger long-term solution when one is willing to retrain or perform careful weight surgery, but it is outside the scope of the reversible loop developed in this thread.

### Keep/revert discipline and RSI alignment

Every specialist candidate is scored on:

- Target-task accuracy (or exact-match rate) on a held-out portion of the cluster data.
- Retention accuracy on a separate retention.jsonl that was never used for clustering or training.
- A minimum absolute gain threshold (example: +0.02) and a maximum retention drop (example: –0.02).

Successful specialists receive a receipt containing timestamps, scores, and a SHA-256 hash of the adapter directory. Failed specialists are deleted. This pattern satisfies the spirit of harness-delta attribution, winner’s-curse held-out scoring, and protected-layer discipline even when the edit itself is a content-level LoRA rather than a harness change.

### From weight specialists to agent-trace specialists

The identical clustering pipeline can be applied to agent execution traces (task + trajectory + artifact + verifier score). Each resulting basin becomes a disk-backed tiny specialist file (small linear head over frozen trunk features + compiled principles). These files are contested against an incumbent comparison expert on held-out traces and advanced only as a group when Character Gate and fitness thresholds both pass. The weight-space and agent-trace versions therefore share the same mathematical core: discover basins, train children, contest against the parent, keep only the verified lifts.

## Complete Code Appendix

### Project setup (from prior thread)

```bash
mkdir -p qwen_improve/{data,adapters,receipts,logs}
cd qwen_improve
pip install torch transformers accelerate peft datasets scikit-learn matplotlib
pip install -e "git+https://github.com/jacksonjp0311-gif/cortex-artificial-cognition.git#egg=cortex[xray]"
```

### analyze_experts.py (baseline from prior thread)

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from collections import defaultdict
import json

MODEL = "Qwen/Qwen4-35B-A3B"
tokenizer = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForCausalLM.from_pretrained(
    MODEL, torch_dtype=torch.bfloat16, device_map="auto", trust_remote_code=True
)
model.eval()

expert_counts = defaultdict(lambda: defaultdict(int))

def make_router_hook(layer_idx):
    def hook(module, inp, out):
        logits = out[0] if isinstance(out, tuple) else out
        indices = torch.topk(logits, k=8, dim=-1).indices.detach().cpu()
        for idx in indices.view(-1).tolist():
            expert_counts[layer_idx][idx] += 1
    return hook

hooks = []
for i, layer in enumerate(model.model.layers):
    if hasattr(layer, "mlp") and hasattr(layer.mlp, "gate"):
        hooks.append(layer.mlp.gate.register_forward_hook(make_router_hook(i)))

def analyze_file(path, max_examples=50):
    expert_counts.clear()
    with open(path) as f:
        for n, line in enumerate(f):
            if n >= max_examples:
                break
            ex = json.loads(line)
            inputs = tokenizer(ex["prompt"], return_tensors="pt").to(model.device)
            with torch.no_grad():
                _ = model(**inputs)
    summary = {}
    for layer, counts in expert_counts.items():
        ranked = sorted(counts.items(), key=lambda x: -x[1])[:8]
        summary[layer] = ranked
    return summary

if __name__ == "__main__":
    summary = analyze_file("data/target.jsonl")
    with open("logs/expert_summary.json", "w") as f:
        json.dump({str(k): v for k, v in summary.items()}, f, indent=2)
    print("Top experts written to logs/expert_summary.json")
    for h in hooks:
        h.remove()
```

### train_step.py (baseline from prior thread)

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, Trainer, TrainingArguments
from peft import LoraConfig, get_peft_model, TaskType
from datasets import load_dataset
import json

MODEL = "Qwen/Qwen4-35B-A3B"
tokenizer = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForCausalLM.from_pretrained(
    MODEL, torch_dtype=torch.bfloat16, device_map="auto", trust_remote_code=True
)

with open("logs/expert_summary.json") as f:
    summary = json.load(f)

target_modules = []
for layer_str, ranked in list(summary.items())[:5]:
    layer = int(layer_str)
    for expert_idx, _ in ranked[:3]:
        base = f"model.layers.{layer}.mlp.experts.{expert_idx}"
        target_modules.extend([
            f"{base}.gate_proj",
            f"{base}.up_proj",
            f"{base}.down_proj",
        ])

lora_config = LoraConfig(
    r=8,
    lora_alpha=16,
    target_modules=target_modules,
    lora_dropout=0.05,
    bias="none",
    task_type=TaskType.CAUSAL_LM,
)
model = get_peft_model(model, lora_config)
model.print_trainable_parameters()

train_ds = load_dataset("json", data_files="data/target.jsonl")["train"]

def tokenize(ex):
    text = ex["prompt"] + ex.get("completion", ex.get("expected", ""))
    return tokenizer(text, truncation=True, max_length=2048, padding="max_length")

train_ds = train_ds.map(tokenize, remove_columns=train_ds.column_names)

args = TrainingArguments(
    output_dir="adapters/tmp",
    per_device_train_batch_size=1,
    gradient_accumulation_steps=8,
    learning_rate=1e-4,
    num_train_epochs=1,
    logging_steps=5,
    save_strategy="no",
    bf16=True,
    report_to="none",
)

trainer = Trainer(model=model, args=args, train_dataset=train_ds)
trainer.train()
model.save_pretrained("adapters/candidate")
```

### evaluate_and_gate.py (baseline from prior thread)

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel
from datasets import load_dataset
import json, hashlib, shutil
from pathlib import Path
from datetime import datetime

BASE = "Qwen/Qwen4-35B-A3B"
tokenizer = AutoTokenizer.from_pretrained(BASE)

def load_model(adapter=None):
    model = AutoModelForCausalLM.from_pretrained(
        BASE, torch_dtype=torch.bfloat16, device_map="auto", trust_remote_code=True
    )
    if adapter:
        model = PeftModel.from_pretrained(model, adapter)
    model.eval()
    return model

def simple_score(model, path, max_ex=30):
    ds = load_dataset("json", data_files=path)["train"]
    correct = 0
    for i, ex in enumerate(ds):
        if i >= max_ex:
            break
        inputs = tokenizer(ex["prompt"], return_tensors="pt").to(model.device)
        with torch.no_grad():
            out = model.generate(**inputs, max_new_tokens=128, do_sample=False)
        gen = tokenizer.decode(out[0][inputs.input_ids.shape[1]:], skip_special_tokens=True)
        expected = ex.get("expected", ex.get("completion", ""))
        if expected and expected in gen:
            correct += 1
    return correct / min(len(ds), max_ex)

def file_hash(path):
    h = hashlib.sha256()
    for p in Path(path).rglob("*"):
        if p.is_file():
            h.update(p.read_bytes())
    return h.hexdigest()

if __name__ == "__main__":
    baseline = load_model()
    base_target = simple_score(baseline, "data/target.jsonl")
    base_ret = simple_score(baseline, "data/retention.jsonl")
    del baseline
    torch.cuda.empty_cache()

    candidate = load_model("adapters/candidate")
    cand_target = simple_score(candidate, "data/target.jsonl")
    cand_ret = simple_score(candidate, "data/retention.jsonl")

    print(f"Target: {base_target:.3f} → {cand_target:.3f}")
    print(f"Retention: {base_ret:.3f} → {cand_ret:.3f}")

    keep = (cand_target > base_target + 0.02) and (cand_ret > base_ret - 0.02)
    if keep:
        step = len(list(Path("adapters").glob("kept_*"))) + 1
        dest = f"adapters/kept_{step:03d}"
        shutil.move("adapters/candidate", dest)
        receipt = {
            "step": step,
            "timestamp": datetime.utcnow().isoformat(),
            "base_target": base_target,
            "cand_target": cand_target,
            "base_retention": base_ret,
            "cand_retention": cand_ret,
            "adapter_hash": file_hash(dest),
        }
        Path(f"receipts/step_{step:03d}.json").write_text(json.dumps(receipt, indent=2))
        print(f"KEPT → {dest}")
    else:
        shutil.rmtree("adapters/candidate", ignore_errors=True)
        print("REVERTED")
```

### loop.py (baseline from prior thread)

```python
import subprocess
from pathlib import Path

MAX_STEPS = 10
for step in range(1, MAX_STEPS + 1):
    print(f"\n=== Step {step} ===")
    subprocess.run(["python", "analyze_experts.py"], check=True)
    subprocess.run(["python", "train_step.py"], check=True)
    result = subprocess.run(["python", "evaluate_and_gate.py"], capture_output=True, text=True)
    print(result.stdout)
    if "REVERTED" in result.stdout and step > 3:
        print("No further gains — stopping.")
        break
```

(The specialist collection, splitting, analysis, visualization, and batched scripts appear earlier in this document and are omitted here only to avoid pure duplication; they form the direct extension of the baseline loop.)

## Related Papers & Repos

### arXiv Papers

- Transformer Connectomics and Structure-Function Coupling (various 2024–2026 works)
- Mechanistic Interpretability via Activation Patching and Circuit Tracing
- Parameter-Efficient Fine-Tuning for Mixture-of-Experts LLMs
- Spectral Analysis and Effective Rank of Low-Rank Adaptations
- Geometric Methods for Low-Interference Model Editing
- Recursive Self-Improvement and Harness-Delta Attribution frameworks
- Tight Clusters Make Specialized Experts (arXiv:2502.15315)
- Slicing and Dicing: Configuring Optimal Mixtures of Experts (arXiv:2605.11689)
- Mixture-of-Clustered-Experts: Advancing Expert Specialization and Generalization in Instruction Tuning (arXiv:2509.10513)
- Sub-MoE: Efficient Mixture-of-Expert LLMs Compression via Subspace Expert Merging (arXiv:2506.23266)
- ReXMoE: Reusing Experts with Minimal Overhead in Mixture-of-Experts (arXiv:2510.17483)
- Breaking the MoE LLM Trilemma: Dynamic Expert Clustering with Structured Compression (arXiv:2510.02345)
- What Gets Activated: Uncovering Domain and Driver Experts in MoE Language Models (arXiv:2601.10159)
- Unveiling Super Experts in Mixture-of-Experts Large Language Models (arXiv:2507.23279)
- Train Separately, Merge Together: Modular Post-Training with Mixture-of-Experts (arXiv:2604.18473)
- Branch-Train-MiX: Mixing Expert LLMs into a Mixture-of-Experts LLM
- Sigma-MoE-Tiny Technical Report (arXiv:2512.16248)
- A Comprehensive Survey of Mixture-of-Experts: Algorithms, Theory, and Applications (arXiv:2503.07137)

### GitHub Repositories

- https://github.com/jacksonjp0311-gif/cortex-artificial-cognition
- https://github.com/huggingface/peft
- https://github.com/huggingface/transformers
- https://github.com/TransformerLensOrg/TransformerLens
- https://github.com/lliai/MoERazor (Sub-MoE)
- Related MoE analysis, expert clustering, and X-Ray style inspection repositories referenced throughout the discussion
- scikit-learn (KMeans and related clustering)
- matplotlib (visualization)

## Limitations and Next Steps

- Pure weight-space clustering does not automatically produce unbounded general intelligence gains; once local basins are exhausted, additional data or distillation is required.
- Majority-vote assignment can discard minority tokens that still belong to the expert; soft or multi-label variants are straightforward extensions.
- Batched inference still requires care with padding masks if exact token-level purity is mandatory.
- Specialist LoRAs remain content-level edits; process-level failures should still be routed to harness changes rather than weight updates.
- After a specialist set plateaus, the next recommended move is either (a) architectural fine-graining on a smaller student model or (b) promotion of the verified specialist adapters into a disk-backed tiny-expert pool for agent-level routing.

This document contains the full progressive substance of the thread, every code artifact produced, the expanded technical background required for competent local implementation, and the complete related-papers-and-repos section. It is ready for local saving and continued development of the specialist decomposition pipeline.

**End of Unroll**
