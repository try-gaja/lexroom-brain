---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-25
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.75 | source: https://www.lexroom.ai/clienti · https://forbes.it/2026/03/03/l-avvocato-ai-e-realta/ · 05-projects/complete-your-brain/history.md -->

**How well a practice, a legal team or a firm fits Lexroom, from 0 to 100, read from the bar registers, LinkedIn and the job boards before anyone calls.** The weights are our reading of the customers Lexroom names, the split of its 7,000 active clients and the [[01-foundations/02-audience/01-icp/icp.md|ICP]], written on 2026-11-25 with no closed deal behind them, and they are re-derived after the first 50 closed deals, won and lost.

## The rows

Their customers is out: a practice's clients and a company's customers separate nothing among the accounts that pass the gate. Area of practice is row 2, named for what it reads. Every row is `[HYPOTHESIS]`, our weights read from the public customers.

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, at a bar association that signed an agreement with Lexroom, Como, Lecco, Belluno, Tivoli, Santa Maria Capua Vetere, Modena, Lanciano, Perugia, Catania or Taranto among them, **10** | Italy elsewhere, or Germany and Spain, which have their own modules, **5** | None: an account outside the five markets is killed by the gate |
| 2 | Area of practice | Civil law, "un po' l'85% del lavoro degli avvocati italiani", or an area with its own module: labour, company, tax, banking and insurance, privacy, family, criminal, **15** | An area the general sources reach without a module of its own, **8** | An area none of the sources covers, **0** |
| 3 | Size | One line per segment, below, **25** | **13** | **0** |
| 4 | The role that opens the door | One line per segment, below, **10** | **5** | **0** |
| 5 | The technographic tell | A public sign the account tried AI for legal work and wants the sources: a post or a talk by its lawyers on AI and the law, an AI policy or AI tools named in its job ads, a generic assistant given to the staff, **20** | Microsoft Word and a document storage Lexroom imports from, OneDrive, SharePoint or Google Drive, named in its job ads, **10** | None, **0** |
| 6 | Funding or momentum | A practice that added professionals or opened an office in the last twelve months, or a company with a round or a new legal hire in the last six, **10** | The same in the last twenty-four months, **5** | Flat, **0** |
| 7 | Hiring into the function | A trainee, an associate or a legal counsel sought, the reading Lexroom stands in for: "c'è il dramma anche di trovare il praticante", **10** | One legal role open, **5** | None, **0** |

**Size, per segment.**
- The lawyer who researches alone: 1 to 10 professionals, about 6,500 of the 7,000 active clients, **25**. No adjacent band: the segment is the band, and an eleventh professional moves the practice to Segment C.
- The legal team answering the whole company: a legal team of 2 to 10, the teams quoted on the site, seven at Nestlé Italia, **25**. A single counsel, **13**. No zero: a company with no lawyer is killed by the gate.
- The firm buying by committee: 11 to 100 professionals, the firms the trade press names, **25**. More than 100, where the firm-wide platforms sell, **13**.

**The role that opens the door, per segment.**
- The lawyer who researches alone: a lawyer of the practice who posts, writes or teaches about AI and the law, as the Cagliari lawyer who posted about Lexroom in 2025, **10**. The owner alone, **5**. No zero: the owner is always there.
- The legal team answering the whole company: a general counsel or head of legal who arrived in the last twelve months, the one who scouts the market, **10**. One in post for longer, **5**. No head of legal at the company, **0**.
- The firm buying by committee: a partner, an innovation or a knowledge management lead named in the last twelve months, or an associate who speaks about AI, as at Gitti and Partners, **10**. One in post for longer, **5**. None, **0**.

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The bar association in the lawyer's entry on the bar register, or the headquarters on the LinkedIn company page |
| Area of practice | The practice's site and the areas on its lawyers' LinkedIn profiles; for a company, the legal team's titles |
| Size | The team page of the practice's site, the LinkedIn headcount, the people with a legal title on the company's LinkedIn page |
| The role that opens the door | The LinkedIn profiles of the practice's lawyers or of the legal team, with their start dates |
| The technographic tell | The posts of the account's lawyers on LinkedIn, its job ads, the talks and articles under their names |
| Funding or momentum | The LinkedIn headcount over twelve months, a new office on the site, the press on a round |
| Hiring into the function | Job boards and LinkedIn jobs, and the trainee notices the bar associations publish |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 5

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
