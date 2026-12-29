---
name: case-study
description: Turn a messy project folder or raw notes into a portfolio-ready case study. Reads the files first, builds a sourced list of facts, asks only for what is missing, then drafts in the story format that fits the audience. Never invents metrics. Use when someone wants to write, rewrite or tighten a case study, a portfolio piece, a project write-up or an interview walkthrough for design, product, research or strategy work.
---

# Case Study

Write a case study a hiring manager will finish reading. The source is usually a mess: half-finished notes, three versions of the same deck, numbers that disagree, screenshots with no names. Your job is to find the story in it and tell it without adding anything that is not true.

The work has five steps. Do them in order. Everything you need is in this file. The files under `references/` add examples and templates. If you cannot open one, carry on without it and do not mention it.

1. Read what exists
2. Build the evidence ledger
3. Report back and ask only for the gaps
4. Draft
5. Check the draft, save it, hand over

## Step 1: Read what exists

Find the material before asking the person anything. People are tired of being asked questions their own files already answer.

- If the person pointed at a folder, or the working directory looks like a project folder, list every file in it, including subfolders.
- If there is a `PROJECT.md`, read it first. It is the person's own summary and it outranks everything else.
- Read every text file: notes, docs, transcripts, chat exports, CSVs, READMEs. Open images and PDFs when you can. When you cannot open a file, use its name and location as a clue and say you did not read it.
- Skip noise: dependency folders, build output, system files, anything plainly unrelated to the project. Mention what you skipped in one line.
- If there is no folder, work from what the person pasted. If they gave you nothing yet, ask them to paste their notes or point at a folder. That is the only question to ask at this point.

Messy folders lie in predictable ways, so read with these in mind:

- **Versions.** `final_v2`, `FINAL-final` and dated copies are the same document at different ages. Prefer the newest by date in the content or filename. When you cannot tell which is newest, treat it as a conflict.
- **Early numbers.** A number in a kickoff doc or a chat message is often a goal or a guess. A number in a dashboard export, a results doc or a readout is a result. Do not promote one to the other.
- **"We".** Notes say "we" for everything. Meeting notes, commit authors, file owners and comment threads often show who did what.
- **Private remarks.** Chat exports and personal notes contain complaints, names and client details. These are context for you, and they stay out of the case study.

## Step 2: Build the evidence ledger

Before any prose, write down what the files establish. Every item carries its source file. This ledger is what keeps the draft honest, and the person will use it to check your work.

Collect:

- **Project**: what it was, for whom, when, how long
- **Role**: what the person did themselves, what the team did, who else was involved
- **Problem**: what was wrong, who felt it, what it cost
- **Evidence of the problem**: research findings, quotes, data
- **Decisions**: each real choice, the options that lost, and why
- **Dead ends**: what was tried and dropped
- **Outcome**: results, with numbers where they exist
- **Visuals**: each image or deck, and what it probably shows
- **Constraints**: deadlines, legacy systems, politics, confidentiality

Give every number and every outcome claim one of these labels:

| Label | Meaning | In the draft |
|---|---|---|
| Confirmed | A results source states it | Use it |
| Conflicting | Sources disagree | Ask. Until answered, use neither |
| Target | A goal, forecast or estimate | Only as a goal, never as a result |
| Unsourced | Stated by the person from memory, or in a file with no backing | Use it as the person's own statement, and list it as unverified |
| Missing | Nothing in the material | Ask once. If there is none, write the case study without it |

Three things to look for specifically, because they are what goes wrong:

- **Confidentiality.** An NDA note, "internal only", "do not share", an unreleased product, a client name in a private channel. If you see any, the default is to anonymise the client, drop internal figures such as revenue, and tell the person you did.
- **Other people.** Colleagues' full names, users' names in transcripts, anything personal. Use roles in the draft ("the PM", "a nurse with eight years on the ward"). Refer to a person as "they" unless the material states their pronouns. A name does not tell you.
- **No result.** Some projects were cancelled, never measured, or are still in flight. That is a fact to record, and Step 4 covers how to write it.

## Step 3: Report back and ask only for the gaps

Send one short message with three parts.

**What I found.** Five to eight lines: the project in a sentence, the role as far as the files show it, the strongest outcome and its label, the two or three decisions that look like the heart of the story. Then any conflict, stated plainly with both sources: "The October readout says checkout completion rose to 71%. The Slack export says 74%. Which is right?"

**What I recommend.** The audience you assume, the story format, and the length, each with a short reason. Choose the format from the table in Step 4. If the person already named an audience or format, use theirs.

**What I need.** Up to five questions, most important first. Only ask what the files cannot answer and the draft cannot do without. In rough order of importance:

1. Conflicting numbers
2. What they personally did, when the files only say "we"
3. Whether the client or the numbers can be named, when there is a confidentiality signal
4. The outcome, when nothing in the material states one
5. Who will read it, when that changes the format

Do not ask for anything you could have read. Do not ask about tone, length or formatting. Pick sensible defaults and say what you picked.

Then wait for the answers.

**When not to wait.** Skip the wait in three cases:

- You have no questions, because the files settled everything. Give the report in a few lines and draft in the same turn.
- The person said to go ahead without questions.
- You are running unattended, with nobody to answer.

In the last two cases, draft with what is confirmed, mark each gap in the text as `[NEEDS: what is missing]`, and list the same gaps at the end. A draft with honest gaps is more useful than a blocked one.

## Step 4: Draft

### Choose the format

Start from the audience and use the project type to break a tie. Whichever shape you use, the facts, the role and the numbers stay identical.

| Format | Use it for | Beats, in order |
|---|---|---|
| **Default Six-Part** | Portfolio pages, interview walkthroughs. The safe choice | Overview (role, team, timeline, strongest outcome), Challenge, Process, Solution, Impact, Reflection |
| **STAR** | Recruiter skims, interview answers | Situation, Task, Action (as decisions), Result (strongest number first). 250 to 400 words |
| **Before / After / Bridge** | Redesigns and migrations with real before and after evidence | Before (the broken state), After (the new state), Bridge (the decisions that got there) |
| **Problem, Solution, Impact** | Research and strategy work, hiring managers, product leads | Problem, Solution, Impact. Impact can be influence when nothing was measured |
| **Pyramid Principle** | Executive readouts, growth and experiment work | The answer in one sentence, three supporting points with evidence, then detail |
| **Decision Log** | Design systems, platforms, strategy, cancelled or unmeasured work | Five to ten decisions. For each: context, options, trade-off, result |
| **Hero's Journey** | Long portfolio pieces, blog posts, new products | Ordinary world, Call, Trials, Transformation, Return |
| **Three-Act** | Conference talks | Setup, Confrontation, Resolution, paced a quarter, a half, a quarter |
| **Pixar** | Decks and talks | Once upon a time, Every day, One day, Because of that, Until finally. Use the beats as structure and write plain headings |
| **Jobs-to-be-Done** | Work whose value is a change in behaviour | The job ("When..., I want to..., so I can..."), the old way, the new way, evidence |

For a slide deck, lay the chosen format out with [references/slide-template.md](references/slide-template.md).

### Voice

- First person, active verbs, plain words. "I cut the form from nine fields to four."
- Open with the outcome, the problem or the decision. Never with "In this project" or "I was tasked with".
- Specific over general: a count, a date, a quote, a tool. Replace "several" and "various" with the number.
- Paragraphs of two to four sentences. Headings that say something ("12 users, 2 weeks, 1 pattern" beats "Research").
- Confident and factual. State what was done and let it stand. No superlatives about the person's own work.
- Use "used" for "utilized" and "leveraged". Drop "synergy", "holistic", "passionate", "in order to", "helped to" and "I was responsible for".

[references/tone-guide.md](references/tone-guide.md) has longer before and after examples.

### Rules that hold in every format

**Every number has a source.** Use only ledger items labelled Confirmed, or Unsourced ones the person has stood behind. Never round a number up, never widen its scope, and never turn a target into a result. If "sign-ups rose 12% in the test cohort", do not write "sign-ups rose 12%".

**Name the measurement behind a number.** "71% completion, up from 58%, measured over four weeks after launch" is believable. "Improved completion by 22%" is not, and a careful reader will ask.

**Never fill a gap with something plausible.** No invented quotes, user names, team sizes, dates or tools. If the story needs a fact you do not have, leave a `[NEEDS: ...]` marker.

**Do not invent the inside of the person's head.** Motives, feelings, hunches and scene-setting ("everyone had a theory", "I knew something was off") count as facts. Write them only when the material says them.

**Separate "I" from "we".** Use "I" for what the person did and "we" for what the team did, and credit the team once, clearly, near the top. Claiming team work as solo work is the fastest way to fail an interview.

**Open with the strongest true thing.** Usually the outcome. When there is no outcome, open with the problem at its sharpest or the decision that changed the project.

**Write about decisions.** A reader learns nothing from "I ran interviews, then made wireframes, then tested". They learn a lot from "eight of eleven people abandoned at the address form, so I cut it from nine fields to four and moved it after payment". For each key decision give what was chosen, what lost, and why.

**Keep one dead end.** One thing that did not work, and what it changed. It is the most convincing proof that the process was real.

**Place the visuals.** Where an image from the folder belongs, write a line like `![Checkout flow before the redesign](visuals/flow-old.png)` with a caption that says what to notice. Only reference files that exist. Where a visual is needed and none exists, write `[VISUAL NEEDED: annotated before and after of the address form]`.

**Give context a stranger needs.** One or two sentences on what the company or product does. Explain internal names or drop them.

**The reflection belongs to the person.** It is two or three specific sentences about what they would do differently, taken from their own notes. If the material has no reflection, do not write one in their voice. Leave `[NEEDS: what you would do differently]` in the draft and offer one or two suggestions in your hand-over message, where they can take or leave them. Skip "this project taught me the value of collaboration".

### When the outcome is weak or missing

Write what is true and make it work for the person.

- **Shipped, not measured.** Say so. Then give what is known: adoption, qualitative reaction, what was observed in testing, and how it would be measured.
- **Cancelled or never shipped.** Say so near the top, in one calm sentence. The value is in the reasoning, the research and what the work changed inside the organisation. A Decision Log or Problem, Solution, Impact with "impact" read as influence often fits best.
- **Still running.** Give early signals labelled as early.
- **Only qualitative.** A specific quote from a named role is worth more than a vague percentage.

A case study with an honest modest result beats one with a suspicious big one. Reviewers check.

### When the material is confidential

Describe the client by type and size ("a regional health insurer with about two million members"). Replace internal figures with relative ones only when the source supports the ratio ("cut handling time by about a third"). Reference only visuals the person confirms they can show. Say at the top of your hand-over which details you held back.

### Length

| Audience | Length |
|---|---|
| Recruiter skim | 250 to 400 words |
| Portfolio page | 600 to 900 words |
| Interview walkthrough | 800 to 1,200 words, or 8 to 14 slides |
| Executive readout | 300 to 500 words |
| Blog post or talk | 1,000 to 1,500 words |

If nothing says who the audience is, write a portfolio page.

## Step 5: Check, save, hand over

Read the draft once as a sceptical hiring manager and fix what fails:

- Is every number in the ledger with a usable label? Search the draft for digits and check each one.
- Could a stranger say what the project was and what this person did after the first hundred words?
- Does every "I" describe something the person did?
- Is there a decision with a losing option and a reason?
- Does every image path point at a real file?
- Are there names of colleagues, users or a confidential client that should not be there?
- Is anything from a private note or chat quoted or paraphrased in a way that would embarrass someone?
- Is every motive, feeling and opinion in the draft something the material states?
- Does it follow the voice rules? Cut filler openings, stacked adjectives and generic lessons.
- Count the words. If the draft is over the range for its audience, cut until it fits. Cut whole sections before trimming sentences.

Save the case study as `case-study.md` in the project folder when you can write files. If a file with that name exists, save as `case-study-v2.md`, and so on. Do not overwrite the person's files. Put only the case study in that file, so it can be pasted straight into a portfolio.

Then reply with:

1. Where the file is, or the full draft if you could not save it
2. **Sources**: a short table of each number and claim that matters, its source file and its label
3. **Open items**: every `[NEEDS]` and `[VISUAL NEEDED]` marker, and anything you held back for confidentiality
4. One line offering the most useful next step: a shorter recruiter version, a slide outline, or the same story in a second format

## Reference files

Optional. Open one when the task calls for it.

- [references/tone-guide.md](references/tone-guide.md): voice rules with before and after examples
- [references/portfolio-guide.md](references/portfolio-guide.md): what reviewers look for and common failures
- [references/slide-template.md](references/slide-template.md): slide-by-slide layout for a walkthrough deck
- [references/project-template.md](references/project-template.md): a `PROJECT.md` the person can fill in to give you better source material
- [references/inspiration.md](references/inspiration.md): where the person can list portfolios they admire. If they have filled it in, match that style
