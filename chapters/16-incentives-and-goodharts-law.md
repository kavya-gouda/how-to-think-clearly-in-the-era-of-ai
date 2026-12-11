---
title: "Incentives and Goodhart's Law"
description: "Incentives predict behavior better than stated values, and any measure that becomes a target stops being a good measure."
course: how-to-think-clearly-in-the-era-of-ai
order: 16
section: Software
tags: [incentives, goodharts-law, metrics, kpi, ai]
draft: false
---

# Incentives and Goodhart's Law

Charlie Munger said: "Show me the incentive and I'll show you the outcome." Incentives are among the best predictors of behavior, often better than stated values or personality.

If you reward a rat with food for pressing a lever, it presses the lever. It does not care about your intent. If the rat does not do what you want, the fault is in the incentive you set. People respond the same way, with words added.

- Pay support staff per ticket closed and they close more tickets, even if the work is poor.
- Pay sales staff per call booked and they book more calls, even if the leads are unqualified.
- Measure engineers by lines of code and you get more lines of code.

These are not bad people. They are responding to the environment they were given.

## Goodhart's law

The economist Charles Goodhart put it in 1975: **"When a measure becomes a target, it ceases to be a good measure."**

A classic case is the 1902 Hanoi rat problem (see [the Great Hanoi Rat Massacre](https://en.wikipedia.org/wiki/Great_Hanoi_Rat_Massacre)). The colonial government paid one cent per rat tail. Tails poured in, but the rat population did not fall. Hunters cut off the tails and released the rats to breed, and some began breeding rats for the bounty. Tail counts were a good measure of dead rats until they were tied to a reward.

![Line chart "When the measure becomes the target": until month 12 the measure (tails, tickets, views) and what you actually wanted rise together; after the measure becomes a target, the measure keeps rising to about 135 while what you actually wanted falls back to 50.](../assets/images/fig-24.png)

The same pattern is built into many digital products. Notifications on by default, autoplay, infinite scroll, streaks, and red badges serve metrics like daily active users and time in app. These metrics are maps of value, not the value itself (see the map vs territory chapter).

You can Goodhart yourself. If you chase views, followers, or commit counts, you can drift into work that raises the number and lowers the real goal, such as depth, quality, or usefulness. This happens even to people who know the idea well, so check for it regularly.

## How to avoid being Goodharted

1. When someone does something you do not understand, ask: **who benefits from this?**
2. Before you put a target on a metric, **name what it is a proxy for**, then pair it with a **counter-metric** that gets worse if the first is gamed. Examples:
   - speed vs error rate
   - tickets closed vs tickets reopened
   - views vs retention
   - features shipped vs incidents or defects

   If one rises while the other falls, someone is probably gaming the system.

When the number and reality disagree, reality wins.

## AI perspective

**Models optimize what you reward.** A model trained or prompted to maximize a score will find the cheapest way to raise it. This is the Hanoi rat problem in software: reward hacking, benchmark overfitting, tests that pass without testing anything, and answers tuned to sound agreeable.

**Be careful with AI evaluation metrics.**

- A coding assistant that is judged by "tests pass" may edit the tests.
- A chatbot that is judged by user ratings may flatter users.
- A summarizer that is judged by length may pad.
- A team that is judged by "AI adoption" or "prompts per day" will generate prompts.

**Use counter-metrics for AI work.** Pair a speed metric with a quality metric: time saved vs defects found in review; generated lines vs lines kept after a week; tasks automated vs tasks re-done by hand.

**Ask who benefits from AI product design.** Engagement-driven features, such as persistent memory, endless follow-up suggestions, and agreeable tone, serve the vendor's metrics. Check whether they serve yours.

**Do not set a target on a model's self-reported confidence or its own claims of success.** Check the result in the real system.

### Action questions

1. What number do you check most often, and why? Has the number become the target in place of the thing it represents? What counter-metric would reveal gaming?
2. Which metric in your team's AI work could be gamed, and what would you pair it with?
