---
status: emergent
scope: company
description: "How the company looks and sounds, and the pre-publish checks"
last-reviewed: 2026-11-25
tags: [brand, voice]
related: []
---

# Brand guidelines

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.9 | source: https://cdn.prod.website-files.com/65314337e943130bf7a6d549/css/lexroom-ai.webflow.6a070a78f057916913a2119a.3311cd3f3.opt.min.css -->
**Lexroom looks like ink on white with a scale of blues, its action in one bright blue, #1c73e7, its headlines in Victor Narrow and its text in Suisse Int'l, under a white wordmark that sits on the dark blue.** It sounds like a senior colleague talking to one lawyer: second person, short declarative sentences, the answer first and the source named.

## Logo

<!-- source: https://www.lexroom.ai/ · https://www.lexroom.ai/about-us -->
The mark is the wordmark "Lexroom", white, set on the dark blue of the navigation; the company is "Lexroom" in the copy and "Lexroom.ai" on LinkedIn. The file: https://cdn.prod.website-files.com/65314337e943130bf7a6d549/692f2626a5a48a1e5bbca7a1_logo-white.svg, and the lex agent has a mark of its own, lex-light.svg.

## Colours

The names are the company's own tokens in the stylesheet; the counts are references across the two stylesheets.

| Name | Hex | Used for |
|---|---|---|
| gray-900, the ink | #1a1a1c | The h1 and the body text, 80 references |
| blue-500 | #1c73e7 | The "Prenota una demo" buttons, white text on it, 15 references |
| blue-700 | #0f4c9d | The filled blocks of the home page, 15 references; the brand main-blue token, #0f4ca3, is its near twin and is never referenced |
| blue-800 and blue-950 | #093877 · #01102b | The dark sections and their overlays, 17 and 16 references |
| slate-50 and slate-200 | #f7fbff · #e4eaf3 | The light grounds and the borders, 25 references each |
| White | #ffffff | The page ground and the text on the blues, 116 references |

`[HYPOTHESIS]` The pale blue #a8bdfc of the text on the dark blocks is no declared token, and the lime #f2ff00 is declared and used once: both read as one-off choices, kept out of the palette.

## Typefaces

Victor Narrow for the headlines, Regular 400 on the h1, with Medium 500, Semibold 600 and an Italic 400 declared; Suisse Int'l for the text, Light 300, Regular 400, Medium 500, Semibold 600 and Bold 700, Regular on 114 of the home page's text elements. Inter appears only in the demo form, loaded by the form's own host.

## Do and do not

| Do | Do not |
|---|---|
| Fill the one action of a page, the demo, with blue-500 and white text | Use blue-500 for a block or a background: the blocks are blue-700 and darker |
| Set the headline in Victor Narrow Regular, the text in Suisse Int'l Regular | Set a headline in Suisse Bold, or a paragraph in Victor Narrow |
| Put the white wordmark on blue-700 or darker | Put the white wordmark on white or slate: no dark version was found in the files read |
| Write text in the ink, #1a1a1c | Use pure black, or the lime #f2ff00 as a brand colour |

## Voice principles

<!-- weight: 0.75 | source: https://www.lexroom.ai/ · https://www.lexroom.ai/blog/appello-civile-termini-motivi-atto · https://www.lexroom.ai/careers · https://www.lexroom.ai/clienti -->
1. **One lawyer, addressed as "tu".** The site speaks to the person at the desk, "Lexroom si adatta al tuo modo di lavorare", never to "gli studi" in general.
2. **The answer in the first line.** An article opens on the rule and its article number, "30 giorni dalla notifica ... (artt. 325 e 327 c.p.c.)", then explains.
3. **The source named.** A claim carries its law, its ruling or its customer, as every answer carries its citation: "Ogni risposta ha una fonte che controlli tu."
4. **The lawyer keeps the last word.** The company never writes that the AI decides or replaces: "L'ultima parola resta sempre tua."
5. **Short and declarative.** "Qui non seguiamo i trend, li definiamo." A sentence says one thing, with no adjective of importance.

## Checklist before publishing

1. **Conversation.** Would the author say this to a customer in a working session? If it reads too polished, rewrite it.
2. **Specificity.** Could this line appear unchanged in a competitor's post? If yes, it is not ours.
3. **Experience.** Does it require having built, sold or failed at something? If it could be written from reading alone, the voice is missing.
4. **Value.** Does it teach something new, raise trust, or make the reader want to send it to a peer?
5. **Numbers.** Are all the numbers real, and does the piece say where each one comes from?
6. **Cold read.** Read it as a stranger would: ask a third party, or an LLM told to read it cold, then read it aloud.
7. **AI patterns.** Does it sound like AI? Readers spot the patterns, such as "X isn't just Y, it's Z" or "The hard truth".
8. **Terminology.** Are the terms the ones of the messaging and the positioning, or has the piece drifted into generic language?

**This page is read from the public site.** Put the brand book, the press kit or the logo files in `09-sources/raw/` and ask the brain to process them: `ingest` rewrites this page from them.

## Related documents

- [[01-foundations/04-narrative/messaging.md]], what the company says; this page decides how it looks and sounds
- [[01-foundations/04-narrative/positioning.md]], the position every piece holds
- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], what each author writes about in their own name
- [[.claude/rules/banned-formulas.md]], the phrases no page and no post uses
