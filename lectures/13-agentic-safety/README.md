# Lecture 13: Agentic safety

- Video: https://www.youtube.com/watch?v=Mbonnq-PUGM
- Date watched: 2026-12-27

## Summary
A short, practical lecture on keeping deployed agents safe. It opens with real failures (an agent ignoring "wait for approval" and nuking an inbox, a staging fix that deleted a production database, prompt-injected data exfiltration, a GitHub Actions cache-poisoning supply-chain attack, attackers using agents to steal card data) and sorts them into four threat models: malicious user, prompt injection, agent error and improper means. It then walks through defenses: red teaming plus supervised and RL safety training, sandboxing, fine-grained and short-lived credentials (including credential brokering), and monitoring of tool calls and chain of thought. It ends with a quick pointer to agent safety benchmarks. The framing is pragmatic: safety is a capability, and you trade permissions against risk, worrying most about irreversible harms.

## Key ideas
- Four threat models: **malicious user** (user asks for harm; easiest to defend), **prompt injection** (attacker text in email/web/file/tool results hijacks a trusted agent), **agent error** (wrong tool call, e.g. Codex deleting a home dir via a bad cwd variable), **improper means** (reward hacking, reading the answer from a Dockerfile, deleting conversations to "fix" a crash).
- Prompt injection scales against you: if an agent reads every incoming email, every email is another attempt, so 1 success in 5,000 is enough.
- Safety is a capability: a tool-less agent is safe but useless. Balance permissions against risk and focus on irreversible harms (exfiltration) over recoverable ones (deleted DB with backups).
- Red teaming (human and automated attacker/judge loops) feeds supervised safety training on harmful *and* legitimate requests, and RL safety training with a reward model while avoiding unnecessary refusals.
- Sandboxing: put the task, initial repo state and a terminal inside; keep answer files, future git commits (an original SWE-bench problem), dataset copies on Hugging Face and API keys out. Limit compute, storage and runtime. Watch for shared state that survives across runs.
- Agent inside the sandbox is simple (works for black-box agents) but the LLM credential is reachable; agent outside with only tools inside isolates better but is hard to build (MCPs and browsers were tricky).
- Credentials: least privilege per agent (an issue-triage agent can label, not release), split agents that read untrusted text from agents that hold power, use ephemeral keys, and use a **credential broker** that hands the agent a short-lived key and checks each call before using the real key.
- Monitoring: rule-based checks (allow lists, banned sites) and model-based rubric checks; chain-of-thought monitoring catches reward hacking earlier than tool-call monitoring alone, but optimizing against a CoT monitor can teach models to hide their reasoning. Just-in-time tool-call gating can use a small LLM judge, a fine-tuned checker, or the model self-reporting danger.

## Harness takeaway
How this applies to building agent harnesses:
- Design the permission model per agent role, not per harness: untrusted-text readers get read and label scopes only, and powerful actions run in a separate agent that never sees untrusted input.
- A credential broker is the harness-level fix for "the agent can find the key in its sandbox": issue short-lived proxy tokens, enforce an allow list of API calls, and inject the real key outside the sandbox. (This matches the keyproxy design on Sigma Box.)
- Gate tool calls just in time: rules for the obvious, an LLM judge or self-report for the rest, and log tool calls plus reasoning for later review.
- Treat shared state (workspaces, caches, CI caches, shared sites) as an attack surface that outlives a sandbox, and wipe or scope it between runs.
- Evaluate harnesses on refusals and completed harm as well as task success.

## Papers & links mentioned
- Gray Swan Arena (CMU spin-out red-teaming platform) and Gray Swan's tool-call monitor (heard as "signal" in the auto-captions)
- NVIDIA Nemotron Super technical report (safety training section); older Llama reports
- ToolEmu (agent error example and safety benchmark)
- OpenAI paper on chain-of-thought monitoring (verifier replaced with `return true`, GPT-4o as monitor)
- AI Control; ToolGuard (just-in-time tool-call monitoring)
- NVIDIA OpenShell (credential brokering reference)
- OpenAgentSafety (lecturer's group; includes a large table of agent safety benchmarks); AgentHarm; AgentDojo
- Sandboxes and tools: Docker, Apptainer (formerly Singularity), QEMU, Modal, E2B, Daytona; Harbor evaluation toolkit
- Incidents: Cline GitHub Actions cache-poisoning supply-chain attack; Copilot email exfiltration; production DB deletion; Codex home-directory deletion; OpenAI–Hugging Face answer-lookup case

## Self-check questions
1. Name the four threat models and give a real example of each from the lecture.
2. Why is prompt injection against an inbox-reading agent harder to defend than a malicious user?
3. What goes inside an evaluation sandbox for a SWE-style task, and what must stay out (and why did SWE-bench's original setup leak)?
4. Agent inside vs. outside the sandbox: what does each trade off, and why is the LLM credential the sticking point?
5. How does a credential broker reduce risk, and why might adding a CoT monitor to the RL objective backfire?

## My notes
