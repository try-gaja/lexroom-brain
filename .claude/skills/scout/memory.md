---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-25 | company | the home page, plain fetch | Exa fetch | none |
| 2026-11-25 | company | navigation and link map, FAQ accordions, About, product, solutions, security, press, careers, the lex waitlist | Playwright, through playwright-core when the MCP browser profile was locked by another session | /risorse/product-tour/richiedi-prova a 404 |
| 2026-11-25 | company | LinkedIn, founders, press, podcasts, blog posts | Exa search | none; Firecrawl not called |
| 2026-11-25 | competitors | the field, four clusters, 27 candidates | Exa search, highlights only | none; no page read in the first pass |
| 2026-11-25 | competitors | competitor sites, pricing and customer pages, publisher shops, bar-association PDFs | Exa fetch | legora.com/pricing and legora.com/solutions/mid-sized-firms not found, lexroom.ai/prezzi not found; no browser needed |
| 2026-11-25 | audience | customer stories, solutions pages, bar-association PDFs | playwright-core by hand, the MCP browser profile locked by another session | none |
| 2026-11-25 | audience | job ads | Exa fetch of the company's Ashby board, LinkedIn jobs needing a login | none |
| 2026-11-25 | audience | founders' interviews, press, podcasts | Exa search | none |
| 2026-11-25 | narrative | home, comparison, resources, webinar, blog and Series B pages | Exa fetch | /risorse/guide/ai-act and /risorse/calcolatori/calcolatore-termini-processuali not found, both guessed URLs |
| 2026-11-25 | narrative | customer stories, review platforms, trade press, the vendors' survey | Exa search, highlights only | none; Meta and LinkedIn ad libraries not searched |
| 2026-11-25 | voice | home, about, careers, blog, the two Webflow stylesheets | Exa fetch, colours and fonts counted in the CSS | one guessed URL not found; the branding cross-check not run, the scraper budget spent |
| 2026-11-25 | voice | the LinkedIn company page and the founders' posts | Exa search, highlights only | none; post weekdays not readable from the results |
| 2026-11-26 | narrative | the Meta Ad Library, the LinkedIn Ad Library, the ads' landing pages | Playwright headless, 8 calls | LinkedIn Ad Library 403 behind Cloudflare; five Meta ads point to `fb.me`, their forms unread |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
