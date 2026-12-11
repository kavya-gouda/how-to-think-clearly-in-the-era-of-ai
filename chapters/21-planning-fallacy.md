---
title: "Planning Fallacy and the Multiplier"
description: "Estimates are best cases. Use the outside view and a multiplier to get a realistic number."
course: how-to-think-clearly-in-the-era-of-ai
order: 21
section: Software
tags: [planning-fallacy, estimation, outside-view, reference-class, ai]
draft: false
---

# Planning Fallacy and the Multiplier

Tasks take longer than you expect. This holds even after years of missed deadlines and even after learning about it. When you plan, you imagine the steps as a smooth path from start to finish. You cannot easily imagine all the ways things go wrong, because there are many more ways to fail than to succeed and most of them are invisible until they happen. So your estimate is not a forecast. It is a **best case**, and you should read it that way.

## How large is the gap?

- In a study of 258 transport projects worth about $90 billion ([Flyvbjerg et al.](https://arxiv.org/abs/1303.6604)), 9 out of 10 had underestimated costs. The average overrun was 28%, and 45% for rail. These were run by experienced engineers with decades of data.
- In a classic psychology study (Buehler, Griffin and Ross, 1994), students predicted when they would finish a thesis. Only 13% finished by the date they were "50% sure" of, 19% by their "75% sure" date, and 45% by their "99% sure" date.

![Bar chart "Even the 99% date was missed more often than not": students' confidence of finishing by a date versus the share who actually did. At 50% confidence 13% finished, at 75% confidence 19% finished, at 99% confidence 45% finished.](../assets/images/fig-28.png)

## Fix 1: the multiplier

Take your inside-view estimate (the happy-path one) and multiply it by a constant. Many people use 3, others 2, and some about 1.5. If your own record is better, use your own number. To find it, look at how long your last few projects took compared with your estimates.

## Fix 2: the reference class

Look at similar projects, not at this one in isolation. This is the **outside view**. Instead of "how long will this take?", ask "how long did the last three like it take?"

You will resist the answer. The reference class feels too pessimistic because you can see every reason your case is different. That feeling is the fallacy at work.

## Using it

1. Make your usual estimate.
2. Apply the multiplier, or the reference-class figure.
3. Use that number for quotes, contracts, and commitments.

If the number looks too big, it is probably closer to reality than yours. This is not a license to slack. Keep tight internal targets for each step, and give outside stakeholders the realistic date.

## AI perspective

**AI estimates inherit the planning fallacy.** Ask a model how long a project will take and it will usually give a smooth, happy-path answer, much like a hopeful person would. Treat it as an inside view, then apply the multiplier.

**AI makes the first 80% fast and the last 20% slow.** A prototype appears in an afternoon, which makes the whole job feel almost done. The remaining work is integration, edge cases, security, tests, and operations. That is where most of the schedule goes. Do not estimate the whole project from the speed of the demo.

**Use reference classes with AI projects.** Ask how long your last three AI integrations took from demo to production. Start from that, not from the time to a working demo.

**Track your own multiplier for AI-assisted work.** Record your estimate and the actual time for a few tasks, with and without AI. The ratio is more useful than any claim in a blog post.

**Use AI to build the outside view.** Ask a model to list the ways a plan could slip, then compare with your own history. It is good at generating failure modes that you did not think of, which is exactly what the planning fallacy hides. See the pre-mortem chapter.

**Beware of speed claims.** Reported gains such as "3x faster" are usually measured on selected tasks. Check them against your own work before you plan around them.

### Action questions

1. Think of the last project you estimated. What was the ratio between your estimate and the actual time? Use that as your multiplier.
2. Which current commitment is based on a happy-path estimate? What is a realistic date?
3. For AI-assisted work, what is the time from demo to production in your last three projects?