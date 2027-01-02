# Lecture 20: Reranking & critic models

- Video: https://www.youtube.com/watch?v=0ju3yJP47JM
- Date watched: 2027-01-02

## Summary
The first of two search lectures (the next is a guest lecture from JY Koh on tree search within a trajectory). This one works at the trajectory level: sample many whole trajectories, then pick one, refine one, or combine them. Pass@k measures how good the candidate set is (the upper bound for any selector), and the gap between pass@k and what a real selector achieves is the main thing to watch. Selection can use ground-truth checks (proof checkers, reference tests), predicted correctness (generated tests, reward models / LLM judges), or consensus across samples (self-consistency, a form of minimum Bayes risk). Refinement (Reflexion-style feedback and retry) is sequential and can flip right answers to wrong, and Parallel-Distill-Refine combines breadth and refinement by summarizing many candidates into context for the next round. The lecture ends with harness optimization: Meta-Harness uses a coding agent to rewrite the harness from logs of past runs, and a follow-up alternates harness optimization with fine-tuning the weights.

## Key ideas
- **Best-of-N from parallel rollouts.** Run several copies of the environment at once, sample actions with batched LLM calls, and get different trajectories. Many recent models fix temperature at 1.0 (to match RL training), so diversity has to come from elsewhere.
- **Pass@k = 1 - (1 - p)^k** assuming independent attempts. It is idealized but useful: it's exact when you can verify perfectly (e.g. Lean proofs, full test coverage), it's the upper bound on any selection method, and in RL it tells you how good the candidate pool is. If pass@k is low, fix diversity before fixing selection.
- **Ways to raise coverage:** sample more, raise temperature (if allowed), generate several answers in one pass that differ on purpose (verbalized sampling), use different prompts, strategies or personas per attempt (mode conditioning), or train directly for pass@k.
- **Selection is the hard part.** In the 2021 Codex paper and in Large Language Monkeys, pass@k keeps climbing while practical selectors barely beat random choice.
- **Selectors:** ground-truth checks; generated tests (CodeT, fuzzing); reward models, either a prompted off-the-shelf LLM or a fine-tuned verifier trained on labeled agent trajectories (the SWE-Gym work on SWE-bench); and consensus: group candidates by final answer or execution result and pick the largest group (self-consistency, AlphaCode, MBR-Exec), which is minimum Bayes risk.
- **Imperfect judges cost a lot.** With a judge that accepts 95% of correct answers but also 10% of wrong ones, near-100% pass@k drops to about 75%. A judge with no signal is no better than one sample, and a biased one is worse.
- **Refinement is serial and error-prone.** Reflexion has an evaluator (score), a reflector (natural-language feedback) and a retry. Self-Debugging and Self-Refine apply the same idea to code and self-judging. Errors come from bad judgments and from the model misusing feedback, and correct answers can flip to wrong.
- **Treat test-time scaling as a system.** Measure each part with oracle inputs: judge accuracy on sets known to contain the right answer, and feedback use with known-good feedback.
- **Combine breadth and refinement.** Parallel-Distill-Refine summarizes many candidates and conditions new attempts on that summary. A Meta SWE-bench case study adds structured trajectory summaries (key discoveries, solution approach) and recursive tournament voting (pairwise judge, 8 sampled judgments with majority vote), winnowing 16 rollouts to 4, aggregating and re-rolling 16. That beat single-track reflection (69.8 to 70.8) and random selection, at a large inference cost.

## Harness takeaway
How this applies to building agent harnesses:
- Log pass@k alongside final accuracy. The gap between them tells you whether to invest in diversity (prompts, personas, strategies) or in selection (verifiers, judges).
- Build rollouts to run in parallel: cheap environment copies (sandboxes/containers) plus batched model calls make best-of-N practical.
- Prefer ground-truth or execution-based checks (tests, compilers, result-grouping) before LLM judges, and measure the judge's accept-correct and accept-wrong rates, since its false-positive rate caps the whole system.
- Judge compact structured trajectory summaries rather than raw tool logs, and when many candidates won't fit in context, use a pairwise tournament with several sampled judgments and a majority vote.
- Harness code itself is now an optimization target: Meta-Harness keeps full past code, scores and traces in a file system and lets a coding agent propose edits. Keep your harness runs fully logged so this kind of search is possible, and note that model and harness can be co-optimized.

## Papers & links mentioned
- Codex paper (2021), pass@k and temperature study
- Verbalized sampling
- Mode conditioning (CMU)
- Papers that train for pass@k (CMU), including differential smoothing and one the transcript renders as "MaxRO"
- Large Language Monkeys (scaling candidates; gap between coverage and selection)
- AlphaCode; MBR-Exec; CodeT; fuzzing-based test generation
- SWE-Gym (Jiayi Pan et al., with Graham Neubig): trained trajectory verifier on SWE-bench (the transcript renders it as "SweeGen")
- Self-consistency; Welleck et al. survey of meta-generation strategies (MBR derivation)
- Reflexion; Self-Debugging; Self-Refine
- A paper showing refinement can flip correct answers to incorrect on QA tasks (not named in the lecture)
- Parallel-Distill-Refine (PDR)
- Meta SWE-bench paper with structured trajectory summaries and recursive tournament voting (not named in the transcript)
- Meta-Harness
- A method that alternates rejection-sampling fine-tuning with Meta-Harness optimization (the transcript renders its name as "whale")

## Self-check questions
1. Derive pass@k for success probability p and explain three reasons it's useful even though it assumes a perfect selector.
2. Why is raising temperature often not an option with recent models, and what are other ways to increase candidate diversity?
3. How is majority voting over final answers a form of minimum Bayes risk, and how does it extend to agents that execute code?
4. With a judge that accepts 95% of correct answers and 10% of wrong ones, why does best-of-N fall well short of pass@k, and how would you diagnose whether the judge or the generator is the bottleneck?
5. How do Parallel-Distill-Refine and recursive tournament voting combine breadth and refinement, and what do they cost compared with plain best-of-N?

## My notes
