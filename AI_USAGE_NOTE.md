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
drop, using the next day’s close as the entry point to avoid look‑ahead bias, and
presenting results as separate "what the data shows" and "what the system concludes"
sections. I also decided to keep the implementation a single static HTML file with
vanilla JavaScript to focus on the workflow rather than on build tooling or backend
infrastructure. Finally, I set the default flat round‑trip cost at 0.10 % and a
10‑day holding period as reasonable, editable defaults.

## 4. Did I reject or modify any AI‑generated suggestions? Why?

The AI initially suggested pulling live NIFTY data via an external API. I rejected that
because the assignment permits simulated data and a live feed would introduce
network, licensing, and reproducibility concerns that distract from the research
workflow focus. I also trimmed a proposed UI that used a heavy charting library; the
lighter canvas‑based implementation better matches the "no dependencies" constraint
and keeps the prototype easy to run anywhere.

## 5. What part of the solution am I most proud of?

I am most proud of making every assumption visible and editable before the experiment
runs. The Clarify step surfaces what the user said, what I assumed, and the questions
I would ask a real user, preventing hidden bias. Additionally, the explicit split
between raw data results and a labeled interpretation forces the user to treat the
conclusion as a hypothesis, not a fact, which aligns with good scientific practice.
