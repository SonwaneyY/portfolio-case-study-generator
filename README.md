# Portfolio Case Study Generator

> A Claude Code plugin that turns a messy project folder into a portfolio-ready case study. It reads your files, sources every number, asks only for what is missing, and never invents a metric.

![30-second demo: install, point at a messy folder, answer a few questions, get a sourced case study](assets/demo.gif)

```bash
claude plugin install case-study --marketplace SonwaneyY/portfolio-case-study-generator
```

Then open your project folder in Claude Code and type `/case-study:case-study`.

Made by Yash Sonwaney, product designer and strategist. **[See my portfolio →](https://yashsonwaney.com/?utm_source=github&utm_medium=readme&utm_campaign=case-study-skill)**

## Before and after

Three messy folders, and what the skill wrote from each. The projects are invented test cases. The output is the skill's own, unedited. Every folder and every full case study is in [`examples/`](examples/).

### 1. A checkout redesign with three versions of the result

**Before** ([folder](examples/01-checkout-redesign/input))

```
notes.txt                       "should get us like +20% conversion easy  <- tomas's guess"
slack-export-oct.txt            "early look, completion is at 74%!!!"
results/readout_FINAL.md        "58.2% -> 70.1%  (3 weeks, not like for like)"
results/readout_FINAL_v2.md     "58.2% -> 71.4%"
research/interviews_raw copy.md
visuals/IMG_4471.jpg
todo.md                         "oat milk. renew railcard. portfolio!!!"
```

**After** ([full case study](examples/01-checkout-redesign/output/case-study.md))

> **Fernwood mobile checkout: completion from 58.2% to 71.4%**
>
> Mobile checkout completion at Fernwood rose from 58.2% to 71.4%, comparing the four weeks before launch with the four weeks after full rollout. [...] An early read after two days showed 74%, but it covered only that 10% cohort, so I kept it out of the board update.

It picked the like-for-like number, checked it against the dashboard export, and left the PM's 20% guess out.

### 2. A design system under NDA, with a target nobody could measure

**Before** ([folder](examples/02-design-system-migration/input))

```
NDA-reminder.txt                "we can't disclose the client's identity or any commercial figures"
old/proposal_v1.md              "40% faster UI delivery. 100% team adoption within 6 months"
adoption.csv                    14 of 19 teams by September
meeting-notes/2025-04-22 token debate.md
scratch.md                      "did NOT hit 100% adoption. did not hit 40% faster, nobody can even measure it"
Keel-handover-deck-FINAL(2).pptx
```

**After** ([full case study](examples/02-design-system-migration/output/case-study.md))

> **A design system that 14 of 19 teams adopted, after two that nobody used**
>
> In seven months, 14 of a freight company's 19 product teams moved onto a shared set of design tokens, and 11 of them were using at least one shared component. [...] Delivery speed was never measured, because the company had no clean cycle-time data per team.

It found the NDA note on its own, removed the client, the fee and the system's name, and wrote the unmet goals as unmet.

### 3. Research for a pilot that was cancelled

**Before** ([folder](examples/03-clinic-scheduling-research/input))

```
PROJECT.md                      "Too many missed appointments. 12 interviews."
synthesis.md                    "14 interviews: 9 staff, 5 patients"
pilot-plan.md                   "Target: no-show rate from 23% to 15%"
email-from-amara.txt            "The board froze all discretionary spend. We can't start on the 17th."
interviews/p06_patient.txt
invoice-notes.txt
deck_draft_v4.key
```

**After** ([full case study](examples/03-clinic-scheduling-research/output/case-study.md))

> **The patients already knew: reframing no-shows at a community health clinic**
>
> Three Rivers Community Health was about to buy a reminder platform to fix missed appointments. My research showed that patients already knew about the appointments they were missing. The board did not approve the platform. The pilot I designed in its place was frozen by a spending freeze five days before it was due to start, and it has not run.

It asked which interview count was right, kept the 15% as a target, left out a patient's health details, and built the story on what the research changed.

Each example folder also has a `transcript.md` with what the skill asked and the source table it handed back.

## How it works

1. **Reads first.** Every file in the folder, including the chat export and the CSV. It prefers the newest version of a document and skips anything unrelated.
2. **Builds an evidence ledger.** Each fact gets a source file. Each number gets a label: confirmed, conflicting, target, unsourced or missing.
3. **Asks only for the gaps.** Up to five questions, such as which of two numbers is right, or what you did yourself when the notes say "we". If the files answer everything, it asks nothing.
4. **Drafts in the format that fits.** Ten story formats, chosen by audience and project type. You can name one yourself.
5. **Checks and hands over.** The case study is saved as `case-study.md`. You get a source table for every number and a list of open items.

What it will not do:

- Invent a number, a quote, a team size or a date
- Turn a goal into a result
- Claim team work as yours
- Name a client when the folder has an NDA note
- Write your reflection for you

## What is new in version 2

| | Version 1 | Version 2 |
|---|---|---|
| Starts with | Seven intake questions | Reading your folder |
| Questions | Always seven | Only what the files cannot answer, five at most |
| Numbers | "Never invent numbers" | Every number labelled and traced to a file |
| Conflicting sources | Not handled | Flagged and asked about |
| Confidential work | Not handled | Anonymised by default when the folder says so |
| No measurable result | Not handled | Written honestly, around decisions and influence |
| Install | `git clone` into a folder | One command, as a plugin |

## Story formats

| Format | Best for |
|---|---|
| Default Six-Part | Portfolio pages, interview walkthroughs |
| STAR | Recruiter skims, interview answers |
| Before / After / Bridge | Redesigns and migrations |
| Problem, Solution, Impact | Research and strategy work |
| Pyramid Principle | Executive readouts |
| Decision Log | Design systems, platforms, cancelled work |
| Hero's Journey | Long portfolio pieces, blog posts |
| Three-Act | Conference talks |
| Pixar | Decks and talks |
| Jobs-to-be-Done | Work whose value is a change in behaviour |

```
/case-study:case-study write this up as STAR for a recruiter
```

## Install

Needs [Claude Code](https://code.claude.com/docs) 2.1.292 or later.

```bash
claude plugin install case-study --marketplace SonwaneyY/portfolio-case-study-generator
```

Or from inside a Claude Code session:

```
/plugin install case-study --marketplace SonwaneyY/portfolio-case-study-generator
```

### Upgrading from version 1

Version 1 was cloned into `~/.claude/skills/case-study`. Delete that folder, then run the install command above. The files moved, so `git pull` in the old folder will not work.

### Without the plugin system

Copy the `skills/case-study` folder into `~/.claude/skills/`. The skill is then available as `/case-study`.

## Usage

Open the project folder in Claude Code and run:

```
/case-study:case-study
```

You can also just ask: "write a case study from this folder". Add what you already know:

```
/case-study:case-study this is for a hiring manager at a fintech, keep the client anonymous
```

No folder? Paste your notes into the chat and run the same command.

For better results, copy [`project-template.md`](skills/case-study/references/project-template.md) into your folder as `PROJECT.md` and fill in what you can. The skill reads it first.

## What is in the repo

| Path | Purpose |
|---|---|
| `skills/case-study/SKILL.md` | The skill: the five steps, the formats and the writing rules |
| `skills/case-study/references/` | Tone examples, a portfolio guide, a slide template and the `PROJECT.md` template |
| `examples/` | Three messy input folders, the case studies written from them, and the transcripts |
| `.claude-plugin/` | Plugin and marketplace manifests |

## Contributing

Issues and pull requests are welcome. The most useful contribution is a messy folder the skill handled badly.

## License

MIT
