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

I chose the core research framing and the concrete defaults that drive the prototype:
* Defined a "sharp fall" as a single‑day close‑to‑close decline (default ≤ ‑2 %).
* Selected entry at the **next** trading day's close to avoid look‑ahead bias.
* Fixed a flat round‑trip transaction cost of 0.10 % as a simple illustrative assumption.
* Decided to keep the entire application as a single static HTML file with vanilla
  JavaScript, avoiding any build tools or external libraries.
* Designed the UI to expose every assumption before the experiment runs and to
  separate raw results from the system's interpretation, making the reasoning
  transparent.

## 4. Did I reject or modify any AI‑generated suggestions? Why? `[YOUR INPUT]`

The AI suggested adding a live NIFTY data feed, integrating a charting library, and
building a multi‑page React front‑end. I rejected those ideas because:
* A live data feed would require API keys and introduce external dependencies, which
  conflicts with the project's goal of being a self‑contained, reproducible prototype.
* Introducing a charting library or a framework would add build complexity, increase the
  attack surface, and distract from the core research‑workflow demonstration.
* Keeping the codebase minimal ensures the reviewer can run the prototype instantly
  without installation steps, aligning with the assignment’s emphasis on reasoning
  rather than infrastructure.

## 5. What part of the solution am I most proud of? `[YOUR INPUT]`

I am most proud of the **transparent assumption handling**: the Clarify step makes every
implicit decision visible and editable before any back‑test runs. Coupled with the
explicit split between "what the data shows" and "what the system concludes," this
design forces users to confront uncertainty and prevents the illusion that the tool
has produced a definitive trading rule.
