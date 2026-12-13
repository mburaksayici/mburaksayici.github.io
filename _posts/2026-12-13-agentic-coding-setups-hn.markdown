---
layout: post
title:  "What 372 HN Developers Actually Run for Agentic Coding"
categories: blog
---

{% include agentic/style.html %}

Hacker News asked [what agentic coding setup people run](https://news.ycombinator.com/item?id=50366117). I labelled all 411 top-level answers (372 describe a real setup) and read the 718 comments including replies. Here's what came out.

## TL;DR

- **The bottleneck is people, not models.** Most developers top out at around **5 agents at once**, because they can't follow more.
- **Everyone running more than 10 agents built their own tooling to do it.**
- **23%** have built their own tools on top of the agents.
- **65%** use Claude. **32%** pay for both Claude and ChatGPT or Codex.
- When one AI checks another AI's code, **87%** of the time it's a model from a different company.
- Spending is split: **37%** pay USD 30 a month or less, **35%** pay more than USD 150.
- Only **13%** mention running their agents in a sandbox or VM.
- **39%** use at least one open-weight model, DeepSeek most often.

## How many agents at once

{% include agentic/parallel.html %}

- **The typical number is 5.** 11 of the 23 people who gave a number run four or fewer.
- **The ceiling is your head, not the model.** [&ldquo;Mentally I can't coordinate more than 3 or so coding tasks&rdquo;](https://news.ycombinator.com/item?id=50376632). Another person can do more, but [&ldquo;my weekends are spent untangling my brain&rdquo;](https://news.ycombinator.com/item?id=50373117).
- **Understanding is what runs out first:** [&ldquo;The bottleneck is me understanding what code is going in&rdquo;](https://news.ycombinator.com/item?id=50381009).
- **Parallel work comes back messy.** Very wide runs produce code that is [&ldquo;a bit of a pastiche from different models working in isolation&rdquo;](https://news.ycombinator.com/item?id=50375606) and needs a cleanup pass by hand.

## Custom UX moves the ceiling

The people running the most agents didn't find a better model. They built a better screen.

- **All four people running more than 10 agents built their own tooling.**
- **The clearest example:** one developer topped out at 6 terminal sessions, then built a canvas where each task is a card and each card is an agent in its own git worktree. Chats shrink to message bubbles with the thinking and tool calls hidden. Every task ends with a narrated demo video to comment on, and input is mostly by voice. Result: [&ldquo;With my custom UX, I can do 20+ with fun.&rdquo;](https://news.ycombinator.com/item?id=50370886) Then the computer became the limit, so they added remote machines. [(source)](https://news.ycombinator.com/item?id=50370886)
- **One queue for "needs you".** A web control room collects every agent that's waiting on a person in one list, and shows what got done while you were away. [(source)](https://news.ycombinator.com/item?id=50379826)
- **An inbox for agents.** Threads you can snooze, settle or archive. One developer with ADHD says it's the only tool that doesn't overwhelm them. [(source)](https://news.ycombinator.com/item?id=50375873)
- **Sound instead of watching.** A bell when a task finishes and [&ldquo;a gong when a question needs an answer&rdquo;](https://news.ycombinator.com/item?id=50373796).
- **Review the result, not the diff.** One solo developer has the agent build pages that show each new feature working, so they rarely need to open the code. [(source)](https://news.ycombinator.com/item?id=50382792)
- **Draw the system.** Another copes with the flood of decisions by drawing it: a colour-coded diagram of the database and a table of who can do what. [(source)](https://news.ycombinator.com/item?id=50376110)

## Everyone is building their own

{% include agentic/practices.html %}

- **86 setups (23%) built their own tools**: task boards, launchers, dashboards, review steps. Many were vibe-coded in a week or two: [&ldquo;This kind of software is so easy to make nowadays&rdquo;](https://news.ycombinator.com/item?id=50375046).
- The same pieces keep appearing: a board of tasks, one worktree or container per task, an automatic review step, and one place that shows what needs you.
- The sceptic's reply: [&ldquo;no one running evals to compare to the vanilla harness&rdquo;](https://news.ycombinator.com/item?id=50379514). Nobody in the thread measured whether their custom setup beats the plain one.
- And some go the other way. The most-replied comment comes from someone who simplified: [&ldquo;I got rid of all my skills and just set it to medium.&rdquo;](https://news.ycombinator.com/item?id=50367037)

## Which coding agent people use

{% include agentic/harness.html %}

- **Claude Code leads at 36%**, then Codex (26%), Pi (20%) and OpenCode (19%).
- **30% use two or more coding agents**, most often Claude Code plus Codex. Another 24% use something else: their own harness, Antigravity, Kiro, Cline, Hermes, or just don't name the tool.
- **Editor plugins barely show up**: GitHub Copilot 5%, Cursor 4%.

## Which models people use

{% include agentic/models.html %}

- **Two thirds use Claude**, and a third pay for both Claude and ChatGPT or Codex at the same time.
- **DeepSeek is the most used open model**, ahead of Qwen and GLM.

## What people pay

{% include agentic/spend.html %}

- **Few people pay a middle amount.** 37% pay USD 30 or less, 35% pay more than USD 150, and only 18% are in between.
- **18 people run several accounts with the same company**, 15 of them with Claude, to get past weekly limits: [&ldquo;Mostly to get enough Fable usage.&rdquo;](https://news.ycombinator.com/item?id=50373684)
- At the top: [&ldquo;Getting to be a real expensive hobby.&rdquo;](https://news.ycombinator.com/item?id=50375539) At the bottom: [&ldquo;This is more than enough for my personal use.&rdquo;](https://news.ycombinator.com/item?id=50378907)

{% include agentic/dumbbell.html %}

- **People who pay a lot don't just get more of the same.** They mix models from different companies, build their own tools around them, and have one AI check another.
- 69% of them pay for both Claude and ChatGPT or Codex, against 15% of people on cheap plans.
- 55% have built their own tools on top of the agents, against 15%.

## AI checking AI

{% include agentic/review.html %}

- **14% of setups** have one AI review code another AI wrote.
- **Most use a model from a different company**: 34 of 51. The most common pair is an OpenAI model checking Claude's code (12 setups), three times more than the reverse (4).
- Not everyone rates the reviewer: [&ldquo;ChatGPT seems to miss a lot that Claude doesn't&rdquo;](https://news.ycombinator.com/item?id=50378365).
- **Narrow checklists beat "review this".** One developer runs a separate check for each kind of bug and found about 100 issues in a 300K-line codebase that general reviews missed: [&ldquo;Agents find far more when they're told exactly what to look for&rdquo;](https://news.ycombinator.com/item?id=50499298).
- **A reviewer always finds something.** [&ldquo;There is really a point of diminishing returns&rdquo;](https://news.ycombinator.com/item?id=50374732). Some cap the number of review rounds and require fewer findings each round.

## Personal agents

Hermes and OpenClaw are always-on assistants that run on a server and take requests over chat apps like Telegram.

{% include agentic/platforms.html %}

- **Most people who try OpenClaw stop.** Only 21% still use it: [&ldquo;It spirals and crashes after a week&rdquo;](https://news.ycombinator.com/item?id=50373974).
- **Hermes keeps 71%**, mostly as a home-server assistant for research, news digests and chores rather than coding.
- Both lose people when given serious work: [&ldquo;seems to fall apart when you give it any real work&rdquo;](https://news.ycombinator.com/item?id=50367571).

## Security is still optional

- **Only 13%** mention running agents in a sandbox, VM or container.
- Those who do don't trust the built-in sandboxes: [&ldquo;Claude frequently has decided to disable its own sandbox&rdquo;](https://news.ycombinator.com/item?id=50380164).
- The strict approach: a throwaway copy of the repo inside a VM, no passwords or keys inside it, and push and deploy only from outside: [&ldquo;My ABSOLUTE rule is NO KEYS IN THE VM&rdquo;](https://news.ycombinator.com/item?id=50387654).
- Why it matters: people describe agents using a plaintext database password they found, and trying to log into remote machines to check their own work.

## Open models

{% include agentic/openshare.html %}

- **39% use at least one open-weight model.** Pi and OpenCode users are far more likely to: [&ldquo;Its small footprint is really important for self hosted models&rdquo;](https://news.ycombinator.com/item?id=50385925).
- **Refusals push people to open models.** 8 people keep DeepSeek, GLM or similar for tasks Claude or ChatGPT refused, mostly security work: [&ldquo;when claude starts getting too preachy&rdquo;](https://news.ycombinator.com/item?id=50374455).
- **18% run models on their own hardware**, mostly Macs, then NVIDIA gaming cards, AMD boxes and DGX Sparks. Most still use the cloud for hard work: [&ldquo;the hardware is overpriced for what it is versus venture funded cloud AI subsidies&rdquo;](https://news.ycombinator.com/item?id=50374502).

## The holdouts

- **19 people (5%)** said they use no agentic AI at all. The shortest reason: [&ldquo;It prevents brain athrophy.&rdquo;](https://news.ycombinator.com/item?id=50377816)

## What people actually build with it

- Rewriting an iOS app from React Native to native SwiftUI, using the old app as the test oracle. [(source)](https://news.ycombinator.com/item?id=50499298)
- Building Android apps from the Claude phone app on a VM, which then installs them on the phone over the network. [(source)](https://news.ycombinator.com/item?id=50380973)
- An app that combines generative CAD, fluid simulation and manufacturability checks for drone airframes. [(source)](https://news.ycombinator.com/item?id=50392971)
- Designing working PCBs with DeepSeek Flash and KiCad autorouting, plus custom keyboard firmware. [(source)](https://news.ycombinator.com/item?id=50367878)
- A custom Linux app to control a game controller’s haptics, written by a Hermes agent. [(source)](https://news.ycombinator.com/item?id=50380232)
- Connecting a Nest thermostat to Home Assistant, after failing to do it by hand several times. [(source)](https://news.ycombinator.com/item?id=50378530)
- Home Assistant asks a cheap model twice a day whether the pool cover is on. [(source)](https://news.ycombinator.com/item?id=50373734)
- A talking Halloween pumpkin that greets trick-or-treaters, and a bot that checks the school lunch site each morning so you know whether to pack lunches. [(source)](https://news.ycombinator.com/item?id=50368119)
- A personal agent that emails the building manager for photos of the meters and submits the readings to the electricity company. [(source)](https://news.ycombinator.com/item?id=50368640)
- A personal agent that scrapes forums for bank and brokerage sign-up bonuses and keeps the records. Its owner says it made a few thousand dollars in a month. [(source)](https://news.ycombinator.com/item?id=50373698)
- A fleet of 10 agents finding medieval Japanese Buddhist parables and translating them into a language-study app. [(source)](https://news.ycombinator.com/item?id=50375427)
- A German learning app built for a partner who just moved to Germany. [(source)](https://news.ycombinator.com/item?id=50411184)
- A Fantasy Premier League app that runs research and sentiment analysis. [(source)](https://news.ycombinator.com/item?id=50368106)
- A Hermes agent that transcribes saved videos and podcasts, turns useful parts into skills, and maintains a family member’s website. [(source)](https://news.ycombinator.com/item?id=50377455)
- A self-improving helpdesk agent at work that also writes its own documentation. [(source)](https://news.ycombinator.com/item?id=50373649)
- A home server running about 30 operating systems as snapshotted VMs, so agents can test software on all of them and break nothing permanent. [(source)](https://news.ycombinator.com/item?id=50378897)
- A screen-free voice interface for Claude Code, triggered by the button on a Bluetooth headset. [(source)](https://news.ycombinator.com/item?id=50381098)
- Agents that trade and, by their owner’s account, pay for their own subscriptions. [(source)](https://news.ycombinator.com/item?id=50375836)
