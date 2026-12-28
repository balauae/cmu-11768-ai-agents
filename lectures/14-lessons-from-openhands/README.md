# Lecture 14: Lessons from OpenHands

- Video: https://www.youtube.com/watch?v=VAzZkT68h2Q
- Date watched: 2026-12-28

## Summary
Graham Neubig gives a practical, experience-driven lecture on building OpenHands, an open-source, model-agnostic coding agent, and how product pain points turn into research. He traces the history from non-agentic code generation (2016-2023) through SWE-bench, the Devin demo (March 2024) and OpenDevin, to coding agents actually working from late 2024 (Claude Sonnet 3.5/3.7), with 2026 being "the year of deployment and interfaces". He walks through the OpenHands Software Agent SDK (v2 harness): good defaults you can tear out, action/observation tools, persistent conversations, condensation (compaction), sandboxed workspaces and confirmation policies. He argues for single agents with skills + MCP over fixed multi-agent workflows, while naming the cases where sub-agents help. He ends with where agents run, which interfaces people use, and automations (issue triage, PR review) as a loop that produces training data for improving the system (Skill Refiner).

## Key ideas
- Harness philosophy: unlike Pi's bare-bones core, the OpenHands SDK ships strong defaults (model, tools, state, workspace) that can each be swapped out; a SWE-bench-capable agent is about 10 lines (model + terminal, file editor and task tracker tools).
- Tools are an Action -> Executor -> Observation interface; conversations persist by ID and can be restored from stored events.
- Condensation (what Anthropic calls compaction) summarizes older events while keeping the original instructions and recent work; it is triggered every N turns or at about 3/4 of the model's context window.
- Safety is built in: run inside a sandbox (or route commands to one programmatically), a confirmation policy for what may run autonomously, and an optional per-step security analyzer.
- "Don't sleep on single-agent systems": as instruction following improves, one agent with a simple tool set (edit files, run commands, browse) plus just-in-time skills (formerly "microagents") and MCP replaces fixed role pipelines like CodeR.
- Multi-agent still helps for three reasons: parallel efficiency, independent review (a fresh-context reviewer is harsher than self-review), and cost/context control (sub-agents return only what matters; cheaper models for easier work). Context hand-back and integration are hard, and it often costs more tokens.
- Where and how: people prefer local agents for hands-on coding and the cloud for background/non-coding work; CLI is the most-used interface, then the IDE. In a study, agent users finished about twice the tasks in half the time vs Copilot users, but complained of boredom and hard verification.
- Automations (trigger -> gather context -> isolated workspace -> artifact -> human or policy check) turn repeated work into a machine-learning problem; Skill Refiner mines success/failure traces with delayed feedback (e.g. maintainer rejects an "LGTM") into evidence-gated instruction edits.

## Harness takeaway
How this applies to building agent harnesses:
- Prefer one capable agent plus skills and MCP pulled in just in time over a fixed multi-agent pipeline; add sub-agents only for parallelism, independent review, or context/cost isolation.
- Use a fresh-context reviewer agent to check work; it doesn't inherit the doer's justifications.
- Build compaction in from day one: keep the original task and recent steps, summarize the middle, trigger on tokens (~3/4 of the window) or turns.
- Make safety part of the harness: sandboxed workspace, confirmation policy, per-step security analyzer, and be wary of one agent with SSH into every machine (one compromise = all machines).
- Treat recurring automations as data: log outcomes and later human feedback, then refine skills/prompts from clustered failures with an evidence gate before merging (Skill Refiner beat GEPA and Trace2Skill baselines in the lecture). Rigorous evals for fuzzy tasks are the bottleneck.
- Keep personal context in the cloud (GitHub, MCP-connected services) so ephemeral sandboxes can pull it fresh; for clusters, run the agent on the machine (agent server/tunnel) instead of SSH-ing per command.

## Papers & links mentioned
(Some names come from auto-captions; spelling may differ slightly.)
- SWE-bench (2023)
- Devin demo by Cognition (March 2024); OpenDevin, later OpenHands
- SWE-agent; OpenDevin CodeAct agent (May 2024)
- CodeR (specialized-role multi-agent issue resolution); MetaGPT
- Blog: "Don't Sleep on Single-agent Systems" (Graham Neubig, late 2024)
- "Coding Agents with Multimodal Browsing are Generalist Problem Solvers" (OpenHands-Versa)
- "Effective strategies for asynchronous software engineering agents" (evaluated on PaperBench and Commit0)
- Benchmarks: SWE-bench Milestone (as heard), ProgramBench
- Skill Refiner (OpenHands internship paper), compared against GEPA and Trace2Skill
- Copilot vs OpenHands user study (time and task completion)
- Tools/harnesses: OpenHands Software Agent SDK, mini-SWE-agent, Pi, OpenCode, Claude Code, Codex CLI

## Self-check questions
1. How does the OpenHands SDK's design philosophy differ from Pi's, and what does a minimal OpenHands agent need?
2. What does condensation keep and drop, and what are the two ways to trigger it?
3. Why did Neubig resist fixed multi-agent workflows, and what replaces them in a single agent?
4. Give the three reasons multi-agent setups still help, and two reasons they are hard to get right.
5. How does Skill Refiner turn delayed reviewer feedback into better instructions, and why is evaluation the bottleneck?

## My notes
