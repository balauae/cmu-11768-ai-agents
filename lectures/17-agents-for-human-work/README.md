# Lecture 17: Agents for human work

- Video: https://www.youtube.com/watch?v=rhj9AdsWDYM
- Date watched: 2026-12-30

## Summary
A guest lecture on how far AI agents really are from doing human work. Benchmark scores are climbing fast (SWE-bench Verified went from near zero to near perfect in a year or two), but those benchmarks cover only a small slice of real work, mostly software engineering, and the best agents score only about 20% on the Remote Labor Index. The lecture splits the problem into three parts: tasks (drawn from O*NET, Upwork-style freelance work, or recordings of people using computers), environments (self-hosted open-source apps, downloaded software, LLM-generated data, and file or terminal sandboxes), and evaluation (tests for checkable tasks, LLM judges with rubrics for open-ended ones). It ends with things beyond correctness, such as how people want to work with agents, efficiency, safety and privacy, which tasks workers actually want automated, and why human work and learning still matter.

## Key ideas
- **Big scores, small coverage.** Agent benchmarks focus heavily on engineering, even though most jobs, workers and money are in other kinds of work. A high score speaks for roughly 5% of human work. On the Remote Labor Index (real freelance projects), top agents succeed about 20% of the time.
- **Doing it alone is not the same as working with people.** Agent-written patches are much longer than human ones, which makes them hard to review. Rankings for working alongside people differ from rankings for working alone. Users complain that agents don't fit their workflow and don't learn from feedback.
- **Read the automation-growth chart carefully.** It counts a task as done at 50% success, while high-stakes work needs more than 90%. Using human time as a measure of difficulty is also flawed (an agent can spend minutes on a word count that a tool does in seconds).
- **Where tasks come from:** O*NET occupations (GDPval: 220 tasks across 44 jobs, written and graded by experts), Upwork freelance projects (Remote Labor Index, 200+ projects), recordings of people at their computers (screenshots, clicks and keystrokes, which scale well but raise privacy concerns), and tasks proposed by agents (cheap, but usually easy and dull).
- **Benchmark quality (construct validity).** Avoid fill-in-the-blank templates and piling many tasks onto one site. Run power analysis, because a few hundred examples may not be enough to tell two agents apart.
- **Environments:** self-hosted open-source copies of real apps (TheAgentCompany used RocketChat in place of Slack and GitLab in place of GitHub; WebArena cloned Amazon product data) or Gym-Anything, which uses coding agents to install software chosen from O*NET. Always run agents in a sandbox. Good data should be realistic, varied and hard, with distractor files or repos. Two gaps remain: open-source apps (LibreOffice versus Google Docs) and simple tables versus real financial spreadsheets.
- **Evaluation runs from checkable to open-ended.** Tests work for code and math (SWE-bench, Lean proofs). Keyword checks on slides miss what matters. The current standard is an LLM judge that gives a pass or fail on each rubric item. Rubrics can be improved over time with agent attempts or human feedback, but rubrics written by an LLM give almost everything high scores, and human rubrics are only good when the writers are skilled and motivated.
- **Fixed benchmarks saturate and leak into training data.** Benchmarks that keep adding new tasks (for example, new LeetCode problems each month) need a way to create tasks at scale and automatically, ideally still from real human activity.
- **Beyond correctness:** match how much each user wants to step in (by predicting when they will take over), cut wasted effort (huge fleets of agents repeating each other's work, hundreds of hours on a simple follow-up experiment), and avoid giving agents too many permissions (OpenClaw-style setups). Automate what workers want automated, not the parts they enjoy. The value of work is often the learning, not the finished product.

## Harness takeaway
How this applies to building agent harnesses:
- Keep outputs short and easy to review: brief diffs, summaries and evidence, since people skip reviewing long agent output.
- Make the level of human control adjustable: let people pause, take over and hand back, log when they step in, and use that to learn when to stop and ask.
- Grade open-ended work with rubric-based judges (pass or fail per item, then add up), and refine rubrics from failed runs and user edits, rather than a single 1-10 score.
- Measure cost and wasted effort, not only success. Watch for loops, duplicated work between subagents, and long runs that make no progress.
- Sandbox by default and give the fewest permissions possible. Because fixed safety benchmarks fall behind, track how agents behave in real use.
- Build evals from your own real usage (recorded tasks and user corrections), and keep adding to them so they don't saturate or leak.

## Papers & links mentioned
(Names as given in the lecture. Some are reconstructed from auto-captions, which garbled a few.)
- Anthropic internal study on how its employees use Claude
- A study of how long agents can work on their own, where task length doubles every few months (captions say "Meta")
- SWE-bench Verified, GPQA, OSWorld
- Remote Labor Index (Upwork freelance projects)
- O*NET occupation database; GDPval (220 tasks, 44 occupations, expert rubrics)
- TheAgentCompany (RocketChat, GitLab); WebArena (cloned shopping site)
- Gym-Anything (automatically built environments for economically valuable software)
- Terminal-Bench (terminal and file tasks); LibreOffice as the open-source stand-in for Google Docs
- A tool for recording people's screens and actions to collect data (captions: "Open COA")
- Construct validity in agent benchmarks; power analysis for benchmark size
- Evolving rubrics that improve with agent attempts or human feedback
- A benchmark that adds new LeetCode problems each month (to avoid leakage)
- Agent Workflow Memory (the speaker's earlier paper)
- OpenClaw (captions: "OpenCloud"), as an example of giving agents too much access; agent safety benchmarks
- Studies of which tasks workers want automated compared with what AI can do, and of which tasks people enjoy
- A 2023 paper estimating that about 80% of US workers will see some of their tasks affected by AI

## Self-check questions
1. Why can steady gains on SWE-bench-style benchmarks overstate how close agents are to doing human work? Give two separate reasons from the lecture.
2. Name two ways to create tasks (other than expert annotation) and one weakness of each.
3. What is construct validity, and what three benchmark-design problems does it point to?
4. Why do LLM-generated rubrics tend to give everything high scores, and how do evolving rubrics address this?
5. Give two dimensions besides task success that matter for agents at work, and how you would measure each in a harness.

## My notes
