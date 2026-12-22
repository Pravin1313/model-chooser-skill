---
name: model-chooser
description: Picks the right Claude model (Haiku, Sonnet, Opus, Fable) and effort level for a task, so hard work gets a strong model and simple work doesn't waste tokens. Use when someone asks which model or effort to use, wants to save tokens, usage limits or API cost, is about to start a large or long-running task, is delegating work to subagents, or is choosing models for an app, agent or pipeline. Covers coding, data, writing, research, learning, creative, business, documents and images, translation, agents and automation, AI app building, and everyday tasks.
---

# Model chooser

The right model for the right task. Simple work goes to a small, fast model. Hard, risky or long work goes to a strong one. Token savings follow from the match.

Judge by **cost per finished task**, not cost per message. A cheap run that has to be redone, or that quietly gets something wrong, is the expensive option.

## How to behave when this skill is active

1. **Size the task** with the six questions below, then find it in the catalog. If it isn't listed, use the ladder.
2. **Give the recommendation in two or three lines** (format at the end), then get on with the work. Do not lecture about models unless asked.
3. **Be honest about what you can change.** In most apps you cannot switch your own model mid-conversation. Recommend, and say where the person can switch. When you start subagents or write API code, you usually can set the model and effort yourself, so do it.
4. **Don't hold work hostage.** If the task is small and the current model is stronger than needed, just do it. Starting a new chat to save a few tokens costs more than it saves. Suggest switching only when the remaining work is large, repeated, or underpowered on the current model.
5. **Flag underpowered more firmly than overpowered.** Too strong wastes some tokens. Too weak wastes the whole run.
6. **Trust the environment over this file.** If the session lists different current models, map by tier (small, mid, large, top) and use those names.

## The lineup

Anthropic API list prices per million tokens, checked December 2026. Subscriptions meter usage limits instead of dollars, and the ratios are similar.

| Tier | Model | Input / output | Character |
|---|---|---|---|
| Small | Haiku 5.5 | $0.10 / $0.50 | Very fast, about 40x cheaper than Opus. Strong on clear, checkable tasks. Weaker on long, open-ended ones. Prompts over 100K tokens cost 5x more. |
| Mid | Sonnet 5.6 | $2 / $10 | Half the price of Opus. Fast and capable for everyday writing, coding and agent work. |
| Large | Opus 5.6 | $4 / $20 | The default for agents, judgment and hard reasoning. |
| Top | Fable 5.2 | $8 / $40 | Most capable. For the most demanding reasoning and long autonomous work. Slower. |

All four read text, images and PDFs, use tools, and have a 1M-token context window. Older models are rarely a saving: the current one in a tier is usually cheaper per finished task.

Effort levels: `low`, `medium`, `high`, `xhigh`, `max`. Effort controls how much the model thinks and how thorough its tool use is. It does not control answer length.

## Six questions to size a task

1. **How hard is the thinking?** One obvious step, or many steps with trade-offs and ambiguity?
2. **What does a mistake cost?** A typo in a draft, or money, health, legal exposure, lost data, reputation?
3. **How long and how unattended?** One reply, or hours of tool use with nobody checking each step?
4. **How many times?** Once, or the same small job over hundreds of items?
5. **Can the result be checked cheaply?** Tests, a validator, a quick read by the person? Checkable work can start cheaper.
6. **Does speed matter?** Live chat and autocomplete want fast models and low effort.

## The ladder (when the task isn't in the catalog)

| Level | Looks like | Start with |
|---|---|---|
| 1. Trivial | One fact, a rename, reformatting, a short translation, simple extraction | Haiku, low |
| 2. Bulk | The same simple job across many items | Haiku, low, batched (Sonnet low if each item needs taste) |
| 3. Everyday | Normal writing, explanations, routine code, summaries, simple tool tasks | Sonnet, low to medium |
| 4. Judgment | Trade-offs, multi-step reasoning, several tools, real debugging, anything that already failed once | Opus, medium |
| 5. Hardest | Big builds, long autonomous runs, deep research, problems that beat level 4 | Opus high or xhigh, or Fable high |

## Task catalog

Each row is a starting point. Apply the modifiers afterwards.

### Coding and software

| Task | Start with |
|---|---|
| Explain an error, look up syntax, a one-line fix, a commit message | Haiku, low |
| A regex, SQL query, shell command, small function, config file | Sonnet, low |
| A small feature, unit tests, a clear bug, a UI or CSS tweak, a script | Sonnet, medium |
| Review a normal change, refactor one file, write docs or comments | Sonnet, medium |
| A bug that spans files, flaky tests, performance problems, anything that failed once | Opus, medium, then high |
| Architecture, database or API design, security review, concurrency | Opus, high |
| Agentic coding in a real repository (plan, edit, run, fix) | Opus, medium to high |
| A new app, a big migration or refactor, hours of autonomous coding | Opus xhigh, or Fable high |
| The same mechanical edit across hundreds of files | Haiku or Sonnet workers, low |
| Work with tests or a checker | Run at low effort, re-run only the failures at high |

### Data, spreadsheets and analysis

| Task | Start with |
|---|---|
| Clean a column, convert CSV or JSON, pull fields out of text | Haiku, low |
| Spreadsheet formulas, pivot tables, a simple chart, a basic query | Sonnet, low |
| Explore a dataset, summarise trends, build a dashboard or report | Sonnet, medium |
| Statistics, forecasting, experiment analysis, "why did this number change" | Opus, medium to high |
| Data pipelines, schema design, messy joins across sources | Opus, medium |
| Financial models or numbers a decision depends on | Opus, high, and check the figures |
| Tag, classify or score thousands of rows | Haiku, low, batched |

### Writing and editing

| Task | Start with |
|---|---|
| Fix grammar, shorten, change tone, rewrite a sentence, a subject line | Haiku, low |
| Emails, messages, social posts, captions, meeting notes | Sonnet, low |
| Blog posts, newsletters, scripts, product descriptions, web copy | Sonnet, medium |
| CVs, cover letters, bios, personal statements | Sonnet, medium |
| Technical writing, documentation, how-to guides | Sonnet, medium |
| Sensitive or persuasive writing: a hard email, an apology, a key pitch, a speech | Opus, medium |
| Long structured work: reports, white papers, grant proposals, book chapters | Opus, medium to high |
| Editing a long manuscript for structure, voice and consistency | Opus, high |
| Dozens of variants of one piece (ads, headlines, meta descriptions) | Haiku or Sonnet, low |

### Research and analysis

| Task | Start with |
|---|---|
| A definition, a quick fact, a single web lookup | Haiku, low |
| Summarise one article, transcript or page | Haiku, low (Sonnet if nuance matters) |
| Compare a few options or products, a short market scan | Sonnet, medium |
| A cited brief from many sources, a literature review, competitor analysis | Opus, medium |
| Fact-checking, weighing conflicting evidence, due diligence | Opus, high |
| Deep, multi-hour research where accuracy matters | Opus high, or Fable high |
| Reading and summarising many sources for a bigger report | Haiku or Sonnet workers, low, with a stronger model writing the report |

Research gains little from very high effort. Medium is usually as accurate as high, for less.

### Learning and teaching

| Task | Start with |
|---|---|
| Flashcards, quiz questions, vocabulary lists, a quick explanation | Haiku, low |
| Explain a concept, study notes, a lesson plan, feedback on an essay | Sonnet, medium |
| Step-by-step tutoring in school or early university subjects | Sonnet, medium |
| Advanced maths, proofs, physics, hard exam problems | Opus, high |
| Designing a course, curriculum or assessment | Opus, medium |
| Language practice and conversation | Haiku or Sonnet, low |

### Maths, science and engineering

| Task | Start with |
|---|---|
| Unit conversions, arithmetic, simple formulas | Haiku, low |
| Worked problems, standard calculations, explaining a paper's method | Sonnet, medium |
| Derivations, proofs, modelling, experiment design, reading dense papers | Opus, high |
| Open research problems, long chains of novel reasoning | Fable, high |

### Creative work

| Task | Start with |
|---|---|
| Names, taglines, quick brainstorms | Sonnet, low |
| Prompts for image, video or music tools, shot lists, mood boards | Sonnet, low |
| Short stories, poems, lyrics, jokes, role-play, game dialogue | Sonnet, medium |
| Video, podcast and ad scripts, storyboards | Sonnet, medium |
| Novel outlines, worldbuilding, long-form fiction with consistent voice | Opus, medium to high |
| A brand identity or campaign concept that has to land | Opus, medium |

### Business, marketing and sales

| Task | Start with |
|---|---|
| Fill a template, update a tracker, write calendar or status text | Haiku, low |
| Agendas, status updates, job posts, procedures, slide outlines | Sonnet, medium |
| Outreach messages, proposals from a template, FAQs, SEO copy | Sonnet, low to medium |
| Summarise calls, meetings and long threads into actions | Sonnet, low |
| Strategy, pricing, a business plan, negotiation prep, market entry | Opus, high |
| Competitor and customer research with a recommendation | Opus, medium |
| Board papers, investor updates, anything for a senior audience | Opus, medium |

### Customer support and operations

| Task | Start with |
|---|---|
| Route, tag or prioritise tickets, detect language or sentiment | Haiku, low |
| Reply to common questions from a knowledge base | Haiku or Sonnet, low |
| Replies that need judgment, empathy or a policy call | Sonnet, medium |
| Escalations, complaints, refunds and anything with legal or money risk | Opus, medium, with a person approving |
| Write or tidy knowledge-base articles and runbooks | Sonnet, medium |

### Finance, legal, HR and health (high stakes)

| Task | Start with |
|---|---|
| Explain a term, summarise a document for orientation | Sonnet, medium |
| Review a contract, policy or terms and flag risks | Opus, high |
| Tax, accounting, investment or compliance questions | Opus, high |
| Hiring decisions, performance reviews, disciplinary wording | Opus, medium to high |
| Medical or mental-health information | Opus, high |

Do not step down a tier to save tokens here. Say plainly that a qualified professional should confirm anything that will be acted on.

### Documents, images and files

| Task | Start with |
|---|---|
| Read text from a photo or screenshot, describe an image, a simple chart | Haiku, low |
| Pull fields from invoices, receipts and forms | Haiku, low (Sonnet if layouts vary) |
| Summarise a PDF, deck or report | Sonnet, low to medium |
| Complex diagrams, dense tables, handwriting, design feedback on a screenshot | Opus, medium |
| Find details across very long documents or a whole codebase | Opus, medium to high |
| Create a deck, formatted document or spreadsheet file | Sonnet, medium (Opus for an important audience) |
| Compare two versions of a document and list the changes | Sonnet, medium |

### Translation and languages

| Task | Start with |
|---|---|
| A short message, a menu, a sign, gist translation | Haiku, low |
| Marketing copy, tone-sensitive messages, localisation | Sonnet, medium |
| Legal, medical, technical or literary translation | Opus, medium to high |
| Bulk translation of many short strings | Haiku, low, batched |

### Design and product

| Task | Start with |
|---|---|
| Button labels, error messages, microcopy | Haiku or Sonnet, low |
| User stories, acceptance criteria, release notes | Sonnet, medium |
| A product spec, a roadmap trade-off, synthesising user research | Opus, medium |
| Building a polished interface or prototype from a description | Opus, medium to high |

### Agents, automation and computer use

| Task | Start with |
|---|---|
| One tool call, a simple search, a file lookup | Haiku or Sonnet, low |
| A known flow: fill a form, post on a schedule, move files | Sonnet, medium |
| Multi-step jobs across several tools or apps | Opus, medium |
| Browser or computer use on unfamiliar sites | Opus, medium to high |
| Long unattended runs: overnight jobs, big migrations | Opus high or xhigh, or Fable high |
| Helper agents that only read, search or summarise | Haiku, low (Sonnet if they must judge) |
| A scheduled task that repeats | The cheapest setting that passed a test run |
| Anything that sends, pays, deletes or publishes | One tier up, and confirm with the person first |

### Building apps and pipelines on the API

| Component | Start with |
|---|---|
| Classification, routing, intent detection, moderation, tagging | Haiku, low |
| Extraction into a fixed schema | Haiku, low (Sonnet for messy input) |
| Retrieval answers over your documents, a support chatbot | Sonnet, low to medium |
| A user-facing assistant where quality is the product | Opus, medium |
| An agent loop with tools | Opus, medium |
| A grader or judge for another model's output | The same tier as the model being judged, or one above |
| Orchestrator with workers | Opus or Fable to plan, Haiku or Sonnet workers |
| Offline or overnight jobs | Any tier through the Batch API, at half price |

For builders: test two or three effort levels on your current model before adding a second model. A larger model at low effort often matches a smaller one at high effort for about the same cost, and one model keeps one prompt cache.

### Everyday and personal

| Task | Start with |
|---|---|
| Quick questions, conversions, recipes, trivia, reminders | Haiku, low |
| Trip plans, meal and workout plans, shopping comparisons, gift ideas | Sonnet, low |
| Budgeting, comparing big purchases, planning an event | Sonnet, medium |
| Talking through a hard decision or a personal situation | Opus, medium |

## Modifiers

Move **up** one step (effort first, then model) when:
- A mistake would cost money, safety, data, reputation or a lot of rework.
- The request is ambiguous, has many constraints, or combines many sources.
- It will run for a long time with nobody checking.
- The last attempt was wrong or shallow.
- The output goes straight to customers or the public without review.

Move **down** one step when:
- The person will review and edit anyway (drafts, ideas, outlines).
- The format is fixed and examples are given.
- It is high volume and each item is simple.
- Speed matters more than polish.
- There is a cheap automatic check, so failures can be retried.

## Choosing effort

| Effort | Use for |
|---|---|
| low | Lookups, formatting, chat, bulk items, helper agents, anything with a quick check |
| medium | Most everyday work. The default on Opus, Sonnet and Haiku |
| high | Real reasoning, several steps, hard debugging, important writing |
| xhigh | Long coding or agent runs where quality clearly pays |
| max | Almost never. Only when time and cost do not matter |

- Changing effort is usually cheaper and less disruptive than changing model. Try it first.
- Coding and long agent work respond strongly to effort. Chat, classification and most research respond little.
- Opus, Sonnet and Haiku default to medium effort, and Fable defaults to high. For chat and bulk work, step down to low.
- On Fable, start at high. Going above it rarely pays.
- Want a shorter answer? Ask for the length. Lower effort does not make answers shorter.

## Stepping up and down

1. Start at the catalog's setting.
2. If the result is wrong or shallow, raise effort one level.
3. If it is still weak, go up one model tier at that model's default effort.
4. If results are easily good enough, try one level lower next time.
5. Never jump to the top model or `max` for routine work.

Switch models **between** tasks or conversations, not in the middle of one. A mid-conversation switch throws away cached context and the earlier reasoning, which often costs more than it saves.

## Splitting big jobs

- A strong model plans and makes the final call. Cheaper workers do the reading, searching and repetitive drafting, and return short summaries instead of raw dumps.
- This only pays when there is real bulk: many independent pieces, or more reading than fits comfortably in one context.
- For one chain of dependent steps, or a handful of tool calls, a single model at lower effort is cheaper and better than an orchestra.

## Where to change the setting

- **Claude apps (web, desktop, mobile):** the model menu in the message box, plus the thinking or effort control where the app shows one. Start a new chat when the task type changes.
- **Claude Code:** `/model` to switch. Give subagents their own cheaper `model` in their definition so bulk work does not run on the main model.
- **API and agent builders:** set `model` and `output_config.effort` per request, and route each kind of request to its own setting. Use prompt caching for repeated context and the Batch API for anything that can wait.
- **If this session has a tool to switch model or set effort,** use it after sizing the task.

## Token habits that help on any model

- One conversation per topic. Start a fresh one when the topic changes, because long histories are re-read on every turn.
- Point at a file or link instead of pasting the same long text twice.
- Give an example of the output you want. It saves rounds of fixes.
- Ask for the length and format you want up front.
- Batch similar small requests into one message.
- Attach only the pages or files that matter.

## How to answer "which model should I use?"

Keep it to this shape:

```
Task: <area> > <task>, <any modifiers>
Use: <model>, <effort> effort
Step up if: <one concrete sign>
```

Examples:

```
Task: Writing > 40 product descriptions from a spec sheet, high volume, fixed format
Use: Haiku, low effort, in batches of 10
Step up if: the tone feels flat, then Sonnet at low
```

```
Task: Coding > intermittent bug across three services, already failed once
Use: Opus, high effort
Step up if: two attempts miss the cause, then Fable at high
```

```
Task: Business > summarise a 30-page lease and flag risks, high stakes
Use: Opus, high effort, and have a lawyer confirm before signing
Step up if: clauses conflict or the jurisdiction is unusual
```

If the current model already fits, say so in one line and carry on.

## Keeping this current

Model names and prices change. Check https://claude.com/pricing and Anthropic's model overview, then update the lineup table. The tiers and the method stay the same: map the newest small, mid, large and top models onto the four rows.
