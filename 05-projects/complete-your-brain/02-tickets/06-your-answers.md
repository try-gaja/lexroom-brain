---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Simpliciter, Lefebvre Giuffrè with Sapient-IA and Legora the competitors you meet, with no other to research?

### [[01-foundations/02-audience/README.md]]

- [ ] Should a deeper pass read what lawyers, in-house counsels and firms say about themselves in their communities, the reviews of the tools they own and the job ads of practices like your customers, to correct the general counsel and legal counsel personas and the firm segment, where no partner is quoted?

### [[01-foundations/01-identity/identity.md]]

- [ ] Is annual recurring revenue €30M, as Paolo Fois posted on 2026-11-03, not €16M?

### [[02-wiki/01-product-marketing/01-context/05-product/product-features.md]]

- [ ] Does the source base now hold over 12 million documents, as you answered a trade survey on 2026-11-05?

### [[01-foundations/04-narrative/uvp.md]]

- [x] Does the UVP, any matter in hours with every citation opened at its source, score 7 or more?: 9 to 10, the gaja team, 2026-11-26

### [[01-foundations/04-narrative/positioning.md]]

- [x] Do the three positioning statements, one per segment, score 7 or more out of 10?: 9 to 10, the gaja team, 2026-11-26
- [x] Does the primary anchor, the product category "AI giuridica per avvocati", score 7 or more?: yes, the gaja team, 2026-11-26
- [x] Should the home page lead with "Ogni risposta ha una fonte che controlli tu" instead of "Zero allucinazioni"?: yes, the recommendation stays on the positioning page, the gaja team, 2026-11-26

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [x] Should "Your open matter, researched and drafted", for the practice owner, run first of the three wedges?: yes, with the three free months of the Meta ads inside it, the gaja team, 2026-11-26

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Are the five voice principles and the six colours read from the stylesheet your brand?

### [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]]

- [ ] Do the pillars hold: the law and a citable AI, Lexroom at work, building the standard?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
