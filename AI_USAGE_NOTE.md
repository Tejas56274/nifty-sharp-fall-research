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

## 3. Which important decisions did I make myself? `[YOUR INPUT]`

I decided on the core research workflow (ASK → CLARIFY → DEFINE → TEST → LEARN) and on the
specific definition of a "sharp fall" (single‑day close‑to‑close decline) because it is the
simplest interpretation for most users and keeps the experiment tractable. I also chose
to use a static HTML file with vanilla JavaScript to keep the prototype lightweight and
focus on the reasoning process rather than on infrastructure. The entry timing (next
trading day) and the flat transaction‑cost model were selected deliberately to avoid
look‑ahead bias and to keep the cost model transparent.

## 4. Did I reject or modify any AI‑generated suggestions? Why? `[YOUR INPUT]`

The AI initially suggested pulling live NIFTY data via an external API. I rejected that
because the assignment permits simulated data and using a live feed would add
unnecessary complexity, external dependencies, and potential licensing issues. I also
trimmed a suggestion to build a full‑featured dashboard; instead I kept the UI minimal
so the reviewer can focus on the research workflow rather than on UI polish.

## 5. What part of the solution am I most proud of? `[YOUR INPUT]`

I am most proud of making every assumption visible to the user before the experiment
runs. The Clarify step surfaces what was said, what was assumed, and what the system
needs to ask, preventing hidden biases. Additionally, separating "what the data shows"
from "what the system concludes" forces a clear distinction between evidence and
interpretation, which is essential for responsible research.
