---
title: "Fermi Approximations"
description: "Decompose a problem, estimate each part roughly, and multiply. Errors tend to cancel."
course: how-to-think-clearly-in-the-era-of-ai
order: 19
section: Software
tags: [fermi, estimation, decomposition, planning, ai]
draft: false
---

# Fermi Approximations

At the 1945 Trinity nuclear test, the physicist Enrico Fermi dropped small scraps of paper as the blast wave passed, measured how far they moved, and estimated the yield at about 10 kilotons of TNT. The accepted figure was roughly twice that. He was off by a factor of two using elementary arithmetic.

Estimating within an order of magnitude (a factor of 10) is useful in most real decisions, and you can do it quickly.

## The method

1. **Decompose** the problem into parts.
2. **Estimate** each part to within about 3 times.
3. **Multiply** them together.

Your part estimates will be a bit too high or too low, and with luck they cancel each other. The final number is usually better than a direct guess. See the LessWrong guide to [Fermi estimates](https://www.lesswrong.com/posts/PsEppdvgRisz5xAHG/fermi-estimates) for more.

## Example: outreach volume

How many cold emails do you need to win 5 customers?

- Positive reply rate: about 0.5% (0.005)
- Reply to call: about 25% (0.25)
- Call to close: about 20% (0.2)

0.005 × 0.25 × 0.2 = 0.00025, so you need 1 / 0.00025 = **4,000 emails per customer**, and about **20,000** for five.

## Example: is a market big enough?

Say you consider selling appointment software to dental clinics in a country with 40 million people.

- One clinic per 5,000 people: 40M / 5,000 = 8,000 clinics.
- One in five has a problem big enough to pay for it: 1,600 clinics.
- You win 3% in the first year: about 48, call it 50.
- Each pays $3,000 a month: about $150,000 a month.

That seems feasible enough to test with a few real conversations before building anything.

## Fermi, expected value, and Bayes

Fermi estimates supply the inputs for the other tools. They give you the payoffs and probabilities for expected value, and the prior and likelihoods for Bayes. When you do not know a number: decompose, estimate, multiply.

## Practical rules

- Round aggressively: 7 becomes 10, and 320 becomes 300. Precision is not the goal.
- If two or more inputs are pure guesses, estimate again with a different breakdown. If the answers are in the same range, you are probably fine. If they are 10 times apart, something fundamental is wrong.
- Keep it short. The point is to stop you wasting time on bad ideas, not to build a model.

## AI perspective

**AI is a good partner for the decomposition step.** Ask a model: "Break this estimate into the smallest set of factors, and give a plausible range for each." It is quick at listing factors you missed, and that is where most estimation errors start. You should still choose the numbers, because a model's figures can be stale or invented.

**Estimate AI costs the same way.** Examples for an AI feature:

- Requests per day × tokens per request × price per token = daily cost.
- Documents × chunks per document × embedding size = index size.
- Users × tasks per user × minutes saved per task = time saved.

A two-minute Fermi estimate often shows that a feature costs 10 times more than expected, or that it saves almost nothing.

**Use two breakdowns.** Ask a model for an estimate, then do your own using a different decomposition. If they agree within a factor of about 3, accept it. If not, look for the wrong assumption.

**Check units and magnitudes.** Models make arithmetic and unit errors with confidence. Redo the multiplication, or have a tool compute it, and sanity-check the order of magnitude.

**Know the limits.** Fermi estimates are for deciding whether something is worth pursuing. They do not replace measurement. Once a decision matters, measure.

### Action questions

1. What project or idea are you excited about right now? Fermi it in 60 seconds: decompose, estimate, multiply.
2. Estimate the monthly cost and the time saved for one AI workflow you use. Does the result surprise you?