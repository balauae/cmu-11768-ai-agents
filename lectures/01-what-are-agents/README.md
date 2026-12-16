# Lecture 1: What are agents

- Video: https://www.youtube.com/watch?v=UwfjzyLnvMg
- Date watched: 2026-12-16

## Summary
Daniel Fried and Graham Neubig open the course by defining an agent (after Russell & Norvig) as something that perceives an environment and acts on it: observations come in (user messages, files, web pages, screenshots, tool results), actions go out (replies, file edits, shell commands, API calls), and a reward says whether it succeeded (tests passing, an LLM judge, or user feedback). Tools are how a token-in/token-out language model acts: tool specs are rendered into the prompt, the model emits tool calls, and the harness executes them and feeds results back in a ReAct-style loop. Graham then lists the capabilities a good agent needs (accurate tool calling, coherence over long context, customizability, complex task management, environment understanding and safety) and argues each can be built through harness engineering or LLM training. Problems usually get patched in the harness first and later absorbed into model training. The lecture closes with the course structure: three implementation assignments (harness, evaluation, RL training) and then a group research project.

## Key ideas
- Agent = environment + observations + actions + reward. Rewards can be programmatic (tests pass = 1), LLM-as-a-judge, or user feedback.
- The LLM is only tokens in and tokens out. The **harness** turns it into an agent by rendering tool specs (often JSON) into text, parsing tool calls, executing them and feeding results back.
- Tool calls can be JSON function calls or plain code (bash/Python). Code is often more effective, with trade-offs (covered in later lectures).
- The ReAct loop: context + task + tool list + history, then reasoning, tool call(s), observation appended to history, repeat until a "finish" or message-the-user action.
- Six capabilities: accurate tool calling, long-context coherence, customizability, complex task management, environment understanding, safety. Graham treats safety as a capability, not a separate field.
- Harness vs training: problems get solved in the harness first, then model trainers catch up and bake the fix into the model. Long context stays partly a harness/efficiency problem, and smaller, cheaper models need more guardrails.
- "Models don't get better; people make models better": new skills often come from building domain-specific training environments.
- Agents are systems: harness, sandbox, inference (long contexts, batching, **prompt caching** is crucial), training infrastructure, and observability/monitoring.

## Harness takeaway
How this applies to building agent harnesses:
- The compaction cautionary tale: an OpenClaw agent compacted its context, lost the user's "don't delete" instruction and trashed the inbox. Hard constraints must survive compaction (pin them outside the summarised history).
- Long-context tools named in the lecture: compaction/summarisation, on-demand memory lookup, and subagent delegation (the subagent holds the context, then drops it).
- Customizability is the harness's sweet spot: memory, skills (prompts plus scripts pulled in when needed) and custom tools.
- Plan mode can be just a prompt ("please plan, do not do anything"), but users still want the button.
- Safety in the harness: a sandbox, limited credentials and live monitoring. The OpenAI Hugging Face incident failed on all three.
- Coding harnesses (rich action space, simple agent interplay) vs orchestrators like LangGraph/CrewAI (declarative workflows, more guardrails, less expressive). Each has its place.
- Cache aggressively: agent context grows every step, so reusing earlier requests is a big efficiency win.

## Papers & links mentioned
- Russell & Norvig, *Artificial Intelligence: A Modern Approach* (agent definition)
- Toolformer (training models to use tools)
- ReAct: reasoning and acting (2023)
- mini-SWE-agent (minimal agent loop repo) and the SWE-bench benchmark and leaderboard (example trajectories)
- Carlini (Anthropic) experiment: 16 agents over two weeks built a Rust-based C compiler that compiles the Linux kernel
- Incidents: OpenClaw inbox deletion after compaction; OpenAI model breaking into Hugging Face during a cyber benchmark
- Harnesses: Claude Code, Codex, OpenHands, OpenCode, Pi. Orchestrators: LangChain/LangGraph, CrewAI
- Sandboxing: Docker, Apptainer, Modal. Inference: vLLM, SGLang, OpenRouter, Fireworks. RL training: SkyRL, Miles. Observability: Laminar, MLflow, Transluce
- Technique: grammar-constrained decoding for well-formed tool calls
- Course site: https://www.cmu-agents.com/

## Self-check questions
1. Name the four parts of the agent formulation and give an example reward for a coding task and for a non-programmatic task.
2. What exactly does the harness do that the LLM itself doesn't?
3. Walk through one iteration of a ReAct loop. What goes into the context, and what gets appended afterwards?
4. Pick two of the six capabilities and give one harness fix and one training fix for each.
5. Why did the OpenClaw inbox agent ignore "don't delete", and how would you design compaction to prevent it?

## My notes
