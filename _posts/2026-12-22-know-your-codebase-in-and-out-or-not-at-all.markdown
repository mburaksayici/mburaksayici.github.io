---
layout: post
title:  "Know Your Codebase In and Out, or Not at All"
date:   2026-12-22 12:00:00 +0300
categories: blog
---

Lately I've been building three things with coding agents. **Two of them I don't understand at all, and one of them I know line by line.** Both ways work. What doesn't work, from what I see, is **the middle**.

## The two products I have no idea how I've developed

<img src="/assets/images/logo-tandem.svg" alt=".tandem logo" width="28" height="28" style="vertical-align: middle; border-radius: 6px; margin-right: 6px;"> **[.tandem](https://github.com/mburaksayici/.tandem)** is an AI agent IDE I built because I was tired of jumping between Cursor windows, Claude Code in tmux, and VS Code. It's one place for all your agents: a **canvas** to see them, a **focus mode** to work with one, plus GitHub and task tools built in.

<img src="/assets/images/logo-roomredesign.jpg" alt="Room Redesign logo" width="28" height="28" style="vertical-align: middle; border-radius: 6px; margin-right: 6px;"> **[Room Redesign](/apps/room-redesign/)** is an iOS app. You record a video of your room, it finds real products and redesigns the room around them. It has **150+ users** at the moment.

What I know about them:

- I don't know **Rust**. I don't know **TypeScript**.
- I don't own an **iPhone**. I bought a friend's iPhone with a broken screen to test on, and I had to figure out how to open the gallery on it.
- **I have not reviewed a single line of code** in either of them.

What I did bring:

- **Software engineering principles and CI/CD.** Tests, pipelines, a repo structure that tells me fast when something breaks.
- Some **taste** in product.
- Some **machine learning**. I'm an old computer vision guy.
- **Patience**, especially on iOS, because models still aren't great at it.

That was enough to build things I couldn't have imagined building a few years ago. Whether people like them is a different question, but they exist.

The point is: **I shouldn't need to know Swift to ship an iOS app.** I shouldn't need to invent the newest computer vision method either. What I need is to know what a good model looks like and where to look for one. **Pointing the agent at the right research is the valuable part, not the Swift.** My experience acts as the skill. I don't write a skills.md for it, the agent gets it from how I steer the conversation. But I have to actually have that experience.

## The two products I know line by line

At [Surgo Health](https://surgohealth.com), I build phone AI agents and an AI interviewer system. We serve **thousands of people** at the moment. There I did the system design myself, designed it carefully and tested it carefully.

It's a real production system, so there are code reviews, **much stricter than on my side projects**. And I still step in:

- Some code I read and **simply don't like**, for various reasons.
- Some code was written in the not-so-good era of AI agents, or by our own hands, and needs another pass.
- I still don't type code. I **copy the piece I don't like, reference it in my conversation, and let Claude change it**.

That's maybe **5% of the time**. But I do it because I have to, and I can only do it because **I have a mental model of the codebase**. When a new feature or a business rule comes in, **I first fit it into that mental model, and only then into the code.** I have long conversations with Claude just to confirm the feature will hold up over time, that it doesn't quietly break something three services away.

## The middle is the problem

At work I watch people join a codebase that was built with **a year of AI-driven development**. The product looks simple from outside. Inside it has tons of edge cases and business logic, written down in .md files and harnesses, but **people don't feel confident relying on them**.

- They're fine on small features. The agent handles those.
- **When their tasks get bigger, they feel unsure.** They have a hard time interpreting the CodeRabbit reviews, because the review is only useful if you know whether its comment is a real problem or noise.
- So they come to us with questions about **edge cases and business logic**.

**Rough knowledge of the code isn't enough to make those calls.** You know enough to change things, but not enough to know what you're breaking. The agent is confident, the review bot is confident, and you can't tell which one is right.

## So which one are you?

<div style="display: flex; align-items: stretch; gap: 12px; margin: 24px 0; text-align: center;">
  <div style="flex: 1; border: 1px solid #ccc; border-radius: 8px; padding: 12px;">
    <strong>Not at all</strong><br>
    <small>Software engineering principles, CI/CD, product taste. The agent owns the code, you own the direction.</small>
  </div>
  <div style="flex: 0.8; display: flex; flex-direction: column; justify-content: center; color: #999;">
    <div style="font-size: 1.6em;">&larr; &nbsp; &rarr;</div>
    <small><s>the middle</s></small>
  </div>
  <div style="flex: 1; border: 1px solid #ccc; border-radius: 8px; padding: 12px;">
    <strong>In and out</strong><br>
    <small>The whole system in your head, even if you touch the code only 5% of the time.</small>
  </div>
</div>

- **&larr; Not at all:** works when **you own the whole product yourself** and your tests catch what you can't read.
- **In and out &rarr;:** required when **you serve thousands** and other people depend on the edge cases you remember.

**Nothing in between.** If you're in the middle, pick a side. Either step back and trust your tests and pipelines, or go deep until the business logic fits in your head.
