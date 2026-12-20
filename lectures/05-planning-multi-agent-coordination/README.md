# Lecture 5: Planning & multi-agent coordination

- Video: https://www.youtube.com/watch?v=S8v-dR4s29M
- Date watched: 2026-12-20

## Summary
Daniel Fried covers how agents represent, decompose, execute, and revise plans across long-horizon tasks — and when explicit planning helps versus hurts. He traces planning from chain-of-thought and prompting decompositions (Least-to-Most, Decomposed Prompting) and classical logic-based planning (STRIPS/PDDL) to modern LLM agents, where environment actions reveal new information, can fail, or cause irreversible changes, making **replanning** essential. The lecture surveys plan representations (natural language, dependency graphs/DAGs, and executable code), modular planner–executor splits (UGround, Plan-and-Act, SayCan), empirical failure modes like overthinking and context poisoning on long horizons (Vending-Bench), and human-in-the-loop plan steering (Cursor Plan Mode). He closes with two CMU systems that operationalize multi-agent planning at scale: **RAO (Recursive Agent Optimization)** for RL-trained code-based recursive sub-agent orchestration, and **MACU (Multi-Agent Computer Use)** for DAG-based parallel execution with manager-driven replanning on long-horizon web/desktop tasks (Odysseys).

## Key ideas
- **Plans vs. skills & the commitment–adaptability trade-off:** Skills (Lecture 4) are reusable across tasks, whereas a plan is task-specific — a proposed representation of future actions, subgoals, and dependencies. Committing to a plan improves human oversight, trust, and parallelism, while replanning from environment feedback preserves adaptability at the cost of predictability ("everyone has a plan until they get punched in the mouth").
- **From CoT and classical planning to LLM agents:** Prompting decompositions (**Least-to-Most**, **Decomposed Prompting**, **Recursive Language Models**) showed breaking hard problems into typed subtasks shrinks context per step and enables specialized or cheaper models. Classical planning (**STRIPS**, **PDDL**) relied on explicit predicates, preconditions, effects, and search (BFS/DFS/A*), whereas LLM agents operate with implicit world knowledge — shifting planning from exhaustive search to checking feasibility and reacting to environment feedback.
- **Plan representations & workflows vs. agents:** Plans can be natural language (flexible, human-editable, e.g., Cursor/Claude Code/Codex plan modes), dependency graphs/DAGs (explicit parallelism and replanning), or executable code (loops, retries, and calls to specialized APIs/models, as in code-as-plans and **Binder**). Anthropic's *Building Effective Agents* recommended starting with fixed **workflows** before open-ended agents; while stronger models need less rigid scaffolding (and Anthropic later deprecated that post), workflows remain safer on unfamiliar domains.
- **Modular planner–executor splits & action affordances:** Separating planning from execution lets you optimize or swap components independently — e.g., **UGround** paired GPT-4o planning with a specialized 7B GUI grounding model, and **Plan-and-Act** used a teacher LLM to segment and label successful trajectories into training data for separate planner and executor models. In robotics, **SayCan** addressed action applicability by multiplying an LLM's step probability by a learned affordance value function predicting whether the robot can execute that step in the current state.
- **Environment interaction beats overthinking:** Reflecting and replanning on failure feedback (e.g., **ALFRED**) is crucial in partially observable worlds. Compute-allocation comparisons show spending tokens on *more environment interaction* generally outperforms spending those same tokens on longer pre-action chains of thought. On SWE-bench, an **overthinking** study (Graham Neubig et al.) found that spending excessive reasoning tokens relative to useful environment actions — or quitting early / making harmful edits — strongly negatively correlates with benchmark accuracy.
- **Long-horizon compounding errors & context poisoning:** On multi-hundred-step tasks like **Vending-Bench** (222 simulated days, ~25M tokens), small per-step accuracy gains (e.g., 90% → 99.9%) dramatically extend solvable horizon length because errors compound multiplicatively. Worse, errors left in past context *poison* future predictions — an effect that hits larger models hardest (e.g., Qwen 3 32B dropping more sharply under injected context errors), though RL training helps models learn to recover.
- **Code plans as a security boundary & human steering:** Structured code-workflow plans harden web agents against prompt injections and adversarial product-image attacks (Chen Wu & Aditi Raghunathan) by enforcing deterministic selection logic (e.g., picking the highest-rated item under $200 in code) instead of letting untrusted page content sway the choice. For human oversight, **Cursor Plan Mode** demonstrates read-only codebase exploration → clarifying questions → an editable Markdown plan + to-do list before clicking Build.
- **Training & executing multi-agent plans (RAO & MACU):** **RAO (Recursive Agent Optimization)** uses RL to train a model to write Python `async`/`await` plans that recursively spawn context-isolated sub-agents in parallel or sequence, generalizing from medium-depth training tasks to deeper ones. **MACU (Multi-Agent Computer Use)** uses a strong manager model to generate a subtask DAG, runs subtasks in parallel with cheap local worker models (e.g., Qwen 3.5 4B), and lets the manager inspect results and replan — lifting Odysseys success rates sharply from ~25% (static graph) as more replanning steps are allowed.

## Harness takeaway
How this applies to building agent harnesses:
- **Match orchestration rigidity to model reliability:** Start unfamiliar or high-stakes tasks with an explicit plan or DAG (and human sign-off before irreversible actions, like Claude Code's permission-mode framing or Cursor's read-only exploration → editable Markdown plan), relaxing scaffolding only where models reliably self-correct.
- **Exploit asymmetric model routing & context isolation:** Put a strong frontier model in the manager/planner role and cheap/fast models on bounded subtasks (MACU/RAO style). Isolating each sub-agent's context prevents context bloat and limits context poisoning from earlier mistakes.
- **Prefer interaction + iterative replanning over long upfront CoT:** Don't let an agent burn huge reasoning budgets before touching the environment (the overthinking trap). Favor cheap read-only probes, allow the manager to modify the task graph when subtasks fail or return unexpected data, and keep plans revisable.
- **Use programmatic plans to isolate untrusted data:** When an agent processes untrusted web or external inputs, keep control flow and selection criteria (filtering, ranking, budget caps) in deterministic code rather than free-form LLM judgment so prompt injections or adversarial content can't hijack the final action.

## Papers & links mentioned
- [CMU 11-768 Course Site](https://www.cmu-agents.com/)
- **Chain-of-Thought & Reasoning** — Kojima et al. ("Let's think step by step"), **STaR**, **DeepSeek-R1** / **o1**
- **Least-to-Most Prompting** (ICLR), **Decomposed Prompting**, and **Recursive Language Models** — decomposing complex problems into typed, sequential/recursive subtasks
- **STRIPS** & **PDDL** — classical logic-based planning (predicates, preconditions, effects, BFS/DFS/A*) and PDDL evaluation for LLMs
- **Code-as-plans** (robotics) & **Binder** — generating programs that call domain APIs and neural primitives
- Anthropic, *Building Effective Agents* — fixed workflows vs. open-ended agents (later deprecated as models improved)
- **UGround** — 7B visual GUI grounding model paired with a strong planner (GPT-4o)
- **Plan-and-Act** — teacher LLM segmenting and labeling trajectories to train separate planner and executor models
- **SayCan** — multiplying LLM step probabilities with a learned robotics affordance value function
- **ALFRED** — embodied household benchmark illustrating reflection/replanning from failure feedback
- **Thinking vs. Acting compute trade-off** & **Overthinking in coding agents** (Graham Neubig et al.) — measuring overthinking vs. SWE-bench accuracy
- **Vending-Bench** — 222-day, ~25M-token long-horizon business benchmark, plus compounding-error and context-poisoning analysis (including Qwen 3 32B)
- **RAO (Recursive Agent Optimization)** (Apurva Gandhi, Graham Neubig et al., CMU) — RL-trained `async`/`await` code plans spawning recursive sub-agents
- **Structured code-workflow web defenses** & adversarial product-image attacks (Chen Wu, Aditi Raghunathan)
- **Cursor Plan Mode** (demoed in lecture), **Claude Code** plan/permission mode, **Codex**
- **Odysseys** (real donated browsing-history web benchmark) & **MACU (Multi-Agent Computer Use)** (Jing Yu Koh, Ruslan Salakhutdinov, Daniel Fried, CMU) — DAG manager + parallel sub-agent workers + iterative replanning

## Self-check questions
1. How does an agent *plan* differ from a *skill* (Lecture 4), and what is the core trade-off between committing to a plan upfront versus replanning on the fly?
2. Why does spending extra compute on more environment interaction often beat spending it on longer pre-action chains of thought, and what failure modes characterize "overthinking" in coding agents?
3. Why can past mistakes in a long-horizon trajectory *poison* future steps — even more sharply for larger models like Qwen 3 32B — and how do RL training and sub-agent context isolation mitigate this?
4. How do **RAO** and **MACU** each represent and execute multi-agent plans, and what did MACU's ablations show about pairing a strong manager with a cheap worker and allowing multiple replanning steps?

## My notes
