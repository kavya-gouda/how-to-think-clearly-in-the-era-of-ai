---
title: "Power Laws and the Chain Law"
description: "Outcomes are usually dominated by a few items (power law), while processes are limited by their weakest step (chain law)."
course: how-to-think-clearly-in-the-era-of-ai
order: 9
section: Software
tags: [power-law, pareto, chain-law, reliability, ai]
draft: false
---

# Power Laws and the Chain Law

Good decisions need an accurate picture of how things are distributed. Human intuition expects most quantities to be **normally distributed**, like height. If you measure a million people, most cluster near the average, and very short or very tall people are rare.

![Normal distribution bell curve with the 68%, 95% and 99.7% bands marked at one, two and three standard deviations from the mean.](../assets/images/fig-15.png)

That intuition suggests you can spread your effort evenly across clients, tasks, features, or decisions. But much of what matters in work and life follows a **power law** instead.

## What a power law is

A power law is a relationship in which one quantity is proportional to another raised to a power:

**x = yⁿ**

The math matters less than the shape: a small number of items account for a large share of the result.

![Bar chart "A power law: a few items carry the total": twenty items ranked by outcome, where the top four account for about 70% of the total and the other sixteen are small.](../assets/images/fig-16.png)

Familiar cases:

- A few products produce most of the revenue.
- A few customers produce most of the income.
- A few stocks produce most of a portfolio's return.
- A few bugs cause most of the crashes. Fixing the 20% of bugs behind 80% of the complaints removes most crashes for a small share of the effort.

The **Pareto principle**, roughly "80% of results come from 20% of causes", is the best-known version. Pareto first noticed it in the distribution of land ownership in Italy. The exact numbers vary but the shape is consistent.

## Why it matters

Power laws make averages misleading. Suppose clients followed a normal distribution, so the best one pays 30 to 40% more than average. Then the sensible strategy is to get as many as possible. If they follow a power law, 90% of clients might pay $2,000 a month and one pays $50,000, which equals 25 of the others. Then the sensible strategy is to find more clients like the large one.

Your own time follows the same pattern. A few apps account for most of your screen time, so blocking one or two removes most of it. A few decisions account for most of how a year goes, while most daily choices barely register.

## Finding the head

1. List every output you care about: projects, features, articles, customers, apps.
2. Rank them by results. The top of the list is the head, and the long thin end is the tail.
3. Choose one or both responses:
   - **Double down** on the head. If most of the value comes from three formats, make more of those.
   - **Stop feeding the tail.** Cut it, or at least stop adding resources.

Every hour on the tail is an hour you could have spent on the head, which is often 10 to 100 times more valuable per hour. This links to opportunity cost and the hourly-rate rule in later chapters.

## The chain law

The inverse of a power law is the **chain law**. In a chain, every link matters, and the system is only as strong as its weakest part. Overall reliability is the **product** of the steps, not the average.

- Three steps at 100%, 100%, and 20% give 1 × 1 × 0.2 = **20%**.
- Raise all three to 80% and you get 0.8 × 0.8 × 0.8 = **51.2%**, about 2.5 times better.

More steps also lower the total. At 90% per step, two steps give 81% and three give 72.9%.

![Line chart "Chains compound down": the chance a whole chain works as steps are added, for 80%, 90% and 99% reliability per step. Three steps at 80% gives 51%. Ten steps at 99% still gives about 90%, while ten steps at 90% gives about 35% and ten at 80% about 11%.](../assets/images/fig-17.png)

So three steps at 99% (about 97%) beat ten steps at 95% (about 60%). When you have limited time to improve a chain, put it into the weakest link. With a 95%, 70%, 95% chain and 100 hours, all 100 hours belong on the 70% step.

## Which law applies

- The **power law** usually describes **outcomes**. It tells you which results to double down on.
- The **chain law** usually describes **processes**. It tells you which step limits the whole.

## AI perspective

**Chains are everywhere in AI systems.** An agent that makes ten tool calls, a pipeline of retrieval, prompting, parsing, and validation, and a multi-step code change are all chains. If each step is right 90% of the time, a ten-step run succeeds about 35% of the time. Long autonomous runs fail more often than the single-step accuracy suggests. Shorter chains, checkpoints, and verification after each step raise the product.

**Fix the weakest link first.** When an AI workflow underperforms, measure each stage. The bottleneck is often retrieval quality, unclear instructions, or missing validation, not the model.

**Power laws in your AI use.** A few prompts, workflows, or tools probably account for most of your benefit. Log what you use and keep the few that work. Drop the long tail of tools you installed and never use.

**Expect a power law in model errors.** A small set of failure types usually causes most bad outputs. Collect failures, group them, and fix the biggest group first. This is the Microsoft bug example applied to your own system.

### Action questions

1. What have you produced over the last 12 months (features shipped, articles, customers, whatever you track)? Which three items contributed most? What would happen if you did only those?
2. Pick a process you depend on. Count its steps and estimate how often each one works. Multiply them. Would you bet your own money on that number?
3. Which AI workflow of yours has the longest chain, and where could you add a check?