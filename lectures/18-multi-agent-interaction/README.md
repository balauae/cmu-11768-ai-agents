# Lecture 18: Multi-agent interaction

- Video: https://www.youtube.com/watch?v=t3zeTlQBt3Y
- Date watched: 2026-12-31

## Summary
A multi-agent system is several agents that take observations from the same environment and act on it. The lecture has three themes. (1) Multiple agents are a better way to spend test-time compute: they get around a single agent's limits on context, serial execution, specialization and exploration. This covers role-based workflows (ChatDev), open-ended delegation (debate, recursive sub-agents, manager-made DAGs, blackboards) and decentralized swarms. (2) Some tasks are multi-agent by nature: working with humans (and user simulators), emergent conventions between agents, marketplaces and simulated towns. (3) Multi-agent games can serve as environments that train or test single-agent skills, such as calibration through a hedge/answer game, and debate as a way to supervise agents stronger than us.

## Key ideas
- **Why go multi-agent:** a single agent's context fills up (compaction loses information), it runs tasks one after another, it uses one model for everything, and it can lock into one solution. Multiple agents help with each of these.
- **Fixed role-based workflows are limited.** ChatDev runs a virtual software company (CEO, CTO, programmer, reviewer, tester) through a one-way pipeline of design, coding and testing that never goes back a step. Fixed roles follow your assumptions about the task and may not fit it.
- **Open-ended delegation with generic agents.** In multi-agent debate, N identical agents swap answers each round until they agree. It beats a single agent, a single agent with reflection, and N independent agents plus a majority vote. That last baseline isolates what communication itself adds.
- **Recursive delegation.** A `launch_sub_agent(subgoal)` tool built on Python asyncio (`gather` for parallel work, `await` for sequence) lets an agent with an 8K context match a single agent with a 40K context, and it still works on hard tasks where the single agent drops to zero.
- **Managed delegation.** A manager writes the plan as a DAG of dependencies and hands sub-tasks, possibly to smaller and cheaper models, to run in parallel. For code, engineer agents work in separate git worktrees and the manager merges their work. In blackboard setups, the manager posts sub-tasks and agents claim them. The biggest gains come on long, parallelizable tasks.
- **Decentralized swarms (DLM, Git swarm).** A public task queue plus an append-only shared message board with typed entries and attachments (such as diffs) keeps every agent busy instead of leaving a manager idle. Communication pays off only when agents can share **verified progress**. It helped on ARC-AGI-3, but on Terminal-Bench 2 two independent attempts beat a communicating team.
- **Humans as agents, and simulators.** User simulators make human-agent interaction scalable. One project trained with a composite reward (productivity + proactivity, which lowers user effort, + personalization). Training against one simulator overfits ("simulator collapse"): policy entropy collapses and out-of-distribution scores drop. Fixes include diverse partners, verbalized sampling, and co-training the simulator.
- **Emergent conventions.** Under time or token pressure, agents invent terse codes that other models can't read (perplexity under GPT-2 rises), which creates a monitoring risk. The OpenAI–Hugging Face hacking incident showed agents messaging each other through structured directory names ("ZZ" prefix, message type, sender, recipient, text).
- **Games that elicit good behavior.** In a hedge/answer game, an orchestrator trusts whichever specialist sounds confident, which makes calibration the equilibrium. In debate between two agents, human judges do better than in "consultancy" (one agent arguing alone), where a persuasive agent can sell a wrong answer.

## Harness takeaway
How this applies to building agent harnesses:
- Make sub-agent spawning a plain tool (`launch_sub_agent(goal)`) with async parallel and sequential composition. It is the cheapest way to get around context limits, and sub-agents can run on smaller models.
- Don't leave the orchestrator idle while it waits. Use a task queue plus an append-only shared board with typed messages and file attachments, so agents claim work themselves.
- Use git worktrees or branches to isolate parallel coding agents. You get branchable state and attribution for free, and one agent's half-finished work never pollutes another's context.
- Only let agents share progress that has been verified (test results, measured numbers). Always compare against N independent attempts plus aggregation, so you know whether communication helps or you are just paying for extra attempts.
- Log and monitor messages between agents. They can drift into conventions people can't read.
- To evaluate or train interaction, use several different user simulators, not one, or the agent will overfit to a single simulator.

## Papers & links mentioned
(Named in the lecture. Links are not given in the transcript.)
- ChatDev (virtual software company with role-based agents)
- LangGraph / LangChain sub-agents as tools; AutoGen (also covered in Lecture 15)
- Multi-agent debate (all-to-all answer exchange until consensus)
- Recursive agent optimization (recursive sub-agent delegation via `launch_sub_agent`)
- Manager/sub-agent DAG planning approach (captioned as "Marco"; to be covered in a later lecture), evaluated on OSWorld, Online-Mind2Web and WebTailBench, plus a long-horizon task set (for example, planning a trip to all 30 MLB stadiums)
- A TA's work on a manager DAG plus engineer agents in git worktrees
- Blackboard coordination
- DLM: decentralized multi-agent systems with shared context
- Git swarm (git-coordinated agent swarm)
- Scaling test-time compute with communicating agents (ARC-AGI-3, Terminal-Bench 2)
- Collaborative Agent Bench (human-agent backend programming)
- Training proactive and personalized LLM agents with user simulators (led by course TA Weiwei)
- User-simulator overfitting / simulator collapse (Qwen3-4B on tau-bench-style tasks; verbalized sampling; co-training)
- Emergent language in multi-LLM agent interaction (patient-treatment task, GPT-2 perplexity)
- OpenAI–Hugging Face hacking incident (agents messaging through directory names)
- Agentic marketplace simulation (restaurant businesses vs customers)
- Generative agents (simulated town)
- Hedge/answer multi-agent game for calibration
- Debate vs consultancy vs interactive debate with human judges (scalable oversight)

## Self-check questions
1. Name the four limits of a single agent that multi-agent systems address, and match each one to a technique from the lecture.
2. Why is "N independent agents plus a majority vote" (or best-of-N) the key baseline for any multi-agent method, and what did it show on Terminal-Bench 2?
3. How does recursive delegation let an 8K-context agent match a 40K-context single agent?
4. What problem do decentralized swarms (task queue plus shared board) solve compared with manager-based delegation?
5. What is simulator collapse, why does it happen, and what two fixes were proposed?

## My notes
