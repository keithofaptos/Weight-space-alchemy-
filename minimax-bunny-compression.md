**Reference Link:**

https://grok.com/share/bGVnYWN5_ba5ecbed-14bb-402a-9555-ec55e37be44e

# MiniMax Bunny Context Compression

Source discussion: MiniMax Bunny always-on agent compression design (ShiJie Xie / MiniMax Code).

## Core Architecture

Context is split into two layers:

1. **In-window context** — what the model sees in the current segment.
2. **Out-of-window persistent state** — SQLite ledger + full transcript archive + rules + long-term memory.

### Window Structure (per segment)

Fixed prefix for high KV-cache hit rate:

```
① System prompt + tools (including global memory)
② Segment-opening handoff header
③ Recent complete turns
④ Current-turn input (append-only)
```

Only the end of the window grows inside a segment. Prefix remains byte-identical.

## Dual Thresholds

E = usable window after reserving space for output.

- **Soft line (0.6E)**: At the end of a turn, if usage > 60%, trigger **background asynchronous** handoff generation while the prefix cache is still warm. User can continue sending messages. Next turn performs a full segment swap. Rebuild budget is 0.12E, with more than half reserved for the most recent complete turns (preserves freshly retrieved file paths).
- **Hard line (~0.95E)**: Sudden large input. Request proceeds without blocking the UI; background rebuild starts immediately. Blocks only if the model’s absolute input limit is exceeded (max ~180s wait, with non-model rule-based trim fallback).

## What Is Compressed vs. Protected

- Prose summary + handoff header → lives in the window.
- Hard rules / red lines / pending questions / ledger state → stay outside the summary in the persistent layer. Never left to the model to rewrite.
- Full original transcript → permanently archived and searchable.

## Original Retrieval (“Flip Back to Original Words”)

Highest-leverage piece. On adapted BEAM long-dialogue subset (8 segments, 144 questions, M3.1-Flash):

- 60% compacted trajectory + retrieval enabled → score **0.65**
- Same trajectory, retrieval disabled → score **0.47**
- Changing soft threshold from 60% to 95% (with retrieval on) changes score by at most ~0.04, but adds >50k tokens of old history per turn.

**Result**: Timing of compression has little effect on quality once original wording can be retrieved. Early async compression + retrieval is both cheaper and safer.

## Cost Numbers (retrieval enabled)

- Soft line at 60% → main-request cost **−28%**
- Including background summary cost (reusing warm cache) → total cost still **−23%** (0.77×)

## Practical Takeaways for a Harness

- Trigger early (~60%) and do the work asynchronously so the user sees zero lag.
- Keep the prefix frozen; only append.
- Never trust the summary with constraints or open questions — park them in a separate ledger.
- Make the full transcript cheaply searchable (local rare-token scan + pull surrounding turns on demand).
- Reserve a small rebuild budget (0.12E) that prioritizes the most recent turns.

## References

- Architecture post: https://x.com/shijie_minimax/status/2137035510568923366
- Longer background: https://x.com/Shijie_MiniMax/status/2135958034560291222
- arXiv: https://arxiv.org/abs/2612.13801 (MiniMax Code: Harness Engineering for Agent Efficiency)
- Code: https://github.com/MiniMax-AI/minimax-code (Bunny coordinator in `packages/local-runtime-v2/src/service/bunny`)
