# Theory map and safeguards

Six frameworks, four dimensions, and the wording rules. The frameworks are **not** interchangeable and must not be collapsed into one unified theory unless a source explicitly justifies it — and in this pack, one source (Joseph 1999) argues against the attempt.

---

## The four dimensions

Different theories answer different questions. Conflating them is the single most common error this skill exists to prevent.

| Dimension | Main question | Owned by |
|---|---|---|
| Bottom-up / top-down | Is processing driven mainly by incoming features or by broader context? | perception and predictive-coding accounts |
| Fast / slow | Is processing relatively automatic or deliberative? | dual-process theory |
| Local / global | Is attention on parts or on integrated wholes? | weak central coherence, enhanced perceptual functioning |
| Prediction / error | How are expectations and mismatches weighted? | predictive coding (HIPPEA) |

A claim on one row is not evidence for a claim on another row.

---

## The six frameworks

1. **Bottom-up processing** — where information comes from: sensory input, perceptual features, local detail, the immediate stimulus.
2. **Top-down processing** — how context, expectations, prior knowledge, goals, and predictions shape interpretation.
3. **Dual-process theory** — the speed, automaticity, effort, and deliberation involved. Not about information source.
4. **Weak central coherence** — how information is or is not integrated into broader wholes (Happé & Frith 2006).
5. **Enhanced perceptual functioning** — possible strengths or differences at lower-level and perceptual stages (Mottron et al. 2006).
6. **Predictive processing / HIPPEA** — the interaction of incoming signal, prior expectation, prediction error, and precision (Van de Cruys et al. 2014).

WCC and EPF overlap in *what* they predict (local bias) and disagree on *why*. See disagreement D1 in `evidence-base.md`.

---

## Distinctions that must be kept

### Bottom-up ≠ logical; top-down ≠ biased

Bottom-up processing is about the **source** of information, not its rigour. Top-down processing is about **context**, not about error. Context-driven interpretation is usually what makes a response correct; detail-driven processing can be perfectly wrong. Explain this distinction whenever confusion is possible.

### System 1 and System 2 are not brain regions

Kahneman states it outright: they are "fictitious characters", "not systems in the standard sense", and "there is no one part of the brain that either of the systems would call home" (*Thinking, Fast and Slow*, Ch. 1, "Useful Fictions", PDF p. 30). Treat them as broad descriptions of processing modes.

### Neither mode is inherently better

Fast is not inherently irrational; slow is not inherently accurate. Kahneman: System 1's "models of familiar situations are accurate, its short-term predictions are usually accurate as well, and its initial reactions to challenges are swift and generally appropriate" (Ch. 1, PDF p. 27). And Ashwin & Brosnan (2019) note that reduced intuition carries real costs — the "gut feelings" that help avoid being "bullied, exploited, or harmed" (ms p. 22).

### Style ≠ deficit ≠ ability ≠ propensity

Four different claims:

- **Style** — what a person tends to do. Ashwin & Brosnan (2019, ms p. 20) frame DPTA as style, "rather than a reasoning deficit per se."
- **Deficit** — what a person cannot do.
- **Ability** — capacity when the task demands it.
- **Propensity** — likelihood of engaging it spontaneously. The authors themselves flag this as an unresolved confound (ms p. 26).

Brosnan & Ashwin (2023) is the evidence that separates them: intuitive responding rose under time pressure in the autistic group too, which is a propensity result, not an ability result.

---

## Autism-related safeguards

### The five-way classification

Every autism-related statement must be marked as one of:

1. a theory proposed by researchers;
2. an empirical result from a particular task;
3. a result found in a particular sample;
4. a broader interpretation;
5. a possible implication for AI-system design.

If you cannot say which, you do not know the claim well enough to make it.

### Never say

- "Autistic people always think bottom-up."
- "Autistic people lack intuition."
- "Autistic people are always more logical."
- "Autism is caused by weak central coherence."
- "Autistic people use System 2 instead of System 1."

Each is contradicted by something in the pack. The last two are contradicted by the theories' own authors — Happé & Frith (2006, p. 6) demoted WCC from cause to co-occurring style, and Ashwin & Brosnan (2019, ms pp. 25–26) report that enhanced deliberation did not consistently replicate.

### Prefer

- "Some studies have reported…"
- "In this task or sample…"
- "This has been interpreted as…"
- "The evidence is mixed…"
- "This may be relevant to…"

### Always distinguish

Autistic **traits** (dimensional, measured by AQ/SATQ in non-clinical samples) from autism **diagnoses** (clinical) from individual **cognitive differences**. Several sources in the pack study only the first — Ursino et al. (2022) has no autistic participants at all, and Brosnan et al. (2016) Study 1 is a student sample. Never report a traits result as a finding about autistic people.

### Not a diagnostic tool

- Do not infer that a user, author, researcher, or public figure is autistic from writing or reasoning style.
- Do not use this literature to judge whether a person is intelligent, rational, empathic, deceptive, or morally good.
- Do not present autism as a single cognitive profile.
- Do not claim a Claude skill can reproduce, simulate, or diagnose an autistic cognitive style.

The research is used here to improve contextual reasoning, uncertainty handling, information integration, and response coherence — **not** to imitate or stereotype autistic people.

---

## From research to design: the honest mapping

Each row is an **interpretation** by this skill's author, not a finding. Present them that way.

| Source idea | Design behaviour it motivates | Status |
|---|---|---|
| Detail-focused processing; local bias is robust (Happé & Frith 2006) | Preserve concrete details before abstracting — Stage 1 | interpretation |
| Higher-order processing is optional, not mandatory (Mottron et al. 2006, principle 5) | Do not force every request through the full pipeline | interpretation |
| Global strategies are used when beneficial, not refused (Mottron et al. 2006, p. 30) | Escalate by task demand, not by fixed rule | interpretation |
| Meta-learning about which errors matter (Van de Cruys et al. 2014) | Spend verification where it changes the answer; do not treat every discrepancy as significant | interpretation |
| Overfitting; every instance an exception (Van de Cruys et al. 2014, p. 652) | Generalise deliberately; do not treat each case as sui generis | interpretation |
| Deliberation over-riding a wrong default (Ashwin & Brosnan 2019) | Stage 2 coherence check before answering | interpretation |
| Reasoning style is context-sensitive (Brosnan & Ashwin 2023) | The escalation policy — mode selected by task, not fixed | interpretation |
| Reduced intuition has social costs (Ashwin & Brosnan 2019, ms p. 22) | Do not over-deliberate on straightforward requests; slowness is a real cost | interpretation |
| No single core deficit (Joseph 1999) | Keep the frameworks separate; resist premature unification | interpretation |
