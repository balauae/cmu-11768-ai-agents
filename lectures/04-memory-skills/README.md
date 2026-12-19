# Lecture 4: Memory & skills

- Video: https://www.youtube.com/watch?v=6zigF2a-2Pw
- Date watched: 2026-12-19

## Summary
Daniel Fried moves beyond single-task context management (Lecture 3) to how agents store, retrieve, update, and induce knowledge across tasks in external stores. He frames three timescales of agent adaptation — in-context working memory, external artifacts (memory & skills), and model weight updates — highlighting external artifacts as model-portable and human-inspectable. The first half covers human-authored skills under the Agent Skills standard (`SKILL.md` with YAML metadata, optional `scripts/`, `references/`, `assets/`, and 3-level progressive disclosure) alongside empirical lessons from SkillsBench and OpenHands. The second half surveys automatic memory systems (MemGPT, Mem0, Reflexion, Synapse) and online skill induction from experience — comparing text workflows (AWM), executable code skills (ASI, SkillWeaver, PolySkill), learning from failures (ReasoningBank), frequency-based memory eviction, and end-to-end RL over multi-task sequences.

## Key ideas
- **Three ways agents retain experience:** (1) In-context window (within a task), (2) external stores/artifacts (across tasks, model-portable and human-editable), and (3) weight updates via SFT/RL (model-specific). External memory can hold raw episodes/trajectories (highest fidelity, highest token cost), extracted facts, or abstracted reusable skills.
- **Agent Skills standard & progressive disclosure:** Skills live as a folder with a required `SKILL.md` (YAML `name` + concise `description`, followed by instructions) plus optional `scripts/`, `references/`, and `assets/`. Progressive disclosure keeps context lean: Level 1 loads only YAML metadata into the system prompt; Level 2 loads the full `SKILL.md` via a tool call (e.g., `skill_view`); Level 3 loads scripts/references on demand.
- **SkillsBench findings & evaluating skills:** Across ~400 tasks, ~4 agent frameworks, and ~18 models, curated skills improve average pass rates, but tasks needing fewer skills benefit more, irrelevant skills can distract models and hurt performance, and asking models to author skills *a priori* from a task description alone makes performance worse. Effective skills should be grounded in real past interactions and evaluated (e.g., OpenHands' PR-review loop using an LLM judge over human-adopted review comments).
- **Foundational agent memory (CRUD & trajectories):** **MemGPT** introduced an OS-style memory hierarchy where tool calls page facts in/out of working context. **Mem0** adds conflict resolution — extracting candidate facts, retrieving top-k similar memories, and deciding to add, update, delete, or ignore (a text analog to DeltaNet). **Reflexion** improves retries via natural-language failure feedback, while **Synapse** and trajectory-RAG methods retrieve full past episodes for new tasks.
- **Text vs. code skill induction:** In online learning across sequential tasks, **Agent Workflow Memory (AWM)** prompts an LLM to extract templated text+action workflows and filters them with a judge model. **Agent Skill Induction (ASI)** instead abstracts trajectories into executable Python tool functions, rewrites and executes the trajectory to verify it before saving, and beats text skills in both accuracy and step efficiency (e.g., 3 tool calls vs. many low-level GUI actions).
- **Testing & generalizing code skills:** Code skills are rigid when environments change (e.g., dropdown vs. radio buttons across shopping sites), but enable software-engineering tooling: **SkillWeaver** runs code linters (catching unused parameters) and reward-model feedback to revise skills, while **PolySkill** uses OOP abstract classes (method stubs like `search`, `checkout`) with site-specific concrete subclasses.
- **Learning from failures & memory pruning:** **ReasoningBank** shows that inducing general natural-language strategies from *failed* trajectories (e.g., avoiding broad OR-queries that return 5,000 results) substantially boosts performance for text strategies — whereas adding negative examples does not help raw trajectories (Synapse) or workflows (AWM). ReasoningBank's ablations also show memory still helps across a reasonable range of imperfect judge accuracies, while retrieving too many memories hurts; frequency/cache-style eviction drops unused skills to reduce distraction.
- **End-to-end RL for skill induction:** Recent ACL 2026 work replaces ad-hoc prompting with reinforcement learning over sequences of similar tasks, directly rewarding downstream task success and skill reuse across non-differentiable memory/retrieval loops.

## Harness takeaway
How this applies to building agent harnesses:
- **Keep the skill index small and conditionally scoped:** Even concise Level 1 YAML headers add up (e.g., ~3,000 tokens in Hermes) and SkillsBench + ReasoningBank both show irrelevant skills degrade accuracy. Load skills by domain/task or retrieve selectively rather than dumping a huge catalog into the system prompt.
- **Combine text + code in the same skill package:** Use `SKILL.md` for flexible judgment and fallback instructions, and `scripts/` for deterministic multi-step actions that cut round-trips and token cost.
- **Never induce skills blind — gate them with execution, linters, and judges:** Ground new skills in real trajectories (not *a priori* prompts), validate programmatic skills by executing and linting them before promotion, and treat skills as living artifacts with a full lifecycle (add, update, merge, and frequency-based eviction).
- **Capture failure strategies, not just happy paths:** For self-improving harnesses, storing concise textual "how not to fail" heuristics from failed runs (ReasoningBank style) gives much higher leverage than archiving raw failed trajectories, and closes an outer improvement loop without touching model weights.

## Papers & links mentioned
- [CMU 11-768 Course Site](https://www.cmu-agents.com/)
- OpenHands blog post on skills & PR code-review skill evaluation case study
- Agent Skills standard (`SKILL.md` + progressive disclosure) & Hermes agent (`skill_view`, `skill_manage`)
- **SkillsBench** — benchmark evaluating curated & model-generated skills across agent frameworks and models
- **MemGPT** (2023) — OS-inspired external memory hierarchy for LLMs
- **Mem0** — embedding retrieval + LLM add/update/delete memory management (compared to **DeltaNet** from Lecture 3)
- **Reflexion** — natural-language verbal feedback for iterative agent self-improvement
- **Synapse** — trajectory-level episodic memory retrieval ("RAG for agents")
- **Voyager** — hierarchical, composable code skill library for Minecraft agents
- **DreamCoder** — program induction via iterative library abstraction
- **Agent Workflow Memory (AWM)** (Zora Wang, Graham Neubig, Daniel Fried, CMU) — online induction of templated text+action web workflows
- **Agent Skill Induction (ASI) / Inducing Programmatic Skills** (Zora Wang et al.) — inducing verified executable code tools from trajectories
- **SkillWeaver** — iterative code-skill verification and revision using linters and reward models
- **PolySkill** — abstract classes + site-specific concrete skill implementations for cross-site generalization
- **ReasoningBank** (Google) — learning general textual strategies from both successes and failures, plus judge-accuracy and retrieval-size ablations
- Frequency/caching-based memory eviction & recent ACL 2026 papers on RL for multi-task skill induction

## Self-check questions
1. What are the three levels of progressive disclosure in the Agent Skills standard, and why does having too many skills in context still hurt even when Level 1 metadata is short?
2. Why did SkillsBench find that asking an LLM to write a skill *a priori* from a task description alone hurts performance compared to inducing or authoring it from real trajectories?
3. What are the key trade-offs between textual workflows (AWM) and executable code skills (ASI), and how do SkillWeaver and PolySkill address code skills' weaknesses?
4. In ReasoningBank, why did adding failed trajectories improve textual strategy memory but not raw trajectory memory (Synapse) or workflow memory (AWM)?

## My notes
