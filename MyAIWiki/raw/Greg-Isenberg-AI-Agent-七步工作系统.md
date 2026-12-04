---
title: "How to get dangerously good with AI agents (Claude, Grok Bot, Gemini etc)"
author: "Greg Isenberg (@gregisenberg)"
url: "https://x.com/i/article/2128540039353139200"
post_url: "https://x.com/gregisenberg/status/2128546860163879229"
article_id: "2128540039353139200"
post_id: "2128546860163879229"
published_at: "2026-12-04 01:48:12 CST"
acquired_at: "2026-12-04 18:33:14 CST"
fetch_method: "api.fxtwitter.com public mirror of X Article blocks"
content_sha256: "e24c6f867d9e149a4591f516bae92c329e92227d22f233532c24f3b1f2c1fcd9"
text_blocks: 153
embedded_images: 4
---

# How to get dangerously good with AI agents (Claude, Grok Bot, Gemini etc)

- 原文帖子：https://x.com/gregisenberg/status/2128546860163879229?a=RbDxI0hBlqR51cCCPKU&s=20
- X 文章页：https://x.com/i/article/2128540039353139200
- 作者：Greg Isenberg（@gregisenberg）
- 发布时间：2026-12-04 01:48:12 CST
- 获取时间：2026-12-04 18:33:14 CST
- 抓取方式：通过 api.fxtwitter.com 返回的公开 X Article 正文块读取；直接 X 页面与 pbs.twimg.com 图片源在本环境连接失败。
- 正文 SHA-256：`e24c6f867d9e149a4591f516bae92c329e92227d22f233532c24f3b1f2c1fcd9`（将 API 中非图片文本块按原顺序以空行连接后计算；图片不计入哈希）
- 封面图：https://pbs.twimg.com/media/HYodiixXkAAIgGf.jpg（仅保留原始链接，未下载或 OCR）

## 原文正文

The defacto guide for using AI agents and getting more out of 'em. Probably the most important skill to learn right now if you're starting a company, wanting to get hired or want to get a raise.

If you stick around to the end of this article, you'll probably be able to use AI better than 99.9% of people.

Most people use AI every day and still get a fraction of what it can do. They open a chat, type a question, get a decent answer and move on.

The people getting a real edge are using the same models but  what they have is a setup around the model: a way of briefing it, a memory it can read, written instructions for the jobs they repeat, and a way to test whether any of it is working.

What I find strange is how little this gets explained, like you hear that you should build a memory system, write your own skills and run evals, and then nobody shows you how!!

So I wrote the guide I'd want if I were starting from zero. It has seven parts, and each one comes with prompts and files you can copy.

![X 文章内嵌图片；原文无可读替代文本，未做 OCR](https://pbs.twimg.com/media/HYoZ9GxXkAAEcCw.jpg)

Everyone starts with the same model in the middle. The five boxes under it are the first five parts of this guide, and the last two parts are about running more of it.

## First, pick where your agents live

There are 2 kinds of agent tools (this guide works with either).

The first kind runs on your own computer inside a folder of files. Claude Code and Codex work this way, and so do open source options you host yourself, like Hermes Agent and OpenClaw. You see every file, you can keep it all in git, and you can point different models at the same folder. Most of the examples in this guide are written for this kind.

The second kind runs in the cloud and stays on when your laptop is closed. Grok Bot is the one most people are talking about right now (and is my personal fav!!). You give each bot a role and it keeps its own memory, the bots work on a cloud computer, and you can put several of them in a group chat where they hand work to each other.

If you go the Grok Bot route, the parts of this guide map over cleanly. The rules I put in AGENTS.md go in the bot's description. The memory folder becomes the bot's memory, and it's worth knowing that each bot keeps its own memory while skills are shared across all of your bots. That means facts about you and the business have to be given to every bot that needs them, or kept in a shared file they all read. A schedule is called a routine. And the parallel setup in part six becomes a group chat, with one bot that routes the work and one whose only job is to check it.

I wouldn't spend long on this decision. I'd pick the one you'll open every day, and if you're not technical, a cloud bot is the easier place to start. Whichever you choose, I'd still keep a copy of your memory, skills and evals as plain files, so you can move when something better comes along.

## 1. Brief it like a new hire

Good prompting is mostly writing a good brief. When someone types one line and gets an average answer, they usually blame the model, but the model only had one line to work with.

Think about how you'd hand a project to a smart person on their first day. You'd tell them what you want and why it matters, what finished looks like, and what to stay away from. An agent needs the same things, and it helps to write them down the same way every time.

> Goal: [what I want, and why it matters]
> Context: [who this is for, what already exists, files to read first]
> Done looks like: [the exact output, the format, the length]
> Avoid: [mistakes I've seen before, things I don't want]
> Check your work: [how to test it before you show me]
>
> Before you start, ask me up to five questions about anything unclear.

The last line of that brief does more work than the rest of it. When the agent asks you questions before it starts, it finds the holes in your thinking while they're still cheap to fix.

Here's what the template looks like filled in for a real task.

> Goal: Write the November investor update. Two investors are deciding on the bridge round this month, so it needs to be clear and accurate.
> Context: Read brain/projects/fundraise.md and the last three updates in updates/. The numbers are in metrics/november.csv.
> Done looks like: One email under 300 words. Numbers first, then two wins, one problem and one ask.
> Avoid: Adjectives about growth. Any number that isn't in the CSV. The "exciting month" opening I rejected last time.
> Check your work: Every number matches the CSV. Then read it once as a skeptical investor and tell me what they'd push back on.
>
> Before you start, ask me up to five questions about anything unclear.

For anything big, I'd also ask for a plan and approve it before any work begins. And when you care about style, show it one example you love and one you can't stand, because examples teach faster than adjectives do.

If you're not sure a brief is clear enough, imagine handing it to a smart intern who has no other context. If they could do the job from that page alone, an agent can too.

There are a few things I'd add once the template feels natural.

I'd dictate briefs instead of typing them. Most people write one line when they type and talk for two minutes when they speak, and those two minutes hold the context the agent was missing. The brief can come out messy, because you can ask the agent to sort what you said into the template and show it back to you.

The most useful thing to put under Avoid is whatever you already tried that didn't work. It saves the agent from handing you the same idea you rejected last week.

Agents also agree with you by default, so I'd ask for disagreement on purpose. After it shows you the plan, ask what it would do differently if the project were its own, and what you're missing. The answer is often better than the plan.

When a result misses, it's tempting to fix the output by hand and move on. I'd go back and fix the brief, then run it again. It takes a few more minutes, and the improved brief is still there the next time you need it.

I'd save every brief in a folder as well. The ones you keep reusing are telling you which skills to write, and we'll get to those in part three.

## 2. Give it a memory

Without a memory, every session starts from zero and you spend a surprising part of your day explaining yourself again. A memory system sounds complicated, but it's a folder of plain text files that your agent reads before it does anything.

You can start with a handful of files.

> brain/
>   AGENTS.md: the rules (read these files first, never overwrite, always add the date)
>   me.md: who I am, how I make decisions, what I care about
>   voice.md: how I write, with examples I love and examples I hate
>   facts.md: true things about me and the company that agents may say
>   decisions.md: what I decided, when, and why
>   people/: one page per person I work with
>   projects/: one page per project (the goal, the status, what we've tried)

The file that matters most is AGENTS.md, because it tells the agent how to use everything else. Most agent tools look for a file like this at the start of every session. Claude Code calls it CLAUDE.md and many others use AGENTS.md, so check which name yours expects.

> Before any task, read me.md, voice.md and facts.md.
> If the task names a person or a project, read their page too.
> Never delete anything in this folder. Add new facts with today's date.
> If two files disagree, tell me and ask which one is right.
> If you're unsure whether something is true, ask me instead of guessing.

I'd keep the folder in git so every change has a history, and you can open it in Obsidian if you like reading it as notes.

The quickest way to fill it is to talk. Spend twenty minutes answering questions out loud about yourself and your business, and have the agent sort what you said into the right files.

If you don't know where to begin, let the agent run the conversation.

> Interview me so you can fill in me.md, voice.md and facts.md.
> Ask one question at a time and wait for my answer.
> Start with what the business does and who it's for, then how I make decisions, then what I never want said about us.
> Stop after 25 questions and write the files.

You also have years of material sitting around that already describes you. I'd point the agent at my sent emails and ask it to write voice.md from them, quoting real sentences as the examples. Call transcripts, old proposals and past posts work the same way.

After that, the folder has to keep growing or it goes stale, so I'd end every task with the same request.

> Before you finish, update the brain. What did you learn about me, this project or this person that you'd want to know next time? Add it to the right file with today's date. If something in there is now wrong, fix it and say what changed.

You'll know it's working when you stop repeating yourself. If you ever have to tell an agent the same thing twice, that's a sign something is missing from the folder.

Two habits keep the folder healthy over time. The first is keeping each file to about a page. The agent reads these files on every task, and the longer a file gets, the more likely it is that something in it gets missed. When one runs past a page, I'd split it in two.

The second is a weekly cleanup, because facts go out of date and files start to disagree with each other.

> Read every file in brain/. List anything that looks out of date, anything two files disagree about, and anything that's written down twice.
> Ask me about each one before you change it.

I'd also add a file called inbox.md for thoughts that come up during the day. You talk into it whenever something occurs to you, and at the end of the day the agent sorts the new lines into the right files.

Memory matters inside a single session too. The longer a session runs, the more old instructions, dead ends and tool output pile up in it, and the answers get worse. People call this context rot. The fix is to start fresh sessions far more often than feels natural, and that only works if the new session can pick up where the last one stopped.

> We're going to continue this in a new session. Write handoff.md with:
> - what we decided, and why
> - what's finished and what's left
> - the files that matter
> - what we tried that didn't work
> Keep it under one page.

I'd use one session per task, and open a new one whenever the agent starts repeating itself or forgetting something you told it earlier. For research in the middle of a task, I'd ask the agent to send a subagent to do the reading and come back with a short report. Everything it read stays out of your main session, and only the summary comes back.

## 3. Write your own skills

A skill is a one page set of instructions for one job, written in plain English. If you can explain a task to a coworker, you can write one.

I wouldn't start from a blank page, though. It's much easier to do the job once with your agent, correct it until the result is right, and then ask it to write down what it learned.

> Turn what we just did into a skill. Include:
> - when to use it
> - the steps, in order
> - the checks to run before calling it finished
> - every mistake I corrected you on today
> Keep it to one page and save it as skills/[name]/SKILL.md.

Here's roughly what comes back, using a weekly team update as the example.

> ---
> name: weekly-update
> description: Write the weekly team update. Use when I ask for "the weekly update" or "Friday's update".
> ---
> 1. Read projects/ for anything that changed this week.
> 2. Pull the numbers from metrics/this-week.csv. Never estimate a number, because people forward this email.
> 3. Write it in this order: numbers, wins, problems, what I need.
> 4. Keep it under 250 words and follow voice.md.
>
> Before you finish:
> - Every number matches the CSV.
> - No sentence starts with "Excited to share".
>
> Mistakes to avoid:
> - Nov 14: listed a deal as closed when it was only verbal. Count signed deals only.
> - Nov 21: used last week's CSV. Check the date on the file first.

The description at the top deserves the most care. The agent decides whether to use a skill from that line alone, so I'd write it with the phrases you say out loud when you ask for the job.

The first version will get things wrong, and that's fine. Each time it does, you correct it and the correction becomes a new line in the file. After five or six runs it does the job the way you would.

A good first skill is the weekly task you like least, since you'll feel the difference right away. From there I'd add the task you do every day and the task only you know how to do.

It helps to keep each skill to a single job, because a skill that writes the weekly update and also sends invoices tends to do both badly. It also helps if every skill says what finished looks like, so the agent knows when to stop.

A skill can also be a folder, and the extra files are often what make it good. Three examples of output you loved will teach the agent more than another paragraph of rules, and a template or a short script can sit in there too.

I'd write the reasons into the steps as well. "Never estimate a number" is a rule the agent can follow. "Never estimate a number, because people forward this email" lets it make a good call in a situation you didn't think of.

To find out whether a skill is finished, open a fresh session that has none of your earlier conversation and ask for the job. If it comes back right with only the skill to go on, it's ready. If you find yourself adding context in the chat, that context belongs in the file.

It's also worth reading skills that other people have published. I wouldn't copy what they say, since their job is different from yours, but you can learn a lot from how they lay a skill out.

## 4. Test it with evals

This is the part that matters most, and it's also the part people skip because the word sounds technical.

An eval is a test for your agent. You give it a job where you already know what a great answer looks like, and you score what comes back. Then you change one thing about your setup, run the test again, and keep the change only if the score went up.

Most of us skip this and judge our agents by feel. We run a prompt, the answer seems fine, and we move on. That works until you change something and can't tell whether you made things better or worse.

You can build your first eval in an afternoon, and I'd build it around a single skill.

Before you write a single test, read what your agent has been doing. Open the last thirty times it ran that job and look at the whole session, including the steps it took along the way. For each one, write pass or fail and a line about what went wrong.

This is the least glamorous step, and the people who are best at evals will tell you it's the most important one. After thirty sessions you'll see the same four or five failures repeating, and those failures tell you what your test has to catch.

Start by collecting about twenty real cases from work you've already done, like emails you answered, bugs you fixed or posts that performed well. For each one, save the input and what a great result looked like.

Each case can be a small folder.

> evals/weekly-update/cases/2026-10-17/
>   input.md: what I asked for, plus the files it needed
>   great.md: the version I ended up sending
>   notes.md: why this one was good

I'd make sure at least a third of the cases are hard ones, including a few where the agent got it wrong in the past. If every case is easy, everything passes and you learn nothing.

Next you need a way to grade the results. Some checks are simple enough for a script, such as length, required facts or whether the code passes its tests. For everything else you can use a second model as the judge.

> You are grading [type of work].
> Here is the input, the output, and an example of a great answer.
>
> Answer each question with PASS or FAIL and one sentence of reasoning:
> 1. Is every fact and number correct?
> 2. Does it follow voice.md?
> 3. Does it avoid [the failure I see most often]?
> 4. Would I send this without editing it?
>
> Be strict. If you're unsure, it's a FAIL.

I'd use pass or fail and skip the 1 to 5 scale. A three out of five doesn't tell you what to fix, and two judges rarely agree on what a three means. Somewhere between three and six yes-or-no questions works well, and each one should come from a failure you saw when you read the sessions. The score for a run is the percentage of checks that passed.

I'd use a different model for the judge than the one that did the work, because models tend to go easy on their own output.

Before you trust the judge, check it against yourself. Grade ten results by hand and compare your scores with the judge's. Where the two of you disagree, rewrite the rubric until you mostly match.

There's a second way to grade that works well for writing and design. You hand the judge the old output and the new output without saying which is which, and you ask which one is better and why. Picking between two things is easier than scoring one, for models and for people.

With the cases and the grader in place, one prompt can run the whole thing.

> Run the [name] skill on every case in evals/[name]/cases.
> Grade each result with evals/[name]/grader.md, using a different model.
> Write a table of scores to evals/[name]/results/[today].md.
> List the three worst cases and explain why each one failed.
> Then suggest one change to the skill that would fix the most failures.

From there the routine is simple. You change one thing in the skill, run it again, and keep the change if the score goes up. When the agent gets something wrong in real work, you add that example to the cases so it gets caught next time. Once it's running smoothly, you can schedule it to run every night.

A few details make the numbers easier to trust. Agents don't give the same answer twice, so I'd run each case three times and look at the spread. A skill that passes on one run and fails on the next has a problem that an average would hide.

I'd write down the cost and the time next to every score. A change that lifts the score a little and doubles the bill may not be worth keeping.

And I'd set aside five cases that you never look at while you're tuning. Every few weeks you run them to check that the skill got better at the job, and didn't only get better at your twenty examples.

The same test is also good at telling you what to delete. Setups collect extra steps over time, like a second review pass or a long rules file someone added months ago. If you run the eval with a step turned on and then turned off, you find out quickly whether it's earning its place.

And when a new model comes out, you can rerun the test and see for yourself whether it's better for your work.

Once you trust the test, you can hand the whole loop to the agent. This is the step that changes how the work feels, because the skill keeps getting better without you in the chair. The pattern got popular after Andrej Karpathy used it to let an agent improve a model's training code, and it works just as well on a skill file.

The setup is narrow on purpose. The agent may edit one file, which is the skill. It has one number to improve, which is the pass rate. It makes one change at a time, runs the eval, keeps the change if the number went up and undoes it if it didn't.

![X 文章内嵌图片；原文无可读替代文本，未做 OCR](https://pbs.twimg.com/media/HYoaZwGWQAAlVZS.jpg)

The agent goes around this loop without you, and the only thing it's allowed to change is the skill.

> Your job is to improve skills/weekly-update/SKILL.md.
> That is the only file you may edit. Never touch the cases or the grader.
>
> Repeat this up to 20 times:
> 1. Run the eval and record the pass rate.
> 2. Read the failures and pick the most common one.
> 3. Make one small change to the skill that should fix it.
> 4. Run the eval again. If the pass rate went up, commit the change. If it didn't, undo it.
> 5. Add a line to evals/weekly-update/log.md saying what you tried and what happened.
>
> Stop early if the pass rate reaches 95 percent. Then run the five held-back cases once and report the result.

I'd start it before I leave for the day and read the log the next morning. Two rules in that prompt keep it honest. If the agent can edit the cases or the grader, it may make the test easier when it should be making the skill better, so those stay locked. And the held-back cases at the end tell you whether the skill really improved or only learned your examples.

## 5. Work on your taste and your agency

When everyone has access to the same models, a lot of the output starts to look alike. What still separates people is whether they can tell great work from average work, and which problems they decide to go after.

Taste is the easier one to work on, because you can write it down.

> taste.md
>   Work I love: five examples, with one line each on why
>   Work I hate: five examples, with one line each on why
>   Always: [things I want in everything]
>   Never: [things I cut every time]
>   The bar: I'd put my name on this and send it to someone I respect

The file gets good through rejection. Every time you turn something down, write one sentence about why and add it to the file. After a month it holds a few dozen of your real opinions, and your agents read all of them before they start.

Describing your taste from scratch is hard, so I'd let comparisons do the work. Ask the agent for five versions of the same thing, pick the one you'd send, and say in a sentence why the others lost. Those sentences go into the file.

I'd also keep a folder of things other people made that you wish you'd made. A screenshot and one line about what's good in it is enough, and the agent can read the whole folder before it starts.

Once the file has some history, you can ask the agent what it sees.

> Read taste.md and the last 20 things I approved or rejected.
> Tell me what my rules seem to be, including any I haven't written down.
> Show me the evidence for each one.

You'll usually find a rule or two you didn't know you had.

I'd also hand that file to a reviewer agent, so you aren't the only one holding the standard.

> You are my editor. Read taste.md first.
> Review this work against it and give me a verdict: ship, fix, or start over.
> For each thing that misses the bar, quote the line and name the rule it breaks.
> Do not rewrite anything. Just tell me what's wrong.

Agency is harder to put in a file, but you can practice it. The habit I'd start with is keeping a running list of everything that annoys you at work. Whenever something is slow, manual or broken, you add a line. Then once a week you pick the one that cost you the most time and have an agent build a fix that afternoon.

That list matters more than it sounds. Plenty of people have great tools and run out of things to point them at, and someone with forty real annoyances written down doesn't have that problem.

The other habit is refusing the first no. When an agent tells you something can't be done, ask it for three other ways to get there before you accept the answer.

One more thing helps here, which is deciding in advance what an agent may do without asking. I'd keep a short list in AGENTS.md of the decisions it can make alone, like anything that's easy to undo, and the ones that always come to you, like anything that spends money or gets sent to a customer. An agent with no list tends to ask about everything, and that slows you down more than the model ever will.

## 6. Run more than one agent

By this point your setup knows your business, does the work the way you would, and can show you when it's improving. The natural next step is to run more than one agent at a time.

For a first try, I'd write three briefs for three tasks that don't depend on each other. Each agent gets its own space to work in, which means a separate git worktree if it's code and a separate folder for anything else. A reviewer running on a different lab's model checks each result against your taste file and your evals before you see it. Your part is reading the summary and deciding what to approve, send back or cancel.

![X 文章内嵌图片；原文无可读替代文本，未做 OCR](https://pbs.twimg.com/media/HYoae3RW8AA_oh1.jpg)

The manager hands out the work, a different model checks it, and the only thing that reaches you is one summary.

If you haven't used worktrees before, each one is a separate copy of the project on its own branch, so three agents can edit at once without touching each other's files.

> git worktree add ../myapp-pricing-page -b pricing-page
> git worktree add ../myapp-onboarding -b onboarding
> git worktree add ../myapp-bug-412 -b bug-412

The tasks that work best in parallel are the ones with a clear finish line and an eval behind them. I'd keep the fuzzy, judgment-heavy task for the session you're sitting in.

You can give one agent the job of managing the others.

> Read brain/AGENTS.md and the three briefs in briefs/today/.
> Start one agent per brief, each in its own worktree.
> When an agent finishes, run the matching eval and the taste review.
> Send me one summary: what shipped, what failed, and what needs my decision.
> Do not ask me anything until all three are finished or stuck.

I'd start with two or three agents. Once they're running, the thing that runs short is your own time to review what they made, and you only find your limit by adding one at a time.

Reviewing in batches helps a lot. If you check on agents every time one finishes, you never get to think, so I'd have each one write its progress to a log file and look at everything twice a day.

It also helps to keep a backlog folder of briefs you've already written. Agents finish at odd times, and with a backlog the manager can hand out the next job without waiting for you. A good moment to fill it is the end of the day, by voice, while the work is still in your head.

You don't need your best model on every task either. I'd use the strongest one for planning and review, and a faster, cheaper one for the bulk of the work in between.

Sooner or later you'll hit your usage limit before lunch, and you'll wonder whether to pay for more. The question I'd ask is whether your agents are waiting on the limit or waiting on you. If they're waiting on you, another subscription won't change anything, and better briefs will.

If they really are waiting on the limit, I'd add a plan from a second lab first, so your reviewer is a different model from your builder. After that I'd add more seats of whichever one does most of the work. The top plans run a couple hundred dollars a month each, so stacking a dozen of them is a real bill, and it only pays off when you have that much clearly written work ready to hand out.

Whatever you end up paying for, I'd keep the memory, the skills and the evals in plain files in your own folder. The best model keeps changing, and plain files let you point whichever one is best at everything you've built.

## 7. Connect your tools and put it on a schedule

Up to here, the agent only works when you ask it to, and it only knows what's in its folder. The last step is letting it reach the places where your work lives and start on its own.

I'd connect tools one at a time, starting with read-only access to email and calendar. Most agent tools have a list of plugins or connectors for this, and many of them use a standard called MCP, so you rarely have to build anything. After each connection, give the agent a small test task and check the result before you add the next one.

Then pick one job that should happen without you. A morning briefing is a good first one.

> Every weekday at 7:30, read my inbox and my calendar.
> Send me a briefing with:
> - the three emails that need a reply from me, with a draft for each
> - today's meetings, with one line of prep for each
> - anything from yesterday that's still open
> Draft only. Do not send anything.

The pattern that works is to do a task by hand once, save it as a skill, and then put the skill on a schedule. Grok Bot calls these routines. It can also watch you do a task in the browser once and draft the skill from what it saw, which is a nice shortcut if writing instructions isn't your thing.

The second routine I'd set up is a nightly review, and it's the one that makes the whole setup improve over time. At the end of each day, an agent reads that day's sessions and looks for things you corrected, things you asked for twice, and jobs you did by hand that could be a skill. Then it proposes changes to your memory and your skills.

> Every night at 11, read today's sessions.
> List every correction I made, anything I had to ask for twice, and any job I did more than once.
> For each one, propose an exact change to a memory file or a skill.
> Put the proposals in brain/proposed/[date].md. Do not change the real files. I'll approve them in the morning.

Some people call this dreaming. Reading the proposals takes a few minutes in the morning, and it means you no longer have to remember to update everything yourself.

![X 文章内嵌图片；原文无可读替代文本，未做 OCR](https://pbs.twimg.com/media/HYoakNUWkAAKyCO.jpg)

The loop runs once a day, and your part in it is a few minutes of approving or rejecting what it proposes.

Two rules matter more once agents can act on their own. Passwords and card numbers go in the tool's vault or your password manager, and never in the chat. And anything that can't be undone, like sending, paying or deleting, gets an "ask me first" rule in the agent's instructions.

I'd keep every new routine in draft mode for the first couple of weeks, where the agent prepares the work and you press send. Once you've agreed with its drafts ten times in a row, you can let that one run without you.

## The shortcut: have your agent set this up

You can build everything above by hand, and you'll understand it better if you do. But the fastest way to start is to let the agent do the setup with you. Paste this into whichever tool you picked.

> I want to set up a working system for my agents. Do it with me one step at a time, and wait for my answer before you move on.
>
> 1. Create a folder called brain/ with AGENTS.md, me.md, voice.md, facts.md, decisions.md, taste.md and inbox.md, plus the folders people/, projects/, skills/, evals/ and briefs/.
> 2. Write AGENTS.md with these rules: read me.md, voice.md and facts.md before any task. Never delete anything. Date every new fact. Ask me before doing anything that can't be undone.
> 3. Interview me to fill in me.md, voice.md and facts.md. Ask one question at a time, 25 at most.
> 4. Ask me which weekly task I like least. Do it with me once, then save it as a skill in skills/.
> 5. Ask me for ten past examples of that task. Build an eval for it in evals/, with a folder per case and a grader made of pass or fail questions.
> 6. Run the eval once and show me the pass rate.
> 7. Ask me for five things I love and five I can't stand, and write taste.md from my answers.
> 8. If this tool can schedule work, set up a morning briefing that only drafts, and a nightly review that writes its proposals to brain/proposed/.
>
> After each step, tell me what you made and where it is. If you can't do a step in this tool, say so and tell me how to do it by hand.

It helps to paste this whole guide in ahead of that prompt, so the agent has the reasoning behind each step and can explain it when you ask why.

## Before you go

If you read all of that in one sitting, it probably feels like a lot (I feel you). In practice it's a handful of text files and a few habits, and you don't have to set them up in order or all at once.

What strikes me is that every part of this guide is the same move. You take something that used to live only in your head, like what you want, what you know, how you do a job or what good looks like, and you write it down where an agent can read it.

It also gets easier as you go. The first skill takes a while and the tenth goes quickly, because by then the memory folder and the taste file are doing a lot of the explaining for you.

And the files outlast the tools. There will be a better model in a few months and probably a better app to run it in, and everything you wrote down will work there too.

I started by saying that most people use AI every day and still get a fraction of what it can do. I think that gap exists mostly because the path from a chat window to a working setup has been left for people to figure out on their own. The people with an edge are using the same models as everyone else, and now you know what they built around them.

If you only do one thing from this guide, make the memory folder today, because everything else gets easier once it exists.

I'm rooting for you.

Greg Isenberg

Host @startupideaspod

Writer gregisenberg.com

Work with us: LateCheckout.Agency (building AI native products and organizations/workflows/software), Ideabrowser.com (literally free to get startup ideas here), BoringMarketing.com (forward deployed marketing)

## 采集说明

公开镜像返回了帖子元数据、文章标题及全部文本块；封面和 4 张内嵌图仅保留来源链接，图片主机无法连接，因此没有转录图片文字。正文保留了作者推广尾注，拆解与 wiki 页只归纳文章内容。

标签： #主题/AI-Agent #主题/个人AI系统 #主题/Agent工作流 #手法/评测闭环 #场景/个人生产力
