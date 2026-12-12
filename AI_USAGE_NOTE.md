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
  and the list of ways it could go wrong (look‑ahead bias, overlapping samples,
  overfitting, cost underestimation).
- Writing the prototype itself: the seeded mock‑data generator, the forward‑return /
  baseline computation, the canvas charts, and the UI.
- Drafting this README and Thinking Note as a starting structure.

## 3. Which important decisions did I make myself? `[YOUR INPUT]`

I chose the core research framing and the concrete defaults that drive the prototype.
Specifically, I decided that a "sharp fall" would be defined as a single‑day
close‑to‑close decline of at least the configurable threshold (default ‑2 %). I also
selected the next‑day close as the entry point to avoid look‑ahead bias, and I set a
flat round‑trip cost of 10 bps as a simple illustrative assumption. The overall UI
layout, the separation of "what the data shows" from "what the system concludes",
and the decision to keep the entire application in a single static HTML file were
all made by me to keep the focus on the research workflow rather than on infrastructure.

## 4. Did I reject or modify any AI‑generated suggestions? Why? `[YOUR INPUT]`

The AI initially suggested pulling live NIFTY data via an external API. I rejected
that because the assignment explicitly permits simulated data and because a live feed
would introduce external dependencies, licensing concerns, and reproducibility issues.
I also trimmed a suggestion to add a full‑featured charting library; while nice, it
would add unnecessary weight to a prototype whose purpose is to illustrate the
ASK→CLARIFY→DEFINE→TEST→LEARN loop. Keeping the implementation minimal makes the code
easier to audit and the result easier to understand.

## 5. What part of the solution am I most proud of? `[YOUR INPUT]`

I am most proud of the explicit handling of assumptions. The Clarify step surfaces
every assumption—threshold, holding period, entry timing, costs—as editable controls
before any back‑test runs. Additionally, the Learn screen deliberately separates the raw
numerical outcome from a human‑readable interpretation, labeling the latter as an
interpretation rather than a fact. This design forces the user to confront uncertainty
and prevents the illusion of a definitive answer, which aligns with the goal of a
transparent, research‑oriented tool.
