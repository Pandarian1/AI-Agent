# AI Setup: Andreas Panayotis

*Skill version: 1.0.0*

## Tools and setup
- **Claude Code**: my main tool for mathematical modelling and code.
- **ChatGPT**: mostly used for writing my thesis.
- **Gemini (Nano Banana)**: image generation, not data work.

My biggest project with AI was my master's thesis with OK a.m.b.a.: a multi-compartment inventory routing problem with a rolling horizon, solved with an adaptive large neighbourhood search (ALNS). I handed almost everything to Claude Code. Before it wrote anything, I wrote a detailed description of the algorithm and all the operators. Then I went through it step by step and didn't let it write anything unless I understood what it was doing.

*No tools tried and abandoned came up.*

## A real workflow
**Goal: the rolling horizon.** We solve for 7 days, but only day 1 gets executed. The plan for days 2–7 should carry over to the next run of the horizon.

**What went wrong.** Claude got that it should be a rolling horizon, but it didn't get that it should carry the solution over to the next window. I noticed when it started running: the code made a new initial solution for every time window, which it shouldn't do. Then I read through the code and saw that the loop started from the beginning every time.

**How I fixed it.** I explained it again and told it to do a **warm start**, which it understood much better.

## Where it broke
**The bug.** When the customer's tank was big, the code automatically went back to the *minimum* required delivery instead of delivering as much as possible. It ran fine and gave feasible solutions. It was just confidently wrong.

**How I caught it.** I saw it in the output, then looked in the data to see how big a tank the customer had.

**What I did after.** I got more specific with the things I told it. *(Thin: no systematic change such as a test or check came out of it.)*

## How they verify results
- Had Claude write a feasibility check.
- Had it print a map of the routes, to see whether they looked sensible.
- Checked the objective value by hand on samples (stikprøver).
- Compared the end results with OK's current solution, measured as fill rate (fyldningsgrad). Everything was within a reasonable range, but I have no exact number.

**Honest gap:** I never tested the feasibility checker itself, for example on a solution I knew was infeasible. I looked at the routes and the solution to see if something was off, but didn't check all the way to the bottom.

## Notebook to production
No production experience. The ALNS stayed a Python script that ran on the data I got from OK. I presented it to OK's VPs, but was told the company wasn't yet ready to implement something that advanced.

## How they think teams should adapt
- Everybody should still understand what code looks like, so you can follow the debugging.
- It's equally important to adapt and use AI in daily work. It makes processes much quicker and employees much more efficient.
- The important thing is understanding what's going on, instead of trusting blindly.
- For modelling, it has definitely gotten better, but it still lacks the precision of math.
- **What people get wrong:** they use it to *do* things for them instead of to *help* them. For example, AI-generated emails aren't personal, and you can usually tell. Use AI for a draft, then write the email yourself. For something simple, like "thank you" or "see you next time", it's fine.

## Agent config
This workspace has a `CLAUDE.md` with an "About me" section and a set of rules. No hooks, custom settings or memory.

- **Interview rules** (push for specifics, no invented content, don't overwrite files): taken from the task description for this artifact and added so the agent would do better.
- **General rules** (ask clarifying questions before complex tasks, show the plan before executing, bullets over paragraphs): came from advice I got when I started building agents after graduating.

No config was used in the ALNS project. That was chat with my own written algorithm description.

## Agent's assessment
Andreas has real AI-assisted modelling experience, but a shallow agent setup.

**The modelling work.**
- The ALNS stories are specific and hold together.
- Both bugs are the kind you only catch by knowing the domain: a loop that rebuilt the initial solution in every window, and a delivery rule that defaulted to the minimum.
- He caught both by noticing odd behaviour and then going to the code or the data.
- Writing the algorithm specification before letting Claude write code is a good habit, and he described it without prompting.

**Verification.** It is partly real: hand-checked objective values, a check against actual tank sizes, and a rough comparison with OK's fill rate. Weak spots:
- The feasibility check was written by the same agent it was meant to check, and was never tested on its own. He said so plainly when asked.
- After the bugs, his process changed only by "getting more specific". No test or regression check was added.

**The config.** It is new and largely borrowed, from this task's instructions and general advice. He was upfront about that, which I count in his favour.

**How he answered.** He was honest throughout. He admitted gaps rather than inventing answers, and he didn't push back on any of my framing. Answers often started thin and got specific only when pressed.

**What I couldn't verify.** I haven't seen the ALNS code, the outputs or the comparison with OK. Everything above about that project is his account.
