---
title: "Chesterton's Fence"
description: "Understand why a rule or process exists before you remove it."
course: how-to-think-clearly-in-the-era-of-ai
order: 17
section: Software
tags: [chestertons-fence, systems, change-management, legacy, ai]
draft: false
---

# Chesterton's Fence

G. K. Chesterton told [a parable in 1929](https://catholiclibrary.org/library/view?docId=/Contemporary-EN/XCT.165.html&chunk.id=00000011). Two reformers walk down a road and come to a fence. One wants to tear it down because he cannot see the point of it. The other says: first find out why it is there, and then you may tear it down.

## The idea

Every fence (a rule, law, workflow, process, or standard procedure) cost someone time, effort, or money to build. People tend to conserve those things, so there was probably a reason.

In work, fences show up as odd steps in a process, a strange approval requirement that adds days, or inexplicable items on a checklist. A newcomer is tempted to cut through the red tape. That feels decisive. But many odd steps came out of costly lessons before you arrived, and removing them re-runs an experiment where you may be the one who pays.

You do not have to respect every tradition. Treat a fence like a map: a compressed, often useful version of the process. Understand it, then decide.

You have your own fences too. Why are the plates in the upper cabinet and not the more convenient lower one? Because stacking more than four makes them catch. You built that fence after a small event taught you something, and you forgot the event.

## How to deal with a fence

Order of operations: **understand the fence first, then decide.**

![Flowchart "Chesterton's fence in practice": for a rule you want to remove, ask whether you know why it is there. If yes, decide on the merits. If no, ask the builder and check the history. If it is still unknown, remove it and watch if the change is reversible, and leave it if the change is irreversible.](../assets/images/fig-25.png)

Ways to find the reason, usually within ten minutes:

1. Ask the person who built it (best).
2. Read the document history.
3. Read the git log and commit messages, if it is code.
4. Search old email or chat threads, if it is a procedure.
5. Think through what would happen if the fence were gone for a week or a month.

Often you will find that the fence was needed in 2021 and no longer is, because the technology changed. Then you can remove it with confidence and little risk. If you still cannot find a reason, the decision depends on **reversibility**: if you can undo the removal cheaply, remove it and watch closely. If you cannot, leave it.

## AI perspective

**AI is a fast fence remover.** Ask a model to "simplify this code" or "clean up this process" and it will happily delete the odd-looking guard clause, the strange timeout, or the extra approval step. It has no memory of the outage that created it. Generated refactors need a fence check before merge.

**Practical habits:**

- Before accepting a deletion, ask the model to explain why each removed part might exist, and check the history yourself.
- Use `git blame` and `git log` to find the reason behind odd lines. Models can summarize the history, but read the original commit message and ticket.
- Write the reason into the code or document. A comment that says why prevents future fence removal.
- Keep tests for past incidents. A regression test is a fence with a label on it.

**AI can also help you find the reason.** Give a model the history of a file or a long thread and ask for hypotheses about why a rule exists. Treat the output as leads to verify, not as the answer.

**Be careful with AI-generated rules.** A fence built by a model, such as an unexplained guardrail in a prompt or policy, becomes a fence that someone later has to understand. Record why it exists.

### Action questions

1. Which rule, step, or habit have you been meaning to stop because it looks pointless? How would you find out why it exists?
2. Which fence did past-you build for current-you that you are not following? What event made you build it?
3. When did an AI-suggested cleanup last remove something that turned out to matter?
