---
title: "TAPs: Trigger-Action Plans"
description: "If-then plans that close the gap between knowing and doing, with advice on choosing triggers and installing them."
course: how-to-think-clearly-in-the-era-of-ai
order: 23
section: Techniques
tags: [taps, implementation-intentions, habits, triggers, ai]
draft: false
---

# TAPs: Trigger-Action Plans

The earlier chapters are general-purpose "software" for thinking. This one starts a set of short, immediately usable techniques that chain thought to action.

A common failure remains: you understand and agree with a technique, and when the moment comes you do not act. That is akrasia, and trigger-action plans (TAPs) are the main fix.

## What a TAP is

A TAP has the form: **When X happens, I will do Y.** It is an IF-THEN statement, a rule of life, or a standard operating procedure for yourself. It removes the "should I do this?" step, which is where most intentions die.

Examples:

- When I sit down at my desk, I open the document I need to work on before anything else.
- If my phone is in my workroom and I notice it light up, I move it to another room.
- When I catch myself saying "I'll figure this out later", I set a five-minute timer and list the steps.

In research this is called an **implementation intention** (Peter Gollwitzer). A 2006 meta-analysis of 94 studies with 8,461 participants found an effect of about 0.65 standard deviations from a simple plan that takes about 30 seconds to make. That is a medium-to-large effect: roughly moving from the 50th to about the 74th percentile of people who act on their goals.

![Two overlapping bell curves "Implementation intentions: 94 studies, 8,461 people": goal-only is centered at 0, and goal plus if-then plan is centered at d = 0.65 standard deviations higher.](../assets/images/fig-30.png)

It works for the same reason as the willpower chapter. You make the decision once, while calm and clear, and then hand the controls to the IF-THEN rule. Deliberating every time is like doing a heavy lift when you could skip it.

## What makes a trigger work

The trigger is the usual point of failure. It should be:

1. **Obvious.** You cannot miss it. "When I feel like procrastinating" is not obvious. "When I open a new browser tab" is.
2. **Visceral.** Tied to a physical or sensory cue: the phone in your hand, the door clicking, sitting in your chair, the first sip of coffee.
3. **Reliable.** It fires every time you are in the target situation and not otherwise. "3:00 pm" is unreliable because you have no internal clock. Use an alarm set in advance.

The **action** must be small and physical. "Spend two hours writing" is too large. "Open the document and write one sentence" works, because one sentence tends to lead to the next. The TAP only has to get you moving.

## How to install one

Writing a TAP down is not enough. You need to **rehearse** it. This is the step most people skip. A method from [LessWrong's guide to trigger-action planning](https://www.lesswrong.com/posts/W5HcGywyPoDDdJtbz/trigger-action-planning):

1. Close your eyes and vividly imagine the trigger: where you are, what it looks, sounds, and feels like.
2. Imagine yourself doing the action.
3. Repeat ten times. It takes under two minutes.

Then put the trigger in your path. If the TAP is "when I see my running shoes by the door, I put them on", leave them at the door. Check in after a week. If it did not fire, the trigger is the problem, not you. Choose a more noticeable one and rehearse again.

![Flowchart "Installing one TAP": pick one trigger, write the sentence, rehearse it ten times (highlighted), put the trigger in your path, check in a week later; if it did not fire, pick a more obvious trigger.](../assets/images/fig-31.png)

## Chaining

TAPs can be chained so that the action of one is the cue for the next. A morning routine is a good example: wake up, start the coffee; start the coffee, wash your face; wash your face, fetch the coffee; take the coffee to your desk, open your laptop; open the laptop, open the first work document. After some repetitions it runs without thought, and the first hours of the day happen on rails.

Use the clarity you have in your best state to make sure that you keep moving even when you are not in it.

## AI perspective

**TAPs are the cheapest guardrails for working with AI.** Write them for the moments where you are most likely to skip a step:

- When an AI tool produces code, I run the tests before reading the explanation.
- When a model states a fact I will repeat to someone else, I open one primary source.
- When I am about to paste anything into a chat, I check for secrets and personal data.
- When I notice I have sent the third prompt on the same problem, I stop and write down what I actually want.
- When I finish a session, I write a resume note (see the attentional residue chapter).
- When a change touches production, I wait for a human review before I merge.

**Make the trigger obvious in the tool.** Put the TAP where it fires without your memory: a pre-commit hook, a CI check, a snippet that appears when you open a new chat. A hook is a TAP that a machine keeps for you.

**Use AI to help you write and rehearse TAPs.** Ask a model to turn a vague intention into a concrete trigger and a one-step action, then to list the ways the trigger might fail to fire. Rehearse the result yourself.

**Do not let AI hold the cue.** A reminder that an assistant sends you is helpful, but if you tend to ignore notifications, an obvious physical cue works better. Test what actually fires.

### Action questions

1. Take the technique from these notes you most want to use. Write it as a TAP: when (cue), I (action). Rehearse it ten times now.
2. Write three TAPs for your AI workflow, each tied to a trigger that is hard to miss.
3. Which of your TAPs failed to fire last week? What would make the trigger more obvious?