# Model Chooser, a skill for Claude

**The right Claude model for the right task.**

Most people leave Claude on one model for everything. That means paying top rates for typo fixes, or asking a small model to do work it will get wrong. This skill teaches Claude to size up a task and recommend a model (Haiku, Sonnet, Opus or Fable) and an effort level that fit it. Token and usage-limit savings follow from the match.

```
You:    Which model should I use to tag 2,000 support tickets by topic?

Claude: Task: Customer support > tag tickets, high volume, fixed format
        Use: Haiku, low effort, in batches
        Step up if: tags are inconsistent on mixed-topic tickets, then Sonnet at low
```

## What it covers

More than 100 common tasks across 16 areas:

| Area | Examples |
|---|---|
| Coding and software | one-line fixes, features, debugging, architecture, long agentic runs |
| Data and spreadsheets | cleaning, formulas, dashboards, statistics, forecasting |
| Writing and editing | emails, posts, reports, sensitive messages, long manuscripts |
| Research and analysis | quick facts, comparisons, cited briefs, deep research |
| Learning and teaching | flashcards, tutoring, lesson plans, advanced maths |
| Maths, science and engineering | calculations, derivations, proofs, open problems |
| Creative work | names, scripts, fiction, campaign concepts |
| Business, marketing and sales | status updates, outreach, strategy, pricing |
| Customer support and operations | routing, replies, escalations, knowledge bases |
| Finance, legal, HR and health | contracts, compliance, reviews, medical information |
| Documents, images and files | OCR, invoices, PDFs, diagrams, decks |
| Translation and languages | quick gist, localisation, legal and literary |
| Design and product | microcopy, specs, prototypes |
| Agents, automation and computer use | tool calls, browser tasks, overnight runs, helper agents |
| Building on the API | classifiers, extraction, chatbots, agent loops, judges, batch jobs |

It also covers everyday personal tasks, and has a five-level ladder for anything not listed.

## How it decides

1. **Sizes the task** with six questions: how hard, how costly a mistake, how long and unattended, how many times, how easy to check, how fast it needs to be.
2. **Looks it up** in the catalog for a starting model and effort.
3. **Adjusts** up for stakes, ambiguity and unattended runs, and down for drafts, fixed formats and bulk.
4. **Steps up only when needed:** more effort first, then a bigger model.
5. **Splits big jobs** so cheap helper agents do the bulk reading while a strong model makes the final call.

The short version:

| Kind of work | Start with |
|---|---|
| Lookups, tiny edits, bulk chores | Haiku, low effort |
| Everyday writing, routine code, summaries | Sonnet, low to medium effort |
| Judgment, multi-step work, real debugging | Opus, medium effort |
| Big builds, long autonomous runs, the hardest problems | Opus at high or xhigh effort, or Fable at high |

## Install

### Claude Code (plugin, easiest)

```
/plugin marketplace add Pravin1313/model-chooser-skill
/plugin install model-chooser@model-chooser-skill
```

### Claude Code (manual)

```bash
git clone https://github.com/Pravin1313/model-chooser-skill.git

# for every project
mkdir -p ~/.claude/skills
cp -r model-chooser-skill/skills/model-chooser ~/.claude/skills/

# or for one project only, from that project's folder
mkdir -p .claude/skills
cp -r model-chooser-skill/skills/model-chooser .claude/skills/
```

### Claude apps (claude.ai, desktop)

1. Download [`model-chooser.zip`](model-chooser.zip) from this repository.
2. In Claude, open **Settings** and find **Skills** (under Capabilities or Customize, depending on your version).
3. Upload the zip and switch the skill on.

If you do not see Skills, switch on code execution and file creation in Settings first.

## Use it

Ask in plain words:

- "Which model should I use for this?"
- "Pick the right model and effort before you start."
- "I keep hitting my usage limit. How should I split this work?"
- "What model should each step of my pipeline use?"

Claude answers in three short lines (task, model and effort, when to step up) and then gets on with the work. It won't nag: for a small one-off task on a stronger model than needed, it just does the task.

## Keep it current

The lineup table in [`skills/model-chooser/SKILL.md`](skills/model-chooser/SKILL.md) uses Anthropic's API list prices as checked in December 2026. Models and prices change. When they do, update that one table. The four tiers (small, mid, large, top) and the method stay the same. Current prices are at https://claude.com/pricing.

## Contributing

Issues and pull requests are welcome, especially new task rows, corrections, and updates when new models ship. Keep rows short and generic.

## Notes

- This is a community skill. It is not made or endorsed by Anthropic.
- Recommendations are starting points drawn from Anthropic's public guidance on models, effort and cost. Measure on your own work where it matters.
- For medical, legal, financial and safety questions, a qualified professional should confirm anything you act on, whichever model you use.

## Licence

MIT. See [LICENSE](LICENSE).
