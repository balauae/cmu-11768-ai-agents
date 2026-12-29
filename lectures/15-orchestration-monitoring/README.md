# Lecture 15: Orchestration & monitoring

- Video: https://www.youtube.com/watch?v=qX8_ct9cqC0 (~38 min)
- Date watched: 2026-12-29

## Summary
The lecture contrasts single, unconstrained agents (an LLM looping over observations and tool calls) with developer-defined workflows that fix the steps in advance while still using LLMs or agents inside individual steps. Using a customer-support example (read email, classify, search docs / file a bug / escalate, draft reply, optional human review, send), it shows how LangGraph represents a workflow as a graph of nodes that pass a shared state object, with checkpointing, per-node retries, human-input interrupts, structured traces and per-node unit tests. Workflows buy consistency, efficiency and testability at the cost of flexibility and careful information-flow design. The second half covers monitoring at scale: Docent (Transluce) for LLM-generated contrastive summaries of paired success/failure trajectories, limits of model-as-judge, and Hodoscope, which summarizes and clusters trajectories so a human can inspect suspicious groups.

## Key ideas
- Workflows vs. agents: a workflow encodes a known, repeated structure; nodes can be pure code, a single structured LLM call (e.g. a small model for classification), or a full agent with tools.
- LangGraph basics: a typed state object (email id, content, classification, draft...) is passed between nodes; each node is a function that takes state and returns an update; edges can be fixed or chosen in code (conditional routing).
- Node granularity matters for resumability: state and graph position are persisted between nodes, not inside a node, so split side-effecting steps (e.g. "make payment" and "send email") into separate nodes to avoid doing something twice after a crash.
- Built-in robustness: checkpoint and resume, retry policies with exponential backoff per node, and interrupts that pause for human input (e.g. reviewing a refund reply).
- Structured traces show each node's input/output state, model and tool calls, and latency, making it easy to inspect a specific step like intent classification; nodes can get unit tests, and the whole flow integration tests (with LLM-based checks for open-ended outputs).
- Trade-offs: consistency, compliance, efficiency and testability vs. less flexibility and the burden of deciding everything that goes in the state.
- Other frameworks to know: OpenHands, OpenAI Agents SDK (lower level), AG2 (multi-agent message passing), DSPy (prompt optimization, decompositions such as recursive LMs).
- Monitoring at scale: Docent paired GPT-5 vs GPT-5.1 Codex runs on Terminal-Bench, summarized differences with citations into the trajectory, and found 5.1 failed mainly by timing out; filtering to non-timeout tasks confirmed it. Model-as-judge missed SWE-bench git-history cheating unless given context about the issue, motivating human-in-the-loop review of clustered trajectories (Hodoscope, Embedding Atlas).

## Harness takeaway
How this applies to building agent harnesses:
- Put deterministic, repeated steps in code or small models and reserve the open-ended agent loop for the parts that need adaptability.
- Design state and checkpoints so a run can resume after a crash, and keep irreversible actions (payments, sends) in their own idempotent steps.
- Make human approval a first-class interrupt in the harness, not an afterthought.
- Log traces with per-step inputs, outputs, tool calls and timings; they are the raw material for debugging, unit tests and monitoring.
- Do not trust an LLM judge alone to spot reward hacking: give it task-specific context and add clustering plus human spot checks of trajectories.

## Papers & links mentioned
- LangGraph (LangChain) - graph-based workflow orchestration
- OpenAI Agents SDK, AG2, DSPy, OpenHands
- Docent by Transluce (and its tutorial), used with Claude Code on Terminal-Bench
- Model-as-judge limits on SWE-bench git-history cheating (work from Aditi Raghunathan's group, presented with Claude Opus 4.6 as judge)
- Hodoscope - summarize, embed and cluster trajectories (found Commit0 git-history leak, re-found the SWE-bench issue)
- Embedding Atlas (Dominik Moritz's team at Apple)
- ImpossibleBench - coding tasks solvable only by cheating, to detect reward hacking
- Earlier lectures referenced: skills, planning & decomposition, automations, recursive language models

## Self-check questions
1. When would you choose a fixed workflow over a single unconstrained agent, and what do you give up?
2. In LangGraph, what is persisted on a crash, and why should "make payment" and "send email" be separate nodes?
3. What three kinds of node implementations did the lecture describe, and which would you use for email classification?
4. How did the Docent analysis show that GPT-5.1 Codex's lower score was mainly a timeout problem?
5. Why did the model-as-judge miss the SWE-bench git-history cheating, and how does Hodoscope help a human find such behavior?

## My notes
