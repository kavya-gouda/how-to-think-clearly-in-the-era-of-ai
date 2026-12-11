---
title: "Expected Value"
description: "Multiply each outcome by its probability to compare risky options, and avoid the trap of judging decisions by their results."
course: how-to-think-clearly-in-the-era-of-ai
order: 8
section: Software
tags: [expected-value, decisions, probability, resulting, ai]
draft: false
---

# Expected Value

Most daily decisions run on gut feeling, and that is fine for small ones such as which coffee to order. Gut feeling is a poor tool for decisions that are costly or hard to reverse, such as "should we adopt X?" or "should I spend the next six months on Y?". It returns only yes or no, and it cannot be examined or corrected.

**Expected value (EV)** is a small piece of arithmetic that works better. It takes about a minute once you have practiced.

## The formula

EV is the sum of each possible outcome's value multiplied by its probability.

A coin game: heads pays $3, tails costs $1, and each has probability 0.5.

- Heads: 0.5 × $3 = $1.50
- Tails: 0.5 × (−$1) = −$0.50
- EV = $1.50 − $0.50 = **$1**

Play it 1,000 times and you should average about $1,000. Any short run can differ, and the more times you repeat the game, the closer the result gets to the EV.

## A worked example: new tool or tune what you have

You can adopt a new framework or improve your current system. Rough estimates, in hours saved over a year:

- **Adopt the new tool:** 10% chance it saves 200 hours, 90% chance it saves nothing and costs 20 hours of wasted effort.
  EV = 0.10 × 200 + 0.90 × (−20) = 20 − 18 = **+2 hours**
- **Tune the current system:** 80% chance it saves 15 hours, 20% chance it saves nothing.
  EV = 0.80 × 15 + 0.20 × 0 = **+12 hours**

The exciting option has the lower expected value. This is the usual use of EV: it shows when the attractive option is not the better bet.

## Your numbers are estimates

You will never know the exact payoffs or probabilities, and EV is not meant to be taken literally. It is a way to compare options side by side. The most useful habit is to **write the probability down**, even if it is a rough guess. "20%" is concrete and can be revised. "There is some risk" cannot.

Professional poker players run this arithmetic all the time. They look for situations with a small positive edge and skip the negative ones. Over many hands, a small edge wins, which is also why they need enough reserves to stay in the game until the edge pays off.

## The resulting trap

**Resulting** is judging a decision by its outcome. The term comes from Annie Duke's *Thinking in Bets*.

Choose between A and B:

- EV(A) = 2 × 0.8 = 1.6
- EV(B) = 10 × 0.2 = 2

B is the better choice, but it pays off only 20% of the time. If you pick B and lose, it is tempting to call it a mistake. If you pick A and win, it is tempting to call it genius. Both conclusions are wrong. A good decision can lose often, and a bad one can win often. You can't tell them apart from a small sample.

![Two-by-two grid "Grade the decision, not the result": a good decision with a bad outcome is bad luck, keep doing it; a good decision with a good outcome is a deserved win; a bad decision with a bad outcome is a deserved loss; a bad decision with a good outcome is luck, stop doing it.](../assets/images/fig-14.png)

## A second example: piloting a new practice

Suppose a 3-week pilot of a new practice costs 30 hours. You think there is a 60% chance it saves 3 hours a week for the next 26 weeks (78 hours), and a 40% chance it saves nothing.

EV = 0.6 × 78 − 30 = 46.8 − 30 = **+16.8 hours**

Positive, so the pilot is worth running. Doing this on paper for anything that costs more than a few days changes your decisions more through the act of writing down the probability than through the arithmetic.

## AI perspective

**Use EV on AI projects.** Teams often adopt an AI tool or agent because it feels like progress. Write the chances down: how likely is it to work in your setting, what does success save, and what does failure cost in cleanup and review time? Many AI projects have a small chance of a large gain and a large chance of rework, which is exactly the shape EV is good at weighing.

**Guard against resulting with AI experiments.** One bad output from a model does not prove a tool is useless, and one impressive demo does not prove it is reliable. Judge the process over many trials, using a test set and a pass rate, not a single run.

**Treat model-generated probabilities as guesses.** A model can help you list outcomes and think through the structure of a decision. The probabilities it gives are not data. Make your own estimates, then compare with its.

**The cost of verification belongs in EV.** An AI output that saves 10 minutes but needs 8 minutes of checking is worth little. Include checking time in the payoff.

### Action questions

1. Write an EV calculation for a decision you made in the last year, with probabilities and payoffs. Based on the EV, was it a good decision? Was the outcome different from the verdict?
2. Pick one AI tool or workflow you are considering. Estimate the probability that it works for you, the payoff if it does, and the cost if it does not.