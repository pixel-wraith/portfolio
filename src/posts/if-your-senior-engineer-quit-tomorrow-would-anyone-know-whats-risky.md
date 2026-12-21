---
title: "If Your Senior Engineer Quit Tomorrow, Would Anyone Know What's Risky?"
description: "Ask most teams how they know what's risky in their codebase, and you'll hear the same answer: \"the senior people just know.\" Which works great...right up until one of them doesn't show up on Monday. Here's how to get that knowledge out of their heads before you need it."
date: "2026-12-21"
tags: ["engineeringmanagement", "leadership", "management", "softwareengineering"]
slug: "if-your-senior-engineer-quit-tomorrow-would-anyone-know-whats-risky"
cover: "https://images.wraithcode.io/2026-12/leaving-the-job-1600.webp"
published: true
---

Ask a team how they keep track of what's risky in their codebase, and a really common answer is "the senior people just know."

And they probably do. That's the risk.

Because what happens when they're on vacation? Or out sick? Or they take a job somewhere else? (It happens more than we'd like) All that knowledge about what's fragile and what breaks when you touch it goes right out the door with them.

In this post, we're going to look at how to take what's in those senior heads and turn it into something the whole team can actually use.

## Why "the seniors just know" is a problem

A senior engineer's real footprint is the mental model in their head. They know that changing one area quietly ripples into two others. They know where the shortcuts are buried.

That's incredibly useful...as long as they're around. But it also makes them a single point of failure. And when they leave, the team keeps shipping code like nothing happened, right up until something breaks in a place nobody knew was fragile.

## Start with your bug history

Every team does this a little differently, depending on their process and how they document things. But a really good place to start is your history of bugs.

Pull the last N days (or weeks, or months) of bugs and look for patterns. Where do they keep showing up? A few things to look at:

- **Areas of the app** - Some parts of the codebase just break more than others.
- **Kinds of functionality** - Maybe it's anything involving dates, or payments, or permissions.
- **Who (or what) built it** - Specific developers, or specific AI agents and workflows, whose changes keep landing in the same kinds of problems.
- **How it was built** - Written by a person, by an AI agent, or a mix of both. Some kinds of work might go great with an agent, and others might keep coming back as bugs.
- **Who wrote the requirements** - Specific product folks whose specs keep leading to rework.
- **How much time it got** - Features that were rushed the first time around.

You have to go looking for these, because they rarely connect themselves. The corner that got cut and the bug it caused can land weeks or even months apart, and from the inside they look like two totally unrelated things.

One important note on who (or what) wrote the code. These days, the change behind a bug is just as likely to have come from an AI agent as from a person...if not more so. Either way, treat a pattern the same way you'd treat any other metric...as a reason to look closer, not a verdict.

By the time a bug reaches production, it's been planned, written, reviewed, tested, and approved. So the more useful question is which of those steps should have caught it.

- **If it points at a developer**, maybe they've been handed all the hard stuff. Maybe they need some coaching. Maybe the specs they've been getting are incomplete.
- **If it points at an AI agent**, maybe it's been getting incomplete specs or not enough context. Or maybe it's been moving forward on changes that should have gone to a human first.

Figure out why before you decide anything.

## Put it somewhere everyone can see

Where this lives will depend on your team's process and tools. But the more centralized, the better. A risk map that's spread across five different tools isn't much better than one that lives in someone's head.

From there, add some automation. Something that flags risk when it comes up, and something that keeps the information up to date. AI and a few scripts can do a lot of the heavy lifting here.

But there's one piece that stays a human job...deciding what "risky" actually means for your team. If you don't set a clear definition, no amount of automation is going to save you.

## Use it as much as you can

Who uses this will vary from team to team, but my take is simple...use it as much as possible.

- **During planning** - It can flag potential issues early, so the work gets the right amount of attention and time.
- **When assigning work** - Higher-risk work might go to a senior engineer, or get more oversight.
- **During review and testing** - Higher-risk changes can get more reviews, more testing, and better observability once they ship.

The goal is that anyone on the team can tell what's risky...not just the one person who's been here the longest and knows the system.

## Where Merge Lantern fits

This is a big part of what I'm working on with Merge Lantern. Today, it puts a risk score on every pull request, and changes to core areas of the application are one of the signals it looks at. A later feature will let teams tell Merge Lantern which areas of their app they consider sensitive, beyond the defaults. That way, what your team knows about its own codebase gets built right into the score.

## Get it out of their heads

Your senior engineers knowing what's risky is a great thing. Just make sure they aren't the only ones who know.

How does your team keep track of what's risky, beyond "ask the senior folks"?
