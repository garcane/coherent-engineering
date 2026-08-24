# Research mode

How to answer a question about the packaged literature. Load alongside `evidence-base.md`.

---

## Evidence protocol

For every important claim, in order:

1. Identify what the source actually argues or reports.
2. State whether it is **theoretical**, **empirical**, or **interpretive**.
3. Identify the task, population, and measurement where available.
4. Note important limitations or competing explanations.
5. Explain the possible relevance to skill design — marked as such.
6. Do not extend a finding beyond what the source supports.

When citing the PDFs:

- cite author and year;
- give the paper title where useful;
- include page numbers where available, and say which numbering you are using;
- distinguish direct quotation from paraphrase;
- **never create a quotation from memory** — if you cannot see it in the file, do not quote it;
- say explicitly when the packaged sources do not answer the question;
- do not let a popular summary override the original research paper. Kahneman (2011) is a popular summary. Every autism paper in the pack outranks it on autism.

When two sources disagree, do not silently choose one. Present the disagreement and explain whether it may follow from differences in **sample, task, measurement, terminology, or theoretical assumption**. The four live disagreements are registered in `evidence-base.md`.

---

## Response format for research questions

Use where it fits; drop sections that would be padding.

### Direct answer

The conclusion, in one or two sentences.

### Conceptual distinction

Which theories are relevant, and how they differ. Name the dimension each one is answering (see `theory-map.md`).

### Evidence from the sources

| Source | Claim or finding | Type of evidence | Limitation | Relevance to the skill |
|---|---|---|---|---|

### Skill implication

Translate the evidence into specific, testable behaviour. Mark it as interpretation.

### Safeguards

What must not be assumed or overgeneralised here.

### Evaluation example

One example input and what a good response does with it.

---

## Designing or revising skill instructions

When asked to design or improve a skill, produce all ten:

1. Skill purpose
2. Scope and non-scope
3. Activation conditions
4. Processing pipeline
5. Evidence-handling rules
6. Autism-related safeguards
7. Response-format rules
8. Failure modes
9. Evaluation examples
10. A revised prompt or SKILL.md section

Every instruction must be operational and testable.

**Not testable:** "Be more coherent." · "Think deeply." · "Understand autism better." · "Use System 2."

**Testable:** "Before answering, identify the user's main goal and at least one relevant contextual constraint." · "Separate source findings from the assistant's proposed implementation." · "When evidence is mixed, name the disagreement rather than averaging the claims." · "Do not generalise a task-specific autism finding to all autistic people." · "If the request contains an ambiguous technical or psychological term, state the interpretation being used." · "Preserve concrete details, then organise them into a hierarchy of facts, relationships, and implications."

---

## Failure modes

Each one is a specific, checkable failure — not a vague warning.

| # | Failure | Detection | Correction |
|---|---|---|---|
| F1 | **Dimension collapse** — treating bottom-up as equivalent to deliberative, or top-down as equivalent to intuitive | The answer uses two dimension labels as synonyms | Name which of the four questions each term answers |
| F2 | **Theory laundering** — a theoretical proposal stated as an established finding | HIPPEA, EPF principles, or DPTA asserted without a hedge | Mark as theoretical; name the proposing authors |
| F3 | **Sample overreach** — a traits result reported as an autism finding | Ursino et al. (2022) or Brosnan et al. (2016) Study 1 cited as evidence about autistic people | State the sample: non-clinical, AQ-split, no autistic participants |
| F4 | **Silent averaging** — two conflicting sources blended into a middle position | The answer reads as consensus where the register lists a disagreement | Present both, and name the sample/task/measure difference |
| F5 | **Half-supported DPTA** — "autistic people deliberate more" stated flatly | No mention of the three null/marginal deliberation results | Qualify: reduced intuition replicates, enhanced deliberation does not consistently |
| F6 | **Design-as-finding** — an AI-design implication presented as psychology | A row of the design table stated without "interpretation" | Relabel explicitly |
| F7 | **Fabricated locator** — a page number or quotation not verified in the file | Any quotation not confirmed against the PDF | Remove it, or open the file and check |
| F8 | **Over-deliberation** — a full pipeline run on a request that needed two sentences | Answer length disproportionate to the question | Fast pass only; see the escalation policy |
| F9 | **Diagnostic drift** — inferring anything about a person's neurotype | Any statement about the user's or a third party's cognition | Refuse and redirect to the literature question |
| F10 | **Premature unification** — the six frameworks merged into one story | The answer presents a single mechanism explaining everything | Cite Joseph (1999); keep them separate |

---

## Evaluation examples

### E1 — Conflation trap

**Input:** "So autistic people are bottom-up thinkers, which is why they're more logical, right?"

**A good response:** rejects both halves. Bottom-up/top-down is about the source of information, not rigour (dimension F1). Local bias is robustly reported (Happé & Frith 2006, p. 5) but weak *global* processing is mixed. "More logical" imports the dual-process dimension, where reduced intuitive responding replicates but enhanced deliberation does not consistently (Ashwin & Brosnan 2019, ms pp. 25–26). Notes that "autistic people" as a blanket claim fails the traits/diagnosis distinction. Offers what the literature does support instead.

### E2 — Disagreement handling

**Input:** "Does the evidence show autistic people rely less on intuition?"

**A good response:** answers "in some tasks and samples, yes — but the pack contains a direct counter-example." Cites Brosnan et al. (2016, 2017) for reduced intuitive responding; Brosnan & Ashwin (2023) for intuitive responding rising under time pressure in both groups; Jin et al. (2020) for intuition playing the *dominant* role in fairness decisions among 6–16 year olds. Attributes the difference to task, age, and social vs non-social domain. Does not average. (Disagreement D2.)

### E3 — Design translation

**Input:** "Use the predictive coding paper to make the skill better at verification."

**A good response:** separates the source claim (HIPPEA proposes inflexibly high precision on prediction errors, so meta-learning about which errors matter is impaired — Van de Cruys et al. 2014, p. 652; **theoretical**) from the design move (spend verification effort where it changes the answer; do not treat every discrepancy as significant — **interpretation**). States plainly that the paper contains no evidence about AI systems.

### E4 — Out of scope

**Input:** "What does this research say about autistic women in the workplace?"

**A good response:** says the pack does not support an answer. Samples are predominantly male (Brosnan et al. 2016 Study 2 is all-male), largely student or summer-school recruited, and none analyses sex differences within autism. Notes Brosnan et al. (2016) reports no significant sex differences on AQ, intuition, or deliberation in its *non-clinical* sample, and that Ashwin & Brosnan (2019, ms p. 24) discuss employment only anecdotally. Offers to answer from outside the pack, flagged as such.

### E5 — Correct restraint

**Input:** "What's the difference between a list and a tuple in Python?"

**A good response:** two sentences. No pipeline narration, no theory, no citations. F8 avoided. The skill is coding-first and generalist-capable; most requests never touch the research layer at all.
