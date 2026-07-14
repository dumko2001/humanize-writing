# humanize-writing

A Claude Code skill that makes writing read as human-authored rather than AI-generated.

Most "humanizer" prompts hand the model a banned-word list. That only moves the tell:
the vocabulary changes and the writing still reads as machine output, because what gives
AI writing away lives in the shape of its decisions, not its word choice. It explains its
own point at the end. It resolves everything. Its paragraphs are all the same size and its
sentences are all the same length.

This skill targets those patterns:

- **Decision-level tells** — stating the takeaway outright, tying off every thread, evenly
  weighted sections, the safest possible answer to the prompt.
- **Rhythm and texture** — uniform sentence length, walls of text, stacked adjectives,
  "it's not X, it's Y."
- **Surface tells** — the usual vocabulary list, kept short because it's the least of it.
- **Fiction-specific tells** — theme stated outright, tidy resolution, character introduced
  by physical description.
- **Plain English** — for reports, guidance and docs, the [GOV.UK/GDS content style](https://www.gov.uk/guidance/style-guide)
  rules, applied in full.

It ends with a self-audit that makes the model quote what it finds in its own draft, so the
check is evidence-based rather than a vibe.

## Install

```bash
git clone git@github.com:dumko2001/humanize-writing.git ~/.claude/skills/humanize-writing
```

Start a new Claude Code session to pick it up. The skill works in Claude Code and the Claude
apps / Agent SDK — it's an Anthropic Agent Skill (`SKILL.md`), so it won't load in Codex,
Cursor or other agents that use their own format.

## Use

It triggers on its own whenever writing should sound human, or you can call it directly:

```
/humanize-writing
/humanize-writing the second section
```

Point it at a draft and it applies the checklists, then runs the self-audit against what you
actually wrote.

## A note on how much to apply

Flipping every marker at once is its own tell — writing that is uniformly "human-coded" reads
as try-hard. The skill deliberately budgets: flip three or four of the human-vs-AI markers,
chosen by what the piece supports. Rhythm and house style are the exceptions and apply in full,
because varied sentence length and plain words are just how normal prose already behaves.
