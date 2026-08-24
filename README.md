# coherent-engineering

A Claude Code skill built from twelve research papers plus Kahneman's *Thinking, Fast and Slow*.

**Core principle:** capture details bottom-up, interpret them through context, verify them deliberately, respond with a concise integrated answer — using the lightest process that reliably works.

The skill is coding-first and generalist-capable. It also carries a cited evidence base for questions about bottom-up/top-down processing, weak central coherence, enhanced perceptual functioning, predictive coding, and dual-process theory.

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
