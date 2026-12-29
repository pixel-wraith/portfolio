---
title: "Building Fast With AI? Here Are the Rules I'd Never Drop"
description: "Ship faster, drop the \"slow stuff,\" and get with it or get left behind. If you're building with AI, you've heard it all...but when robots took over car production lines, nobody ripped out the safety features to keep up. Here's what I'd fight to keep, and what can actually change."
date: "2026-12-29"
tags: ["ai", "softwareengineering", "testing", "productivity"]
slug: "building-fast-with-ai-here-are-the-rules-id-never-drop"
cover: "https://images.wraithcode.io/2026-12/car-manufacturing-robots-1600.webp"
published: true
---

"Get with it." "Ship faster." "If you're still doing it the old way, you're going to get left behind."

If you're building anything with AI right now, you've probably heard some version of this. Maybe it's coming from leadership. Maybe it's an AI mandate. Maybe it's yet another post in your feed telling you the "slow stuff" is holding you back.

And it doesn't matter if you're an engineering leader, a developer being asked to do more and be more productive, or someone non-technical who just started building with AI. The message is the same...drop the slow stuff and go.

But think about it for a second. When robots took over automobile production lines, did car makers rip out the safety features so they could crank out cars faster? Of course not! The robots were just a new tool, and everything we'd already learned about building cars safely still applied.

AI is that same kind of tool. And if anything, the new tools need the old rules more than ever.

Let's dive in!

## What "dropping the slow stuff" looks like

In practice, it means skipping things like:

- User research to know what should actually be built
- Planning thoroughly enough to account for all the use cases
- Proper, thorough error and exception handling
- Thinking through how a new change will impact the rest of the system
- Checking whether the functionality already exists before building it again
- Keeping things backward compatible
- Testing thoroughly and accurately
- Observability of any kind

...and the list goes on and on.

## Why the old rules matter more now

More code is being written, and more software is being built, than ever before. And it's being built faster. But when speed goes up, quality often goes down.

On top of that, people don't understand the software they're building as intimately as they used to. We're paying less attention to everything, and we're not manually checking all the different use cases ourselves anymore.

So having a clear understanding of what should be built, and ways to know when it isn't working or has been broken, is even more important than it used to be. Without those, nobody's data is safe, nothing holds up at scale, and you're one faulty release away from a company-ending lawsuit.

And here's the kicker...almost none of these risks are new. Which is exactly why the people who've already lived through them are the ones worth listening to right now.

## If I had to pick three

Everything on that list matters more today. But if I could only pick three, these are the ones I'd defend first.

### 1. Build what's actually needed

Take the time to figure out what's actually needed before you build it. Building 10 things nobody asked for (or needed) might feel productive, but nobody's handing out gold stars for features nobody uses.

### 2. Test what matters

I'm talking about thorough unit and component tests, plus E2E and integration tests that cover the most important flows for your core functionality.

Skip the crappy tautological tests. Skip the unimportant UI tests that just check for some static text. Neither one tells you whether the things your users depend on still work.

### 3. Observability

Know how users are actually using your software. Have alerting and monitoring set up for errors and failures.

When nobody's manually clicking through every use case anymore, this is how you find out something broke.

## What can change

None of this means everything has to stay exactly the same. Some of the old ways should change.

### Plan up front

When we were hand-writing code, it was really common to just figure things out as we worked through them. Now it's time to learn to plan up front:

- Identify the use cases
- Identify all the areas in the system that will be impacted
- Identify what needs to be tested and confirmed
- Define what both "done" and "success" look like when all the work is finished

Funny enough, AI is what finally got a lot of us to do the planning we always skipped.

### Know where the risk is

Learning to identify risk levels is more important than ever. More people are getting involved in the building process, and more software is being built. That means the surface area where issues can show up is getting bigger, and attention is being spread thin.

Knowing where the risk is high tells you where your limited time and attention should go.

That's how I work in my own software laboratory. My AI agent checks the risk level of every change. Elevated or high risk comes to me. Low-risk changes that stay out of sensitive areas can merge without me a good chunk of the time.

## How to handle the pressure

First, stay open-minded and curious. People who close their minds to the changes going on in the industry are already being replaced.

You don't have to give yourself over entirely to AI. Just be open and willing to try different things, and willing to change. Change is hard for a lot of people...but the ones who won't change are the ones who get left behind.

Then start thinking about what systems you'd need in place to trust yourself to move faster and use AI more. I've listed a bunch here, but this is by no means a comprehensive list. (And I fully expect my own list to change over the next few months.)

So what's on your list? What would you need in place to trust yourself to move faster with AI?
