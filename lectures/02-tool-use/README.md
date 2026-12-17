# Lecture 2: Tool use

- Video: https://www.youtube.com/watch?v=jXChFB4JSyw
- Date watched: 2026-12-17

## Summary
Graham Neubig defines a tool as an interface through which a language model invokes an external program, and argues tools are what separate an agent from a plain LLM. Tools either extend the model (things it fundamentally can't do, like getting current information or changing the outside world) or facilitate it (things it can do but slowly or unreliably, like multiplying big numbers). The lecture walks through the mechanics: tool schemas rendered into the prompt in each model's own chat format, parsing, a name-to-function registry, validation, execution and results matched back by call ID. It then covers grammar-constrained decoding for well-formed calls, REST APIs vs MCP, parallel tool calling, and how tool use is evaluated (Berkeley Function Calling Leaderboard, OpenRouter's tool-call error rates by provider).

## Key ideas
- Common tool types: textual response (a "finish" tool, or just stop when no tool is called), web search/RAG ("RAG is so alive people think it's dead"), code execution, image generation (the model heavily rewrites the prompt first), and custom APIs.
- Code is a meta-tool: loops, variables and libraries in one action. CodeAct showed higher success with fewer turns, even on ordinary tool-use tasks. The cost: infinite loops, compromised libraries, a broad action space that is hard to constrain, more CPU/disk/memory. So code needs a sandbox.
- Tool calls are just tokens. In one completion you can get thinking, then a user-facing message, then tool calls. Special tool-call tokens are usually added in mid-training, not pre-training.
- Every model family has its own tool-call format (Qwen, Mistral, DeepSeek's DSML...). Parsers aren't portable, and fine-tuning should match the base model's format. Hugging Face `apply_chat_template` handles this.
- Harness pipeline: register tools at init, then each step parse, look up, validate, execute, return an observation. Calls fail at validation (bad args) or execution (e.g. Python that won't run). Each call gets an ID matched to its result. Anthropic rejects a history with a tool call that has no matching result.
- Constrained decoding: JSON Schema can be turned into a context-free grammar, checked by a pushdown automaton. XGrammar masks invalid next tokens to -inf and precomputes tokens that are always or never valid. It still breaks if the model runs out of output tokens mid-JSON, and it never guarantees semantic correctness.
- MCP vs REST: FastAPI gives you a JSON schema for free. FastMCP does the same for MCP. MCP's main edge is security: the agent holds only an MCP key, while the upstream credential (e.g. a GitHub token) stays in the MCP server, so a leak is low-harm. There is an official MCP registry.
- Parallel tool calling works only for independent calls (run them with asyncio.gather). RL with brevity pressure made recent models much better at it, which is why pricier models can be cheaper per task.

## Harness takeaway
How this applies to building agent harnesses:
- Build the dispatch loop around call IDs and always write a tool result, even on crash or interrupt. A dangling tool call can make the API refuse the whole history.
- Separate validation errors from execution errors and return both as observations the model can recover from. Don't patch broken JSON by hand. Use schemas and grammar-constrained decoding, and leave enough output-token budget to finish a call.
- Offer code execution (CodeAct-style programmatic tool calling) for efficiency, but only inside a sandbox with resource limits and care about which libraries get installed.
- Keep secrets out of the agent's context: put real credentials behind an MCP server (or similar proxy) and give the agent a revocable, low-value key.
- Support parallel tool calls and execute independent ones concurrently. It's a big latency and cost lever.
- When a model's tool-calling looks bad, check the serving provider (quantization like FP4 vs FP8, lossy speculative decoding, missing constrained decoding, downtime) before blaming the model.
- This lecture feeds directly into Assignment 1 (build your own agent harness).

## Papers & links mentioned
- Tool-use survey by Zhiruo Wang, Daniel Fried and Graham Neubig (course reading; source for "extend vs facilitate")
- CodeAct (executable code actions for LLM agents)
- ReAct (recap)
- XGrammar (grammar-constrained decoding, from CMU's ML department)
- Berkeley Function Calling Leaderboard (v1 to v4: single-turn, multi-turn, agentic, robustness/hallucination)
- OpenRouter tool-call error-rate comparison across providers serving the same model
- Model Context Protocol (Anthropic) and the official MCP registry
- FastAPI, FastMCP, Hugging Face `apply_chat_template`, vLLM, SGLang

## Self-check questions
1. Give one example of a tool that extends an LLM and one that facilitates it, and explain the difference.
2. Why is code called a "meta-tool", and what risks does programmatic tool calling bring that JSON function calls don't?
3. How does grammar-constrained decoding guarantee valid JSON, and in what case can it still produce a malformed call?
4. What security benefit does MCP give over handing the agent a raw API token?
5. Why can a more expensive model end up cheaper per task, and what training pressure made parallel tool calling common?

## My notes
