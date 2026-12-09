# AI Usage Note

> This is a draft. A few sections are marked `[YOUR INPUT]` — please fill those in
> honestly before submitting, since only you know which decisions were really yours.
> Everything else reflects how the assistant was actually used in this session.

## 1. Which AI tools did I use?

Claude (Anthropic), used conversationally throughout — for thinking through the
problem, drafting the Thinking Note, designing and writing the prototype, and drafting
this documentation.

## 2. What did I use it for?

- Structuring the ambiguous question into the "what was said / what was assumed / what
  to ask" framework used throughout the Thinking Note and the Clarify screen.
- Designing the experiment specification (condition, entry, exit, holding period, costs)
  and the list of ways it could go wrong (look-ahead bias, overlapping samples,
  overfitting, cost underestimation).
- Writing the prototype itself: the seeded mock-data generator, the forward-return /
  baseline computation, the canvas charts, and the UI.
- Drafting this README and Thinking Note as a starting structure.

## 3. Which important decisions did I make myself?

I chose the core research framing: defining a “sharp fall” as a single‑day
close‑to‑close decline, using the next day’s close as the entry point, and presenting
the result as separate “what the data shows” and “what the system concludes” sections.
I also decided to keep the implementation a single static HTML file with no build
step, to focus on the workflow rather than infrastructure, and to use a flat
round‑trip cost assumption for simplicity.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

I rejected the suggestion to pull live NIFTY data because the assignment permits
simulated data and using a live feed would add external dependencies, API keys, and
non‑reproducible results. I also trimmed down the UI to the essential controls
instead of adding a full dashboard, because the goal is to demonstrate the research
loop, not to build a production‑grade trading platform.

## 5. What part of the solution am I most proud of?

I am most proud of making every assumption visible to the user before the experiment
runs. The Clarify step surfaces what was said, what was assumed, and what still needs
to be asked, and the Learn step clearly separates raw numbers from the system’s
interpretation, reducing the risk of mistaking a back‑test result for a proven fact.
