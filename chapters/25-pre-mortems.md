---
title: "Pre-mortems"
description: "Imagine the project has already failed and explain why. Stories surface more specific risks than asking what might go wrong."
course: how-to-think-clearly-in-the-era-of-ai
order: 25
section: Techniques
tags: [pre-mortem, planning, risk, failure-modes, ai]
draft: false
---

# Pre-mortems

A pre-mortem is a simple and cheap way to improve plans. It is useful for projects, deals, launches, personal goals, and training plans.

## Three ways to look at failure

**Planning ahead.** In a typical review someone asks "what might go wrong?" The group spends an hour listing risks and ends up with three to five vague ones. When the project fails, it fails for a reason nobody named. Planning-fallacy estimates are best cases, and so are risk lists.

**Post-mortem.** After a project fails, the team asks "what went wrong?" This is a standard practice and a good one. But it comes after the damage.

**Pre-mortem.** Change the tense of the post-mortem. Say: **"It is one week from today. The project has already failed. Why did it happen?"**

Research on "prospective hindsight" (see [Mitchell, Russo and Pennington, 1989](https://onlinelibrary.wiley.com/doi/10.1002/bdm.3960020103)) found that imagining an event as already having happened increases the specificity and quality of the reasons people produce.

## Why it works

"What might fail?" is abstract, so your mind gives abstract answers. People think in stories: characters, events, and causes. "Why did it fail?" invites a story, and the story fills in details such as what happened on Tuesday, who forgot to send which message, and which assumption broke. You then gather as many stories as possible, group them into failure modes, and design fixes.

![Flowchart "The pre-mortem loop": write the plan with actions and dates; imagine it is a week later and it failed; write the story in past tense; fix the biggest cause. If you are shocked at the failure, ship it; if you are not surprised, loop again.](../assets/images/fig-34.png)

## Worked example

Goal: publish a post every day for 40 days.

Pre-mortem note from day 40: "Only 11 of 40 posts were published. In the first week other work took over, I broke the streak, and after that I aimed for a higher quality than the habit needed. Output fell to one or two a week."

Fixes that follow from the story:

- Make writing the first task of the day, so other work cannot displace it.
- Use a Ulysses contract against breaking the chain, such as a public schedule.
- Define a minimum acceptable post, so a bad day still counts.

## Why it is worth doing

It takes about 15 minutes and one page. The failure it replaces often costs months. If it finds nothing, you lost 15 minutes.

## AI perspective

**The pre-mortem is one of the best uses of AI in planning.** A model can write dozens of failure narratives in seconds, each with different characters, events, and causes. You read them and think "yes, I could easily have messed that up". Recognition is fast, and it surfaces risks that you would not have listed.

**A prompt you can reuse:**

> Plan: [your plan, with actions and dates]. It is six months later and this failed. Write three different post-mortems, each with a different primary cause. Be specific about weeks, people, and mechanisms.

Then do the human part: pick the most plausible stories, rank them, and design the cheapest fix for each before the plan starts.

**Use it on AI projects specifically.** Typical failure stories: the demo worked but production data was messier; nobody owned evaluation; costs grew with usage; users did not trust the output; a vendor changed the model and behavior shifted; a prompt injection leaked data; the team could not tell whether it was working. These are common enough to check before you build.

**Don't stop at one run.** Models repeat the typical failures. Ask for unusual ones too ("what failure would surprise me?"), and add your own knowledge of your team and context, which a model does not have.

### Action questions

1. Pick the plan you are most excited about. Pretend it is one month later and it failed. Write the story in five past-tense sentences, naming the week and the mechanism.
2. What is the cheapest single fix for the most likely cause? Can you do it before the plan starts, not after?
3. Run a pre-mortem on one AI project or workflow you are building. What are the three most likely failure stories?
