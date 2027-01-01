# Lecture 19: Human-AI collaboration

- Video: https://www.youtube.com/watch?v=BpIVqnbSwuM
- Date watched: 2027-01-01

## Summary
Guest lecture by Valerie Chen (Stanford postdoc, CMU MLD PhD, joining UIUC as an assistant professor): "Rethinking Human-AI Collaboration in the Agentic Era". In the pre-agent era the human drove the workflow and called a model for one well-defined prediction; now control passes back and forth between user and agent over long multi-step runs, which creates new collaboration problems. The talk has three parts: (1) designing the right interactions, using old HCI guidelines (Horvitz 1999 mixed-initiative principles, the 2019 Microsoft human-AI guidelines) plus proactive agents; (2) learning from real user interactions to compare agent designs and train critic models; (3) measuring the long-term effects of agent use on people's understanding and skills. Most examples come from coding agents (OpenHands, JetBrains), but she argues the lessons carry over to data science, finance, education and other work.

## Key ideas
- **Running ahead wastes work.** The opening example: a data-analysis agent runs end to end on unchecked assumptions and produces a big log the user can't use. A better flow does part of the work, checks assumptions with the user, shows how the data was gathered, then continues.
- **Old HCI guidelines still apply.** A class poll on what agents most need to improve: 76% said handling uncertainty about user goals, 55% said remembering recent interactions, and others picked lowering the cost of wrong assumptions and helping refine results. All of these come from the 1999 and 2019 guidelines. What's new with agents: stating goals and constraints is harder, users want to watch progress and interrupt, and after a run they must check the work, not just accept or reject one prediction.
- **Proactive beats reactive when the timing is right.** A "theory of mind" agent sits beside the working agent. It keeps a layered memory of the user (general profile, past sessions, the last session) and rewrites vague requests (e.g. "build a website" becomes "your academic website"). A "sleep-time" step updates that memory after each conversation. Developers accepted the rewritten requests more often. It helped most when the request was incomplete but related context existed. Very vague requests were still hard.
- **Timing matters.** In a 5-day study of proactive suggestions in JetBrains Fleet, people engaged more with suggestions that came after they finished writing code than with ones during writing.
- **Judge agents by trajectories, not single replies.** RLHF-style pairwise feedback doesn't scale to agents, because comparing two trajectories means sitting through both. Explicit ratings are rare. So: pull features from the trajectory (how many messages the user sent, agent failures such as failed tests, user sentiment), train a small model to predict the user's rating, then combine labeled and unlabeled trajectories with prediction-powered inference to compare designs. On OpenHands this predicted real ratings better than an LLM judge on the whole trajectory, and cut confidence intervals by about 40%.
- **What moved satisfaction on OpenHands:** changing the model had the biggest effect (6-8% difference in user ratings). Planning strategy had a smaller but significant effect. Cutting in-context memory by about a third made no noticeable difference to users.
- **Real interaction signals train better critics.** Signals such as whether code survived review or whether the PR was merged or closed, mixed with synthetic data, gave a critic that predicted real success better, beat random choice for best-of-n on SWE-bench, and allowed early stopping. She also pointed to a Cursor blog post on improving its Composer model with RL on real user interaction traces.
- **Heavy agent use lowers understanding.** Agent users finished more tasks than chatbot-only users. But on personalized, agent-generated comprehension quizzes they scored much worse, and (after adjusting for starting code) they were worse at extending the code. More lines of code and more comments went with lower understanding. In a related paper, agents also did worse building on agent-written code than on human-written code, because of extra unneeded code such as input validation and error handling. A month-long (not yet published) study of CS students training as deployment engineers with Codex or Claude Code found everyone improved. Over the weeks they reviewed and edited agent output more, and shifted toward human-guided collaboration.

## Harness takeaway
How this applies to building agent harnesses:
- Build in checkpoints: do part of the work, surface the assumptions and how the data was gathered, and let the user correct them before continuing. Don't run to the end and dump a long log.
- Keep an explicit user model (profile, how they like to interact, past sessions), separate from raw history, and update it in a background "sleep-time" step after each session. Use it to rewrite unclear requests before the agent starts.
- Time proactive interruptions at natural breaks (e.g. after a chunk of work finishes), not in the middle of the user's work.
- Log trajectories with cheap features (user message count, tool and test failures, sentiment, PR merged or closed) so agent designs can be compared and critics trained from real use, not only from benchmarks or LLM judges.
- Default to less code and fewer comments and no speculative defensive code. Extra code hurts both human understanding and later agent runs.
- Reviewing is the bottleneck: make the harness's output easy to check (short diffs, clear statements of what was assumed).

## Papers & links mentioned
- Eric Horvitz (1999), principles of mixed-initiative user interfaces
- The 2019 Microsoft guidelines for human-AI interaction (Amershi et al.), refined with product teams across Microsoft
- A Stanford course on human-centered LMs and human-AI interaction (slide source, not named)
- Work on sleep-time compute, and a recent Anthropic blog post on agent memory (not named)
- Theory-of-mind agent with a layered user memory for rewriting requests (Chen et al.)
- Proactive coding suggestions in JetBrains Fleet, 5-day study (with JetBrains)
- Comparing agent designs on OpenHands with rating prediction and prediction-powered inference
- Critic models trained on real interaction outcomes (PR merged or closed), evaluated on SWE-bench
- Cursor blog post on real-time RL for Composer using user interaction traces
- Agent vs chatbot comprehension study (on arXiv) and a paper showing agents do worse on agent-written code
- Unpublished month-long deployment-engineer upskilling study (Codex vs Claude Code)
- SWE-chat dataset (raised in Q&A; user sample is skewed)

## Self-check questions
1. How does control pass between user and agent in the agentic era compared with the pre-agent "call a model for one prediction" workflow, and what new needs come up before, during and after a run?
2. How does the theory-of-mind agent use layered user memory and a sleep-time update to rewrite requests, and when did it help vs. fail?
3. Why is pairwise preference feedback hard for agents, and how do trajectory features plus prediction-powered inference help compare agent designs?
4. Which design changes did and didn't affect OpenHands user ratings?
5. Why do both humans and agents struggle to build on agent-written code, and what does that mean for how an agent should write code?

## My notes
