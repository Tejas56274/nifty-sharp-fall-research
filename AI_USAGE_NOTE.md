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

I chose the core research framing: defining a "sharp fall" as a single‑day percentage
drop, using the next day’s close as the entry point, and presenting results as both
raw numbers and a separate, clearly labeled interpretation. I also decided to keep the
tool a single static HTML file with no external dependencies, focusing on the
research workflow rather than infrastructure. Finally, I set the default cost model
to a flat 0.10 bps round‑trip fee and selected a 10‑day holding period as a reasonable
baseline for illustration.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

The AI initially suggested pulling live NIFTY data via an API. I rejected that
because the assignment permits simulated data and a live feed would add unnecessary
complexity, external dependencies, and potential licensing issues. I also trimmed a
suggested multi‑page UI in favor of a single‑page static app to keep the prototype
lightweight and focused on the ASK→CLARIFY→DEFINE→TEST→LEARN loop.

## 5. What part of the solution am I most proud of?

I am most proud of making every assumption visible and editable before the experiment
runs. The Clarify step surfaces what the user said, what I assumed, and what the
system would ask, preventing hidden decisions. Additionally, separating "what the
data shows" from "what the system concludes" forces a clear distinction between
empirical results and interpretive commentary, which aligns with good scientific
practice.
