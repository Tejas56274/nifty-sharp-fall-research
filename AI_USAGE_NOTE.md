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

I chose the core research workflow and the concrete definitions that drive the prototype:
* Defined a "sharp fall" as a single‑day close‑to‑close decline (default ≤ ‑2 %).
* Decided to enter on the **next** trading day’s close to avoid look‑ahead bias.
* Selected a flat round‑trip cost of 0.10 % as a simple illustrative assumption.
* Kept the entire implementation in a single static HTML file with vanilla JavaScript
  to focus on the research process rather than infrastructure.
* Determined that the results screen should separate the raw data outcome from the
  system’s interpretation, making the distinction explicit for the user.

## 4. Did I reject or modify any AI‑generated suggestions? Why? `[YOUR INPUT]`

Yes. The AI initially suggested pulling live NIFTY data via an external API and adding a
charting library. I rejected those ideas because they would introduce external
dependencies, require API keys, and shift the focus away from the intended research‑
workflow demonstration. I also trimmed down a more elaborate UI proposal that used a
framework; the simpler static‑file approach better matches the assignment’s constraints
and keeps the prototype easy to run anywhere.

## 5. What part of the solution am I most proud of? `[YOUR INPUT]`

I’m most proud of making every assumption visible and editable before the experiment
runs. The Clarify step surfaces what the user said, what I assumed, and the questions
that need answering, preventing hidden biases. Additionally, the clear split between
"what the data shows" and "what the system concludes" helps users understand the
limitations of a simulated back‑test.
