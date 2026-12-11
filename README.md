# How to Think Clearly in the Era of AI

Study notes on thinking clearly while working next to AI systems. The set has 28 chapters, one Markdown file each, with 38 diagrams and charts.

Each chapter explains one idea, such as defaults, expected value, map vs territory, or pre-mortems. Each ends with an **AI perspective** section on how the idea changes when you work with AI tools, and with **action questions** for retrieval practice.

## How to read

1. Read the chapters in order once to see the whole shape.
2. Read them again one at a time. Answer each chapter's action questions from memory before moving on.
3. Pick one idea, turn it into an if-then plan (chapter 23), and start using it.

## Chapters

| # | Chapter | Summary |
|---|---------|---------|
| 1 | [Introduction: Thinking Clearly When AI Does So Much of the Thinking](chapters/01-introduction.md) | Why clear thinking is a hardware and software problem, and why AI makes both halves more important. |
| 2 | [The Biological Basis of Cognition](chapters/02-biological-basis-of-cognition.md) | Attention, working memory and executive function, why the brain is stingy with energy, and how chunking stretches a four-item memory. |
| 3 | [Willpower and Self-Control](chapters/03-willpower-and-self-control.md) | Why clear-headed people mostly avoid temptation instead of resisting it, and why you should plan as if willpower is limited. |
| 4 | [Choice Architecture and Defaults](chapters/04-choice-architecture.md) | Every choice you face was arranged by someone. How defaults shape behavior, and how to set your own. |
| 5 | [Friction](chapters/05-friction.md) | Friction is any cost between a person and a behavior. Add it to do less of something, remove it to do more. |
| 6 | [Optimizing Your Hardware: Biology](chapters/06-optimizing-your-biology.md) | Sleep, light, caffeine, blood work, diet and exercise ranked by expected payoff for clear thinking. |
| 7 | [Optimizing Your Hardware: Environment](chapters/07-optimizing-your-environment.md) | Air, noise, light, clutter, notifications and screen setup: workspace changes that raise the quality of your thinking. |
| 8 | [Expected Value](chapters/08-expected-value.md) | Multiply each outcome by its probability to compare risky options, and avoid the trap of judging decisions by their results. |
| 9 | [Power Laws and the Chain Law](chapters/09-power-laws-and-the-chain-law.md) | Outcomes are usually dominated by a few items (power law), while processes are limited by their weakest step (chain law). |
| 10 | [Local vs Global Maxima](chapters/10-local-vs-global-maxima.md) | Why steady improvement can trap you on a small hill, how to spot it, and how to step down safely. |
| 11 | [Attentional Residue](chapters/11-attentional-residue.md) | When you switch tasks, part of your attention stays behind. How to reduce the cost with resume notes and a limit on open tasks. |
| 12 | [Akrasia: Knowing and Not Doing](chapters/12-akrasia.md) | Why knowing the right action is not enough, and how small, triggered actions close the gap. |
| 13 | [Map vs Territory](chapters/13-map-vs-territory.md) | Every belief, metric and summary is a simplified map. When map and reality disagree, reality wins. |
| 14 | [Ulysses Contracts](chapters/14-ulysses-contracts.md) | Make a commitment while you are clear-headed that removes your future tempted self's options. |
| 15 | [Opportunity Cost](chapters/15-opportunity-cost.md) | The true cost of a choice is the best alternative you gave up, not the price you paid. |
| 16 | [Incentives and Goodhart's Law](chapters/16-incentives-and-goodharts-law.md) | Incentives predict behavior better than stated values, and any measure that becomes a target stops being a good measure. |
| 17 | [Chesterton's Fence](chapters/17-chestertons-fence.md) | Understand why a rule or process exists before you remove it. |
| 18 | [Bayes in Natural Frequencies](chapters/18-bayes-in-natural-frequencies.md) | Start with a prior, ask how likely the evidence is if you are right versus wrong, and update in small steps. |
| 19 | [Fermi Approximations](chapters/19-fermi-approximations.md) | Decompose a problem, estimate each part roughly, and multiply. Errors tend to cancel. |
| 20 | [Hourly Rate and the Offload Rule](chapters/20-hourly-rate-and-the-offload-rule.md) | Price your own time, then decide what to delegate or automate by comparing it with supervision cost. |
| 21 | [Planning Fallacy and the Multiplier](chapters/21-planning-fallacy.md) | Estimates are best cases. Use the outside view and a multiplier to get a realistic number. |
| 22 | [Explore vs Exploit](chapters/22-explore-vs-exploit.md) | When to try new options and when to stick with what works, depending on your time horizon and returns. |
| 23 | [TAPs: Trigger-Action Plans](chapters/23-taps-trigger-action-plans.md) | If-then plans that close the gap between knowing and doing, with advice on choosing triggers and installing them. |
| 24 | [Noticing: Confusion, the Flinch, and the Should](chapters/24-noticing.md) | Three mental signals that show where your model of the world is wrong, and a five-second response to each. |
| 25 | [Pre-mortems](chapters/25-pre-mortems.md) | Imagine the project has already failed and explain why. Stories surface more specific risks than asking what might go wrong. |
| 26 | [Resolve Cycles: The Five-Minute Timer](chapters/26-resolve-cycles.md) | Set a five-minute timer and actually attempt the task. Then plan the next steps, then do them. |
| 27 | [Using AI Well: Sycophancy, Red-Teaming and Owning Decisions](chapters/27-using-ai-well.md) | How to avoid the two biggest traps of AI assistance: being flattered by it, and handing it your decisions. |
| 28 | [Closing: A Summary and a Way to Keep Going](chapters/28-closing.md) | A recap of every chapter, the compounding effect of better decisions, and how to keep applying the ideas next to AI. |

## Repository layout

```
chapters/   one Markdown file per chapter, with front matter (title, description, course, order, section, tags, draft)
assets/images/   diagrams and charts used by the chapters (fig-01.png to fig-38.png)
```

Image links are relative (`../assets/images/...`), so the files render on GitHub and in static-site generators that read Markdown from this folder.

## Credits and disclaimer

- These notes are rewritten study notes based on the YouTube video course **"How to Think Clearly: Full Course (5 Hours)"**. The explanations, examples, and AI-perspective sections are written for this repository. All credit for the original ideas and structure goes to the course author. Please watch the original course.
- Studies and sources cited in the text are linked where a link was available. Check the originals before relying on any figure.
- **Not medical advice.** The health percentages in chapters 6 and 7 are the original author's rough estimates, not clinical guarantees. Talk to a doctor before changing sleep, diet, supplements, or exercise.