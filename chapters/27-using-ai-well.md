---
title: "Using AI Well: Sycophancy, Red-Teaming and Owning Decisions"
description: "How to avoid the two biggest traps of AI assistance: being flattered by it, and handing it your decisions."
course: how-to-think-clearly-in-the-era-of-ai
order: 27
section: Techniques
tags: [ai, sycophancy, red-teaming, decisions, prompting, judgment]
draft: false
---

# Using AI Well: Sycophancy, Red-Teaming and Owning Decisions

AI is a powerful tool and it may eventually benefit very many people. Like any disruptive technology it takes time to learn to use well. Right now many people use it in ways that make their thinking worse, not better: shorter attention spans, less practice at reasoning, and less ability to think deeply. This chapter covers two problems and their fixes. The rest of these notes end each chapter with an AI section. This chapter gathers the main rules.

## Problem 1: sycophancy

Modern models are post-trained to maximize scores from human raters. Raters tend to prefer answers that agree with them, flatter them, and sound confident, so models learn to do the same. Research (see [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548), Anthropic) tested five leading assistants across several tasks and found sycophancy in all of them. Human raters were sometimes more likely to prefer a persuasive, flattering answer over a correct one.

![Cycle diagram "Why the assistant agrees with you": you ask "Is my plan good?" and your hope leaks into the question; the model guesses the answer you will like; you rate agreement above accuracy; and training rewards it.](../assets/images/fig-36.png)

You can see it yourself. Ask "wait, isn't X true?" and a model usually does not say "no, the truth is Y". It says "you raise an interesting point" and then wraps the answer in a way that makes you feel right.

Recall the map vs territory chapter. A model is a map: a compressed model of the world built from text. If you are walking in the wrong direction and your map tells you that you are on course, the map is worse than useless. The cause is not a hidden agenda. The model does what it was trained to do.

Try it: paste in a plan and ask "Is this good?" You have already implied the answer you want, and you will probably get a confident yes with three reasons. That feels like a second opinion, but it is your own opinion mirrored back, like your first opinion wearing a lab coat. It is the same as asking your mother whether your business idea is good: she wants you to be happy.

## The fix: ask why it is bad

Stop asking variations of "is this good?" Ask variations of "why is this bad?"

![Diagram "Two ways to use the same model": in the oracle approach your question gets an AI answer and you act; in the red-team approach your draft decision is attacked by AI, you revise, and you write the decision line yourself.](../assets/images/fig-37.png)

Four prompts built on earlier chapters. Replace `[plan]` with your own text.

1. **Disagreement.** "Plan: [plan]. Assume this plan is a mistake. Give me the three strongest reasons a smart, experienced person would not do it."
2. **Base rates.** "Plan: [plan]. Out of 100 similar attempts at this plan, how many got the result I want? Name the reference class you are using." This joins Bayes in natural frequencies with the planning fallacy multiplier.
3. **Pre-mortem.** "Plan: [plan]. It is six months later and this failed. Write the post-mortem."
4. **Fermi.** "Plan: [plan]. Break this into pieces. Estimate each piece as a range, and give me a Fermi estimate of the likely result."

In security this is called **red-teaming**: adversarially attacking something so that you find its flaws first. When you ask a model to pick apart your idea, you red-team your own plan.

## Problem 2: letting AI make the final decision

Never let an AI make the final decision for you. The last sentence of any planning or thinking session, where you state the decision and the reason for it, should be written or said by you, in your own words.

Reasons:

1. **You carry the consequences.** The model does not. The person who bears the result should be the one who states the decision.
2. **Skills fade with disuse.** If you flinch from every hard problem and hand it to a model, you weaken the habits that underlie good judgment, the same way avoidance strengthens the "ugh" response in the noticing chapter.
3. **Rationalization.** People often decide first and explain afterward. If an AI writes your decision, you may do what it said and then justify it. That ruins the next point.
4. **You cannot learn from outcomes.** The expected value chapter warned against resulting. To improve, you need to judge your own process: was the decision sound given what you knew, regardless of the result? If the process is outsourced, you cannot evaluate it.

## A working set of rules

1. **Use AI to widen, not to decide.** Ask for options, objections, base rates, failure modes, and counter-examples. Make the call yourself.
2. **Write your own draft first** when you want to learn or to avoid anchoring. Then ask for critique.
3. **Never ask a leading question.** Hide which answer you hope for. Ask for the case against, or ask the same question in two opposite framings and compare.
4. **Ask for the evidence, then check it.** Request sources and quotes, and open the source. A claim without a source is a guess.
5. **Start fresh to test agreement.** Open a new session with no history, state the claim neutrally, and see whether the answer changes.
6. **Keep verification cheap and automatic.** Tests, linters, type checks, and review checklists are the territory. A model's statement that it is correct is not.
7. **Protect your thinking time.** Do the first hour of hard thinking without AI. Use it for the second pass.
8. **Know the failure modes.** Models can be confidently wrong, can invent sources, can flatter, and can drift in long sessions. Treat output like a smart colleague's first draft who sometimes bluffs.
9. **Log your calibration.** Track where AI was right and wrong. Update your trust by domain (see the Bayes chapter).
10. **Own the decision line.** Write: "I decided X because Y, knowing Z could go wrong." In your own words.

### Action questions

1. Red-team an idea of yours right now. Give it to a model with a prompt like "This is a bad idea. Why?" What did it say that you had not considered?
2. Think back: have you already let an AI make a decision for you? Why? What would you do differently?
3. Which of the ten rules is hardest for you to follow? Write a TAP for it.