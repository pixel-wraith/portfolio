---
title: "Should Your Engineering Team Have a Risk Budget?"
description: "Finance and security teams both have a way to say how much risk is too much. Most engineering teams just ship and hope. Here's what a risk budget could look like for your team, what to do when you blow past it, and why you might want a floor too."
date: "2026-12-08"
tags: ["engineeringmanagement", "leadership", "management", "productivity"]
slug: "should-your-engineering-team-have-a-risk-budget"
cover: "https://images.wraithcode.io/2026-12/risk-1600.webp"
published: true
---

Finance teams talk about risk budgets. Security teams talk about risk tolerance. Engineering teams? We mostly ship and hope.

And look, I get it...very few people get into software because they love spreadsheets about risk. But every change we ship carries some amount of it, whether we track it or not...

In this post, we're going to look at what a risk budget could look like for an engineering team. We'll cover what to do when you go over it, and why you might also want a risk floor too...not just a ceiling.

Let's dive in!

## Zero risk is impossible

First things first. A risk budget isn't about getting risk down to zero. That's impossible. If you want zero risk, don't ship anything. (Your customers will love that)

The real question is whether you're carrying more risk than you've decided to accept. And just as important...would you even know if you were?

For a lot of teams, the honest answer is no. Most risk reviews are a snapshot. They're true the week someone writes them, and stale a sprint later, because risk changes every time someone merges a PR.

## What a risk budget could look like

Like most things, there are different ways to do this. One example is a cap on how much high-risk work is in flight at once, say per week or per sprint.

The idea is that a team can see how much risk it's taking on at any given time, and set lines around it:

- **A ceiling.** The most risk the team is willing to carry at once.
- **A floor.** The least risk the team should be taking on. (More on this one in a minute.)
- **An alarm.** Something that goes off when the team crosses either line.

There are usually early signs you're getting close to the ceiling. Maybe the same few senior engineers or SMEs (Subject Matter Experts) are stuck doing all the reviews, week after week. Or a big share of your PRs are coming in with a high risk flag. That might not be a people problem. It might be a planning problem.

## How do you bring risk down when you're over the ceiling?

There's no single right answer here, but here are a few approaches I recommend teams take:

- **Split up the work.** Pull the riskiest part of a change into its own, smaller PR, where it can get a lot of attention. The less risky parts can move through more quickly. Or if they depend on the risky change, they can wait for it, but they need a lot less attention while they do.
- **Move people.** Put more of the team on the risky project(s)...just make sure you don't put "too many chefs in the kitchen".
- **Stagger the risky stuff.** If several high risk projects are being worked on at the same time, go back and adjust the plan so fewer of them go through the life cycle at once.
- **Accept it, but plan for it.** Sometimes the risk is worth it (or unavoidable). In that case, set aside people for after the risky work ships, so they're ready to handle any issues that come out of it.

## Under the floor? You might be playing it *too* safe

This is the part most people skip. A risk budget isn't only there to keep risk from getting too high. It can also tell you when it's too low.

Being overly cautious isn't free. It usually costs you speed. Team members spend more time reviewing code, the review flow gets overloaded, and everything moves slower than it needs to.

So if you're well under the floor, you can reverse the moves above. Let lower-risk work go through with a lighter touch. Run a couple of riskier projects side by side. Move things through the pipeline faster.

This can also be where the business gets a say too. A risk budget gives leadership a way to make sure teams aren't taking on too much risk...and that they aren't being too cautious either.

## Where Merge Lantern fits

Here's a question every engineering leader should be able to answer: how much risk are we carrying right now?

Most of us can't. That's the problem I'm working on with Merge Lantern.

Today, it puts a risk score on every pull request, and each team sets its own risk thresholds. Where I'm taking it next is the bigger picture. That means tracking how much risk a team is carrying at any given time, and setting ceilings and floors. Eventually, it means sounding the alarm when a team crosses one of their thresholds.

## Know where your line is

You don't need zero risk. You need to know how much you're carrying, and whether that's the amount you actually signed up for.

Does your team have a line for how much risk is too much? What about too little?
