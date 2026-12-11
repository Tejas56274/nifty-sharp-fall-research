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

I chose the core research framing and the concrete defaults that drive the prototype.
Specifically, I defined a “sharp fall” as a single‑day close‑to‑close decline (default
‑2 %), selected the next‑day close as the entry point to avoid look‑ahead bias, and set a
flat round‑trip cost of 10 bps as a simple illustrative assumption. I also decided that
the UI should expose every assumption for the user to edit before running the experiment
and that the results page should clearly separate the raw data (“what the data shows”)
from an interpretation (“what the system concludes”). These choices shape the
behaviour of the tool and were made without AI prompting.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

The AI initially suggested pulling live NIFTY data via an external API. I rejected that
proposal because the assignment explicitly allows simulated data and because a live feed
would introduce external dependencies, licensing concerns, and reproducibility issues.
I also trimmed a suggestion to add a full‑blown sensitivity‑scan heatmap; while valuable,
it would considerably increase the size and complexity of the prototype, which is
intended to stay lightweight and focused on the research workflow. Those changes keep the
project small, self‑contained, and easy to run anywhere.

## 5. What part of the solution am I most proud of?

I am most proud of making every hidden assumption visible to the user. The Clarify step
lists what the user said, what I assumed, and what the system should ask, ensuring that
no decision is silently baked into the experiment. Additionally, the explicit split
between “what the data shows” and “what the system concludes” forces a clear distinction
between evidence and interpretation, which is essential for responsible research.

## 5. What part of the solution am I most proud of? `[YOUR INPUT]`

I am most proud of making the assumptions visible instead of hiding them behind a single “buy after a fall” result. The Clarify step shows what was said, what was assumed, and what should be asked before the experiment is run. I especially like the separation between “what the data shows” and “what the system concludes”: it makes it harder to confuse a simulated backtest result with a proven market fact.
