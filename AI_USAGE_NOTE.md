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

I chose the core research framing: exposing every assumption to the user instead of
hard‑coding them, defining a "sharp fall" as a single‑day percentage drop, and using the
next‑day close as the entry point to avoid look‑ahead bias. I also decided on the static
HTML implementation (no framework) to keep the prototype lightweight and focused on
the ASK→CLARIFY→DEFINE→TEST→LEARN workflow. Finally, I separated the raw data results
from the system’s interpretation so that users can see the distinction between evidence
and opinion.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

The AI initially suggested pulling live NIFTY data via an external API. I rejected that
because the assignment permits simulated data, and using a live feed would add
dependencies, require API keys, and make the prototype harder to run reproducibly. I
also trimmed a suggestion to add a full‑blown charting library; I kept the hand‑rolled
canvas code to stay within the "no dependencies" constraint and to keep the project
simple enough for quick review.

## 5. What part of the solution am I most proud of?

I am most proud of the transparent assumption handling. The Clarify step makes every
implicit decision visible and editable before the experiment runs, and the Learn step
clearly labels the interpretation as a hypothesis rather than a fact. This design
forces the user to confront uncertainty and prevents the tool from silently presenting
over‑confident conclusions.
