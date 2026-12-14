---
title: "Not Every Pull Request Needs a Human to Read It"
description: "Here's a spicy take from an engineering manager: not every pull request needs a human to read it. Before you grab the pitchforks, there's a catch...and a three-strikes rule. Here's how I decide what's allowed to merge without me."
date: "2026-12-14"
tags: ["ai", "codereview", "engineeringmanagement", "productivity"]
slug: "not-every-pull-request-needs-a-human-to-read-it"
cover: "https://images.wraithcode.io/2026-12/assembly-line-with-robot-arm-1600.webp"
published: true
---

Here's a slightly spicy take from an engineering manager: not every pull request needs a human to read it.

I know. Somewhere, a senior engineer just spilled their coffee.

But let's be real for a second. AI is writing a LOT more of our code these days, and there's just too much volume for humans to review every single diff. Something has to give.

In this post, I'm going to walk through how I handle this in my own software laboratory (what I like to call my software factory because it's where I continuously experiment with new things). We'll look at what sends a change back to a human, why one signal isn't enough, and how to start if you want to try this yourself.

Let's get into it!

## There's too much code to read every diff

I don't think the final read of every diff is necessary anymore. There's just too much of it.

What we need instead are new mechanisms and process, so AI can escalate to a human where it's needed, and otherwise move forward without one.

Humans still look at the changes that actually need a human. Everything else keeps moving. Like packages on an assembly line. Humans aren't inspecting every single package...that would be impossible! No, specific packages are flagged for human inspection where needed.

## Humans make mistakes too

The first pushback I usually hear is "but AI makes mistakes!"

Yep. It sure does. AI doesn't do it perfectly...but neither do humans. Plenty of bugs make it through human code review too.

Here's how I think about it. If a bug slips through on a low-risk change, my risk calculation already told me its impact would be small. That's within my tolerance for error. And with my AI pipeline, that bug can get fixed very quickly.

## How my software factory decides

In my own setup, an AI agent checks the risk level on each PR before it merges anything.

- **Elevated or high risk?** It hands the review to a human (me) right away.
- **Low risk, and not in a sensitive area like auth or billing?** It can merge without me a good chunk of the time.

The risk level isn't the only thing the agent checks, though. It's one of several.

## What sends a change back to a human

Some of the checks are the obvious ones. Big PRs. Failing tests or CI checks. Changes to core areas of the application. Merge Lantern takes these into account (among other signals) when it calculates its risk score.

Then there are the ones that are a little less obvious:

- **Scope creep.** The change does more than it was supposed to.
- **Discrepancies.** The changes don't match the spec, the docs, or whatever the work was supposed to be based on.
- **Manual checks.** Something needs a check the agent can't run itself.
- **Too many attempts.** The agent tried to fix something and failed. If it fails a third time, it goes to a human automatically.
- **Uncertainty.** The agent isn't sure what the problem is, or isn't sure about a decision without human input.

Any one of these means a person takes a look.

## Why you need more than one signal

Someone pointed out on one of my posts that quiet breakage usually comes from small, boring diffs, not the scary ones. And they're absolutely right. The small, boring PRs are where big issues can slip in.

That's exactly why you can't lean on just one signal, like PR size, to decide what's risky. You need a lot of them, and you need to know which ones matter more than others.

## The score has to be the same every time

There's one more thing that matters a lot here...consistency.

If you're letting a risk score decide what merges, you can't get a different score every time you check the same code. That's why Merge Lantern uses deterministic checks to look for risk signals, so the same change gets the same score, every time.

## How to start

Obviously, I'd love for you to use Merge Lantern when it launches. (Shameless plug, I know.)

But if you go another route, you need a way to calculate risk that's:

- **Consistent.** Same code, same answer.
- **Accurate.** It flags the things that actually matter.
- **Measurable.** You can see what it's doing and why.
- **Adaptable.** It can change as your codebase and team change.
- **Scalable.** It keeps up as the volume grows.

Once you have that, start low. Let only the lowest-risk changes move forward without a human, and gradually raise the bar from there. You'll hit some kinks along the way. That's fine. Work them out as you go.

## Let humans do the human part

Your team's attention is limited. Spend it on the changes that actually need it, and let the rest keep moving.

Is your team letting anything merge without a human read yet? What would it take for you to try it?
