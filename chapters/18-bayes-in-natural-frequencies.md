---
title: "Bayes in Natural Frequencies"
description: "Start with a prior, ask how likely the evidence is if you are right versus wrong, and update in small steps."
course: how-to-think-clearly-in-the-era-of-ai
order: 18
section: Software
tags: [bayes, probability, evidence, reasoning, ai]
draft: false
---

# Bayes in Natural Frequencies

Bayes' theorem is a simple idea: start with a rough guess of how likely something is (the **prior**), then update it as new information arrives. You stop asking "is it true or false?" and ask "how likely is it, given what I know?"

It is usually taught with conditional-probability formulas that hide the intuition. You do not need the formula. You need the habit of treating beliefs as probabilities and moving them with evidence.

## The one question

For any piece of evidence, ask:

> **How likely is this evidence if my belief is true, compared with how likely it is if my belief is false?**

Take a software vendor who says at the end of a demo, "This looks great, send me the details."

- If they will buy, they say it with probability about 0.9.
- If they will never buy, they also say it with probability about 0.9, because it is the politest way to end a call.

The phrase appears in both worlds at the same rate, so it tells you almost nothing.

Now suppose they ask, "Can you invoice us quarterly instead of monthly?"

- If they will buy, this is common: about 0.9.
- If they will not buy, almost nobody negotiates payment terms for something they do not want: about 0.1.

This is strong evidence, and your estimate should move a lot.

## Update in small steps

Chain updates one piece of evidence at a time. Use **odds** instead of percentages. A 10% chance is odds of 1:9. Each piece of evidence multiplies the odds by how much more (or less) likely it is under your belief.

Start with a 10% chance (odds 1:9) that a lead closes.

1. A fast reply is 2.7 times more likely if they are interested: the chance rises to about **23%**.
2. A question about price is twice as likely: about **37%**.
3. A no-show to the meeting is four times less likely if they are interested (×0.25): about **13%**.

![Line chart "Update in small steps": the chance a lead closes starts at a 10% base rate, rises to 23% after a fast reply (×2.7), to 37% after a question about price (×2), and falls to 13% after a no-show (×0.25).](../assets/images/fig-26.png)

You multiply instead of adding. That lets you move up or down quickly while keeping nuance. The same structure runs a sales funnel: take the value of a deal and the conditional probability at each stage, and multiply to get the expected value of the pipeline.

For a deeper, gentler explanation see Eliezer Yudkowsky's [intuitive explanation of Bayes' theorem](https://www.yudkowsky.net/rational/bayes).

## AI perspective

**Treat your AI tool's output as evidence, not as a verdict.** Ask the Bayes question: how likely is it that a model would give this confident answer if it were right, compared with if it were wrong? A fluent, confident answer is common in both worlds, so fluency is weak evidence. A cited source you can open and confirm, a passing test, or a reproducible result is strong evidence, because it is rare when the answer is wrong.

**Calibrate by base rate.** Your prior should come from experience: how often has this tool been right on this kind of task? For tasks where it is right 95% of the time, a quick skim may be enough. For tasks where it is right 60% of the time, verify everything.

**Update on failures.** After a model makes a mistake on a type of task, lower your prior for that type, and check more next time. After a run of verified successes, raise it and spend less review time. Keep a short log so you update on data and not on mood.

**Bayes is built into how models work.** Language models predict the likelihood of the next token from context, and many classification systems output probabilities. A model that says "90% sure" is not necessarily right 90% of the time, so check calibration on your own cases.

**Use a model to generate the likelihood questions.** Ask: "What evidence would distinguish hypothesis A from B? How common is each piece of evidence under each hypothesis?" Then judge the answers yourself.

### Action questions

1. Pick a belief you hold about your work (this design will "definitely scale", this hire is "clearly great", this tool "is reliable"). Write down your prior. Then ask how often you would see your best evidence if the belief were false.
2. For one AI task you do regularly, estimate how often the output is correct. What evidence would change that number?