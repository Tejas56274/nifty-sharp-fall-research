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

I chose the core research workflow and the concrete definitions that drive the
prototype. Specifically, I defined a "sharp fall" as a single‑day close‑to‑close drop
of at least the configurable threshold (default –2 %), selected the next‑day close as
the entry point to avoid look‑ahead bias, and set a flat round‑trip cost of 10 bps as a
simple, visible assumption. I also decided to keep the entire application as a single
static HTML file with vanilla JavaScript to focus on the reasoning workflow rather than
infrastructure, and to separate the raw data results from the system’s interpretation
so users can see the distinction clearly.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

Yes. The AI initially suggested pulling live NIFTY data via an external API and
building a more complex UI with a framework. I rejected those ideas because they would
introduce external dependencies, require API keys, and shift the focus away from the
research‑question workflow that the assignment emphasizes. I also trimmed a suggested
feature set that included a full dashboard and persistence layer; while useful in a
real product, they would add unnecessary complexity for this prototype and distract
from the core learning objectives.

## 5. What part of the solution am I most proud of?

I am most proud of making every assumption explicit and editable before the experiment
runs. The Clarify step surfaces what the user said, what I assumed, and the follow‑up
questions that need answering. Additionally, the clear split between "what the data
shows" and "what the system concludes" forces a transparent interpretation step, which
helps prevent users from mistaking a back‑test result for a proven market fact.
