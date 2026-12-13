---
layout: post
title:  "What 372 HN Developers Actually Run for Agentic Coding"
categories: blog
---

{% include agentic/style.html %}

Hacker News asked [what agentic coding setup people run](https://news.ycombinator.com/item?id=50366117). I labelled all 411 top-level answers (372 describe a real setup) and read the 718 comments including replies. Here's what came out.

## TL;DR

- **65%** use Claude. **32%** pay for Claude *and* OpenAI.
- **39%** run at least one open-weight or local model, DeepSeek most often.
- **23%** built their own harness or tool.
- The typical developer runs **5 agents at once**. Everyone above ten built custom tooling to do it.
- When AI reviews AI, **87%** of the time (where it's named) the reviewer is a **rival vendor**.
- **OpenClaw:** 22 people quit it, 6 still use it. **Hermes:** 30 still use it, 12 quit.
- **35%** of people who named a price pay **over USD 150 a month**.

## The stack

{% include agentic/harness.html %}

- Claude Code appears in **36%** of setups, Codex **26%**, Pi **20%**, OpenCode **19%**.
- IDE assistants barely show up: Copilot **5%**, Cursor **4%**.
- **Your harness predicts your models.** 69% of Pi users and 55% of OpenCode users also run open models, against 29% for Claude Code. On Pi: [&ldquo;Its small footprint is really important for self hosted models&rdquo;](https://news.ycombinator.com/item?id=50385925).
- The opposite trend exists too. The most-replied comment is from someone who stripped things back: [&ldquo;I got rid of all my skills and just set it to medium.&rdquo;](https://news.ycombinator.com/item?id=50367037)

## The models

{% include agentic/models.html %}

- **DeepSeek is the open-weight default**: 80 setups, ahead of Qwen (50) and GLM (44).
- **Refusals push people off US models.** 8 setups keep DeepSeek, GLM or similar specifically for tasks Claude or OpenAI refused, mostly security work: [&ldquo;when claude starts getting too preachy&rdquo;](https://news.ycombinator.com/item?id=50374455).
- **18% run models locally.** Macs are the most common rig, then NVIDIA gaming cards, AMD boxes and DGX Sparks. Most still lean on the cloud for hard work: [&ldquo;the hardware is overpriced for what it is versus venture funded cloud AI subsidies&rdquo;](https://news.ycombinator.com/item?id=50374502).
- **Privacy is a minority reason.** Only a handful of local users say they keep health, finance or confidential work off the cloud.

## The money

{% include agentic/spend.html %}

- **Spending is a barbell.** 36% stay at USD 30 or under, 35% go over USD 150, and only 18% sit in between.
- **18 setups stack accounts on one provider**, 15 of them on Claude, to get around weekly limits: [&ldquo;Mostly to get enough Fable usage.&rdquo;](https://news.ycombinator.com/item?id=50373684)
- At the top: [&ldquo;Getting to be a real expensive hobby.&rdquo;](https://news.ycombinator.com/item?id=50375539) At the bottom: [&ldquo;This is more than enough for my personal use.&rdquo;](https://news.ycombinator.com/item?id=50378907)

{% include agentic/dumbbell.html %}

- **Bigger budgets buy more vendors and more tooling, not just more tokens.** Over-USD-150 users are **4.6x** as likely to pay both Anthropic and OpenAI (69% vs 15%).
- They are **3.7x** as likely to run their own harness or an orchestration layer on top of the agents (55% vs 15%), and **2.5x** as likely to use an agent platform like Hermes or OpenClaw (37% vs 15%).
- They're also **2.6x** as likely to have one AI review another's code (23% vs 9%).

## How many agents at once

{% include agentic/parallel.html %}

- **The median is 5.** 11 of 23 people who gave a number stay at four or fewer.
- **The ceiling is your head, not the model.** [&ldquo;Mentally I can't coordinate more than 3 or so coding tasks&rdquo;](https://news.ycombinator.com/item?id=50376632). Another manages more, but [&ldquo;my weekends are spent untangling my brain&rdquo;](https://news.ycombinator.com/item?id=50373117).
- **Custom UX moves the ceiling.** One builder went from six terminals to a card-based canvas: [&ldquo;With my custom UX, I can do 20+ with fun.&rdquo;](https://news.ycombinator.com/item?id=50370886)
- **Parallel output costs you later.** Very wide runs leave code that is [&ldquo;a bit of a pastiche from different models working in isolation&rdquo;](https://news.ycombinator.com/item?id=50375606) and needs a cleanup pass.
- **Understanding becomes the bottleneck:** [&ldquo;The bottleneck is me understanding what code is going in&rdquo;](https://news.ycombinator.com/item?id=50381009).
- What people use to cope: git worktrees, terminal multiplexers (14% of setups), and alerts. One setup rings a bell on completion and [&ldquo;a gong when a question needs an answer&rdquo;](https://news.ycombinator.com/item?id=50373796).

## AI reviewing AI

{% include agentic/review.html %}

- **14% of setups** have one model check another's work.
- **Cross-vendor review dominates**: 34 of 51. The most common pair is an OpenAI model checking Claude's code (12 setups), three times the reverse (4).
- Not everyone rates the reviewer: [&ldquo;ChatGPT seems to miss a lot that Claude doesn't&rdquo;](https://news.ycombinator.com/item?id=50378365).
- **Narrow checklists beat broad review.** One developer's per-defect "microskills" found about 100 issues in a 300K-line codebase that broad reviews had missed: [&ldquo;Agents find far more when they're told exactly what to look for&rdquo;](https://news.ycombinator.com/item?id=50499298).
- **Reviews never come back clean.** [&ldquo;There is really a point of diminishing returns&rdquo;](https://news.ycombinator.com/item?id=50374732). Some cap the number of rounds and require the findings to shrink each time.

## Everyone is building their own

{% include agentic/practices.html %}

- **86 setups (23%) built their own** harness, orchestrator or dashboard, often vibe-coded in a week or two: [&ldquo;This kind of software is so easy to make nowadays&rdquo;](https://news.ycombinator.com/item?id=50375046).
- The recurring parts are a ticket board, one worktree or container per task, review stages and a single "needs you" queue.
- The sceptic's reply: [&ldquo;no one running evals to compare to the vanilla harness&rdquo;](https://news.ycombinator.com/item?id=50379514). Nobody in the thread measured whether their orchestrator beats a plain session.

## Personal agent platforms

{% include agentic/platforms.html %}

- **OpenClaw has a retention problem.** For every person still using it, nearly four have dropped it: [&ldquo;It spirals and crashes after a week&rdquo;](https://news.ycombinator.com/item?id=50373974).
- **Hermes keeps people**, mostly as a home-server assistant for research, digests and chores rather than coding.
- Both still lose people on reliability: [&ldquo;seems to fall apart when you give it any real work&rdquo;](https://news.ycombinator.com/item?id=50367571).

## Security is still optional

- **Only 13%** mention a sandbox, VM or container at all.
- Those who do don't trust the built-in sandboxes: [&ldquo;Claude frequently has decided to disable its own sandbox&rdquo;](https://news.ycombinator.com/item?id=50380164).
- The strict pattern is a throwaway clone inside a box, no credentials inside, and push and deploy from outside: [&ldquo;My ABSOLUTE rule is NO KEYS IN THE VM&rdquo;](https://news.ycombinator.com/item?id=50387654).
- Why it matters: commenters describe agents reusing a plaintext database password and trying to log into remote machines to check their own work.

## The holdouts

- **19 people (5%)** answered that they use no agentic AI at all. The shortest reason: [&ldquo;It prevents brain athrophy.&rdquo;](https://news.ycombinator.com/item?id=50377816)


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

<small>Method: I hand-labelled each top-level comment for tools, models, spend and practices, then read replies for workflow details. Percentages use the 372 comments that describe a setup. Spend uses the biggest plan or figure each person named. These are self-reports from people who chose to post, so the counts are a floor, not a survey. Quotes link to their comments. Drafted with AI assistance.</small>
