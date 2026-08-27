# coherent-engineering

A Claude Code skill built from twelve research papers plus Kahneman's *Thinking, Fast and Slow*.

**Core principle:** capture details bottom-up, interpret them through context, verify them deliberately, respond with a concise integrated answer — using the lightest process that reliably works.

The skill is coding-first and generalist-capable. It also carries a cited evidence base for questions about bottom-up/top-down processing, weak central coherence, enhanced perceptual functioning, predictive coding, and dual-process theory.

## How it works in practice

Every request goes through extraction and routing. The **escalation gate** is where the
design earns its keep: most requests leave on the fast path, and only the ones that
warrant it pay for the slow pass.

```mermaid
flowchart TD
    REQ["User request"] --> S1["Stage 1 — Rapid extraction<br/>goal · entities · constraints<br/>concrete details · ambiguities · response type"]
    S1 --> ROUTE{"Domain routing<br/>9 modes"}

    ROUTE -->|"CODING · DATA · WRITING<br/>PLANNING · EXPLANATION"| GATE
    ROUTE -->|"question about the<br/>packaged literature"| LOAD["Load evidence-base.md<br/>+ research-mode.md"]
    ROUTE -->|"ambiguous AND it<br/>changes the answer"| ASK["Ask one clarifying question"]
    ASK --> GATE

    LOAD --> PROTO["Evidence protocol<br/>what the source argues → evidence type<br/>→ task, population, measure → limitations<br/>→ design relevance, marked as such"]
    PROTO --> DIS{"Sources<br/>disagree?"}
    DIS -->|"yes"| NAME["Name the disagreement<br/>attribute to sample, task, measure,<br/>terms or assumptions — never average"]
    DIS -->|"no"| S3
    NAME --> S3

    GATE{"Escalation gate<br/>complex · ambiguous · consequential<br/>research-heavy · technically risky?"}
    GATE -->|"no — routine"| FAST["Fast pass<br/>answer directly"]
    GATE -->|"yes"| S2["Stage 2 — Coherence check, internal<br/>broader context · over-focused on one detail?<br/>rival readings? · fact vs assumption?<br/>theories conflated? · strength of evidence?"]

    S2 --> BU["In CODING mode<br/>bottom-up = files, errors, tests, runtime<br/>top-down = requirements, architecture, purpose"]
    BU --> S3["Stage 3 — Evidence and uncertainty<br/>label each load-bearing claim: supported ·<br/>qualified · theoretical · interpretation ·<br/>design implication · unresolved"]

    S3 --> S4["Stage 4 — Integration<br/>preserve details → reconnect to context<br/>→ separate evidence from interpretation<br/>→ state uncertainty"]
    S4 --> S5["Stage 5 — Response<br/>direct answer first, then only<br/>what makes it useful"]
    FAST --> S5

    S5 --> QC{"Final quality check<br/>8 items, see SKILL.md"}
    QC -->|"a check fails"| S2
    QC -->|"all pass"| OUT["Send"]

    SAFE["Safeguards — always on<br/>no diagnosis or neurotype inference<br/>no dimension conflation<br/>no fabricated quote, page or finding<br/>no task-specific finding generalised"]
    SAFE -.->|"constrains every stage"| S5

    classDef gate fill:#fff3cd,stroke:#b8860b,stroke-width:2px,color:#000
    classDef guard fill:#f8d7da,stroke:#b02a37,stroke-width:2px,color:#000
    classDef fast fill:#d1e7dd,stroke:#0f5132,color:#000
    classDef res fill:#cfe2ff,stroke:#084298,color:#000
    class ROUTE,GATE,DIS,QC gate
    class SAFE guard
    class FAST fast
    class LOAD,PROTO,NAME res
```

### What loads when

| Request looks like | Path taken | Files loaded |
|---|---|---|
| "Difference between a list and a tuple?" | Stage 1 → fast pass → send | `SKILL.md` only |
| "Refactor this module and keep the tests green" | full pipeline, CODING mode | `SKILL.md` only |
| "Where do WCC and EPF actually disagree?" | research lane | `+ evidence-base.md`, `research-mode.md` |
| "Is bottom-up processing the same as System 2?" | research lane, conflation check | `+ theory-map.md` |
| "Use the predictive coding paper to improve verification" | research lane → design translation | all three references |

The point of the gate is that the first two rows never touch the research layer at all.
Over-deliberating on a simple request is a logged failure mode — `F8` in
[`references/research-mode.md`](references/research-mode.md) — not a virtue.

## Layout

```
SKILL.md                        pipeline, domain routing, hard rules, safeguards
BIBLIOGRAPHY.md                 APA 7 reference list for every source used
references/                     the skill's own on-demand guidance files
  evidence-base.md              per-source register + disagreement register
  theory-map.md                 four dimensions, six frameworks, wording rules
  research-mode.md              evidence protocol, failure modes, eval examples
source-library/                 the source PDFs — local only, not committed
  papers/                       the 12 journal articles and chapters
  books/                        Kahneman (2011)
```

Two folders here sound alike but are not: **`references/`** holds the skill's own
guidance files and is committed; **`source-library/`** holds the copyrighted PDFs
and is gitignored. `BIBLIOGRAPHY.md` carries the DOIs, so anyone cloning the repo
can obtain the sources themselves.

The repo root *is* the skill directory, so its name matters: it must stay
`coherent-engineering` to match the `name:` in the SKILL.md frontmatter.

## Install

Symlink or copy this folder into `~/.claude/skills/` (user-level) or `.claude/skills/`
in a project.

```bash
cp -r coherent-engineering ~/.claude/skills/
```

## Sources

Full APA 7 citations with DOIs are in [BIBLIOGRAPHY.md](BIBLIOGRAPHY.md).

| # | Source | Type |
|---|---|---|
| 1 | Kahneman (2011), *Thinking, Fast and Slow* | trade synthesis |
| 2 | Happé & Frith (2006), weak coherence account, JADD 36(1):5–25 | review + theory revision |
| 3 | Mottron et al. (2006), enhanced perceptual functioning, JADD 36(1):27–43 | theory + review |
| 4 | Mottron, Dawson & Soulières (2009), savant perception, Phil Trans R Soc B 364 | theory |
| 5 | Van de Cruys et al. (2014), predictive coding / HIPPEA, Psych Rev 121(4) | theory |
| 6 | Ashwin & Brosnan (2019), Dual Process Theory of Autism, CRC Press | theory + review |
| 7 | Brosnan, Lewton & Ashwin (2016), JADD | empirical |
| 8 | Brosnan, Ashwin & Lewton (2017), JADD | empirical |
| 9 | Brosnan & Ashwin (2023), Autism 27(5):1245–1255 | empirical |
| 10 | Ursino et al. (2022), EEG connectivity, Front Syst Neurosci 16 | empirical (non-clinical) |
| 11 | Jin et al. (2020), fair decision-making, BMC Psychiatry 20:152 | empirical |
| 12 | Joseph (1999), neuropsychological frameworks, Int Rev Psychiatry 11(4) | critical review |
| 13 | Baron-Cohen & Swettenham (1997), theory of mind, Handbook of Autism ch. 41 | review chapter |

## Scope

This skill is for explanation, research synthesis, and system design. It is **not** a diagnostic tool, and it does not claim to reproduce, simulate, or diagnose an autistic cognitive style. Every AI-design implication in it is an interpretation by the author, not a finding from the papers.
