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

I chose the definition of a “sharp fall” as a single‑day percentage drop (default –2 %),
selected the next‑day close as the entry point to avoid look‑ahead bias, and set a flat
round‑trip cost of 0.10 % as a simple illustrative assumption. I also decided to keep
the entire application as a single static HTML file with vanilla JavaScript to focus
on the research workflow rather than on infrastructure or external dependencies.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

The AI initially suggested pulling live NIFTY data via an external API. I rejected
that because the assignment permits simulated data and using a live feed would add
complexity, require API keys, and make the prototype less reproducible. I also trimmed
some UI embellishments the model proposed (e.g., a full‑screen modal) to keep the
interface lightweight and easy to run locally.

## 5. What part of the solution am I most proud of?

I am most proud of making every assumption visible to the user before the experiment
runs. The Clarify step surfaces what was said, what was assumed, and what still needs
to be asked, and the Learn step separates raw results from the system’s interpretation.
This explicit transparency helps prevent hidden biases and makes the reasoning process
clear.