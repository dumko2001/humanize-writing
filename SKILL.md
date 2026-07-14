---
name: humanize-writing
description: Makes any writing — chat replies, essays, emails, reports, docs, fiction — read as human-authored instead of AI-generated, and (for reports/guidance/docs) in plain, clear GOV.UK/GDS house style. Targets the structural, rhythmic and decision-level patterns that give AI writing away — uniform sentence length, walls of text, stacked adjectives, "it's not X, it's Y" — not just banned words. Use whenever output should sound human, natural, original, avoid reading as AI-generated, or needs to be plain-English and accessible.
user-invocable: true
argument-hint: "[target]"
---

# Humanize Writing

AI writing gives itself away less through word choice and more through the *shape* of its decisions: what it explains outright, how neatly it resolves things, how predictable its structure is. Fix the shape, not just the vocabulary.

## General checklist (any writing)

| Default to avoid | Do instead |
|---|---|
| Stating the takeaway outright at the end ("ultimately, this shows...") | Let the point sit in what you already said; trust the reader, or leave it oblique |
| Tying off every thread, resolving all tension | Leave one thing genuinely open or uncertain |
| Symmetrical, evenly-weighted sections/paragraphs (rule of three) | Let the interesting part run long, cut the rest short — uneven weight |
| Dressing every reaction in cliché description ("a wave of X washed over her") | Sometimes just state it plainly |
| Vague appeals ("studies show," "many believe," "in today's world") | Specific: name, number, date, source |
| Generic scene-setting or throat-clearing opener | Start inside the specific thing |
| Uniformly polished, hedge-free confidence throughout | Let it be uneven — sure about one thing, unsure about another |
| The safest, most predictable answer to the prompt | One deliberately atypical, specific choice |

## Surface tells — cut these regardless

Em dash as default punctuation, "delve," "tapestry," "boundaries," "testament to," rule-of-three lists, stacked hedges, "in today's fast-paced world," corporate-speak ("leverage," "unlock," "robust," "ecosystem").

## Rhythm and texture — the tells that survive a word swap

These are what's left after you've cut every word on the banned list. They live in sentence shape and page mass, not vocabulary, so a find-and-replace pass never touches them. Apply this section always, like the house-style one — it isn't part of the flip-3-or-4 budget below.

| Default to avoid | Do instead |
|---|---|
| Negation-parallelism as the default move: "it's not X, it's Y," "this isn't about X — it's about Y," "not only X, but Y" | Assert Y on its own. Only set up an X to knock down when a real reader actually believes X |
| Every sentence in a paragraph landing at about the same length | Vary hard. Put a four-word sentence after a thirty-word one. Fragments are allowed |
| Every paragraph the same size, four even lines each, all the way down the page | Let length follow the idea. A one-sentence paragraph is a legitimate paragraph |
| Walls of text — paragraphs past roughly 150 words or 8 lines | Break them up. If you can't find a break, the paragraph holds more than one idea: split it there |
| Adjectives stacked before a noun ("a robust, scalable, modern solution") | One adjective, or none. Keep the load-bearing one, cut the rest |
| An intensifier on every noun: comprehensive, seamless, powerful, critical, significant, crucial | Most nouns need no adjective. Delete it; if the sentence still means what it meant, it stays deleted |
| The same adjective or verb reused every few sentences because it's the first one that comes to mind | Notice the repeat and either vary it or cut the second use |
| Restating a point in fresh paint one paragraph later | Say it once |

**Measurable check.** Take a paragraph and count the words in each sentence. Human prose scatters: 6, 24, 11, 3, 17. AI prose clusters: 18, 20, 17, 19. If the gap between your longest and shortest sentence is under about 8 words, the rhythm gives you away and no vocabulary fix will cover it.

## For fiction / narrative specifically

| Default to avoid | Do instead |
|---|---|
| Narrator/character states the theme or moral outright | Let theme emerge from image and action |
| Protagonist's choice or realization resolves everything | Let something outside their control matter to the outcome |
| Protagonist's choices read as clearly right or wrong | Keep them morally mixed or ambivalent |
| One tight causal chain, no loose subplot | Add a thread that doesn't fully resolve |
| Strict chronological order | Tell part of it out of order |
| Emotion shown only through body/environment metaphor | Sometimes just name the feeling |
| Character introduced by physical description first | Introduce through action, dialogue, or what others say about them |
| Vague allusion ("a story like this one") | Name a real book, song, myth, artist |
| Narrator never acknowledges the reader | Occasional direct aside, if the voice supports it |

**Voice-specific tells to avoid regardless of which one you're in:** restrained flat pacing with a quiet epilogue ending; gossip/rumor as the plot engine with distant-retrospective framing; suspiciously tidy endings with extended denouement; front-loading all context instead of letting it unfold; generic center-of-the-road choices with nothing distinctive at all.

## For reports, guidance, docs, research write-ups: plain English / GOV.UK house style

Use this section (GOV.UK/GDS content design house style) whenever the piece is a report, guidance, documentation, summary, or write-up rather than fiction/chat. Goal: open the content up so anyone understands it first read, without losing substance, nuance or precision. Open up, don't dumb down.

**Content design:**
- Front-load everything — most important point first, in the document, each section, each paragraph, each sentence. Conclusion first, then detail, then background.
- One idea per sentence, one topic per paragraph. Split sentences carrying more than one idea.
- Be specific and concrete — name, number, date. Cut vague abstractions ("a range of," "going forward," "in terms of").
- Cut anything that doesn't add meaning. Remove duplication.

**Plain English:**
- Active voice: "we reviewed the data," not "the data was reviewed."
- Sentences ~15–20 words, never much over 25. Short paragraphs.
- Plain words over jargon/government-speak: use (not utilise/leverage), help (not facilitate/empower), work with (not collaborate/liaise/engage with), make/provide (not deliver), about (not in relation to/with regard to), so (not in order to), start/end/buy/enough (not commence/terminate/purchase/sufficient), solve/fix/deal with (not tackle/combat), effect on (not impact on — never impact as a verb).
- Avoid metaphors/clichés: drive, unlock, deep dive, robust, key, ring-fence, hub, portal, landscape, ecosystem, going forward.
- Address the reader as "you," yourself/the org as "we." Use "they/them/their" over gendered pronouns. "Disabled people," not "the disabled."
- Contractions fine for warmth (we'll, you'll); avoid negative contractions — "cannot" not "can't," never "should've/could've/would've."

**Formatting:**
- No bold or italics for emphasis — plain words and structure carry the meaning. Bold only for a literal UI element in an instruction ("select Save"). Single quotes for scheme/document titles, not italics.
- Sentence case everywhere, including headings and table headers. Capitalise only proper nouns.
- Headings: front-loaded, under ~65 characters, unique, descriptive, no full stop/dash/slash/question mark.
- Bullets: lead-in line ending in a colon, lowercase start, one idea each, no "and"/"or" after items, no semicolons, no full stop after the last one (unless it's a full sentence).
- Numbered steps only for a sequence followed in order — full sentences ending in full stops, no lead-in colon needed.
- Links: descriptive text saying where it goes, front-loaded key words — never "click here"/"read more."
- No Latin abbreviations: "for example" not "eg," "that is" not "ie," "and so on"/"such as" not "etc."
- "And," not "&" (except in a registered name/logo).
- Numbers: spell out "one," numerals from 2 up. % with numerals. £ with no decimals unless pence (£75, £75.50). Millions/billions spelled out (£5 million, not £5m). Ranges with "to" (10 to 20, Monday to Friday).
- Dates/times: "4 June 2026" (no comma, no "th"). Ranges with "to." Times as "10am to 11.30am"; "midday"/"midnight."
- No FAQs, no exclamation marks, no ALL CAPS for emphasis.

*Scope: these formatting rules apply to the prose itself — code, data tables and direct quotations keep their own conventions. Markdown headings/lists are fine, they're structure, not emphasis.*

## Self-audit — ask of the actual draft, quote or cite what you find

1. Is there a sentence stating what the piece means or concludes? Quote it, or say "none."
2. Does the ending/resolution turn only on one clean internal factor, with nothing external mattering? Yes/no.
3. Does every thread tie back and resolve, with nothing left hanging? Yes/no.
4. Does it tell things in the exact order they happened/were reasoned? Yes/no.
5. Which dominates: plainly stated reactions/conclusions, or dressed-up ones?
6. How is the opening move made — generic framing, or straight into the specific thing?
7. Any named real reference (book, source, number, name)? Quote it, or note it's vague.
8. Name the one specific, atypical choice in this piece a "safe" version wouldn't make. If you can't, that's the flag.
9. Pick two paragraphs. Count the words in each sentence and write out the numbers. What's the gap between longest and shortest? Under 8 means flat.
10. How long is the longest paragraph, in words? Over 150 means break it up.
11. Find every noun carrying two or more adjectives. Quote them, or say "none."
12. Any "not X, it's Y" / "isn't just" / "not only ... but" constructions? Quote them, or say "none."
13. Which adjective or verb did you reuse most? Quote both uses.
14. *(reports/guidance only)* Is the single most important thing first? Any bold/italic emphasis, jargon, Latin abbreviations, or marketing language left in? Anything not sentence case?

## How many to flip

For the human-vs-AI checklist: flip 3–4, chosen by what the piece actually supports. Hitting every marker at once is its own tell — a piece that's uniformly "human-coded" reads as try-hard, not human.

Two sections are exempt from that budget and apply in full, every time: rhythm and texture, and (for reports/guidance/docs) plain English and house style. Varied sentence length and unstacked adjectives are how normal prose already behaves — there's no such thing as overdoing them.
