# Lecture 3: Long context

- Video: https://www.youtube.com/watch?v=AiwCCvFW1uE
- Date watched: 2026-12-18

## Summary
Graham Neubig explains why agent contexts grow so quickly — linear history growth leads to quadratic total token processing across turns — and frames the problem around two challenges: model capacity (using long context effectively) and serving efficiency (affording to run it). An analysis of 1,500 OpenHands coding sessions (~78k tokens average) shows tool results (37%), system prompt plus tool descriptions (23%), and tool calls (20%) dominate the context, while direct replies to the user are only 2%. The lecture surveys how modern open models address quadratic attention with hybrid architectures (local linear/recurrent layers like Gated DeltaNet or Mamba paired 3:1–5:1 with global dense or sparse attention), KV cache compression (GQA, MLA), and positional encoding choices (RoPE with interpolation/YaRN vs. NoPE). It closes with the two techniques that matter most for agent harnesses: prompt/KV caching (which cuts cached input cost ~10x) and context compaction (including real production failure modes from OpenHands).

## Key ideas
- **Why agent contexts explode:** Re-sending a growing history every step makes total token processing quadratic in turns. Across 1,500 short OpenHands tasks (~78k tokens avg): 37% tool results, 23% system prompt & tool specs (8k–20k tokens), 20% tool calls, 9% user messages, 9% reasoning traces, and 2% direct model replies.
- **Serving metrics & trade-offs:** Inference splits into prefill (batched encoding of input into KV pairs) and decoding (token-by-token generation). Key metrics are TTFT (time to first token), TPOT (time per output token), throughput, and cost. Interactive coding agents need low TTFT/TPOT, whereas overnight background agents can trade latency for throughput and lower cost.
- **Long window != effective use:** Benchmarks like Needle in a Haystack, RULER, and HELMET show models degrade as context grows. In agentic runs this shows up as forgetting mid-conversation user constraints (e.g., "do not delete this").
- **Hybrid long-context architectures:** Standard global attention at 1M tokens is ~10^12 pairwise comparisons. Current open models use hybrid stacks (several local layers per global layer, typically 3:1 to 5:1): sliding window attention, linear/recurrent attention (DeltaNet, Gated DeltaNet with decay in Qwen, per-element decay in GLM and Kimi, Mamba in Nemotron), sparse attention (strided or content-dependent top-k as in DeepSeek), and KV cache compression via GQA and Multi-Head Latent Attention (MLA).
- **Training & positional encodings:** Packing short documents into one sequence does not teach cross-document coherence; long-context adaptation requires coherent long data (books, codebases, patents, agent trajectories, synthetic tasks) scaled in stages (e.g., 8k -> 64k -> 256k -> 1M) plus context parallelism above ~32k tokens (where non-standard layers like Gated DeltaNet often lack kernels). Positional encodings split between RoPE (extended via theta scaling or YaRN) and NoPE (no positional encoding — works in autoregressive transformers because causal masking and decay already break position symmetry).
- **Prompt & KV caching economics:** Reusing the KV cache from earlier turns turns quadratic prefill back into near-linear work. Cached inputs typically cost ~1/10th of uncached inputs (and ~1/50th of output tokens). Target 90–95%+ cache hit rate; vLLM uses PagedAttention (block-level GPU memory) and SGLang uses RadixAttention (prefix tree + cache-aware routing). Provider eviction windows (e.g., 5 min vs. 1 hour) and routing quality directly impact cost.
- **Context compaction & its failure modes:** Compaction compresses history into a bounded working state while trying to preserve future action quality. Common design: protect early anchors (initial instructions), keep the recent tail, summarize the middle (free text or structured tool-call schema; OpenAI also offers encrypted compaction), and save full transcripts on disk as an evidence store. Triggers are token thresholds, provider hard limits, or manual `/compact`. Repeated compaction causes drift.
- **Benchmarking compaction isn't enough:** OpenHands' early compression held its SWE-bench score while saving tokens, yet failed in real usage — opening 5 duplicate PRs after forgetting it had already opened one, and dropping mid-session user instructions because SWE-bench was single-turn.

## Harness takeaway
How this applies to building agent harnesses:
- **Guard your prompt prefix for KV caching:** Never mutate the system prompt or put dynamic values like timestamps at the top of the prompt — append dynamic state at the end (latest user message or tool result). Track cache hit rate and aim for 90–95%+.
- **Be careful with per-step model routing:** Alternating between a frontier model and a cheaper model across steps can backfire if you repeatedly pay uncached prefill (10x) on the frontier model.
- **Manage tool results as your primary token budget:** Tool outputs are the largest share (~37%), so trim or filter noisy outputs at the boundary and keep full logs on disk for on-demand reads.
- **Design compaction around invariants, not just token counts:** Pin initial user goals/constraints as protected anchors, preserve recent turns verbatim, use structured summaries that track irreversible side effects (like PRs opened or files modified), and persist full history to disk as a recoverable evidence store.
- **Test compaction on multi-turn sessions:** Single-turn benchmarks like SWE-bench miss multi-turn forgetting and duplicate-action bugs. (Subagents are another major way to isolate context, teased for a later lecture.)

## Papers & links mentioned
- Needle in a Haystack (Paul Graham essays long-context retrieval test)
- RULER and HELMET (long-context evaluation benchmarks)
- OpenAI Sparse Attention (strided sparse attention)
- DeltaNet / Gated DeltaNet (used in Qwen; per-element decay variants in GLM and Kimi)
- Mamba (used in Nemotron)
- Grouped-Query Attention (GQA), Multi-Query Attention (MQA), Multi-Head Latent Attention (MLA)
- RoPE (Rotary Position Embedding), NoPE (No Positional Encoding), YaRN (context extension)
- vLLM (PagedAttention) and SGLang (RadixAttention, cache-aware routing)
- OpenRouter provider latency and cache-hit-rate leaderboards
- OpenHands (prompt composition analysis & context compression lessons) and SWE-bench

## Self-check questions
1. In the OpenHands session breakdown, which part of the prompt took the largest share of tokens, and why does that matter for harness design?
2. Why can an autoregressive transformer work without positional encodings (NoPE), whereas a bidirectional encoder cannot?
3. How do GQA and MLA shrink the KV cache differently, and why does shrinking the KV cache matter for serving?
4. Name two common harness mistakes that accidentally break prompt/KV caching, and what cache hit rate you should aim for.
5. Why did OpenHands' context compression pass SWE-bench with no score drop yet fail in real usage, and how should a harness design compaction to avoid those failures?

## My notes
