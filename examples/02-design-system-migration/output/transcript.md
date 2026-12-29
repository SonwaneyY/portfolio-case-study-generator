# Session transcript

Unedited replies from the skill for this folder.

## Prompt

> /case-study:case-study write a case study from this folder. I'm at my desk, so ask me if you need anything.

## Reply 1

I've read everything in the folder and have five questions before I draft.

## What I found

- **Project:** Keel, a design system for a freight company's 6 web apps (212 screens, 19 product teams, 11 years of accumulated UI). It ran from kickoff on 4 March 2025 to the end of your contract on 30 September 2025.
- **Role:** You were on contract through an agency, working with two people from the client's platform team. The files show you ran the UI audit alone, proposed tokens-first, made the naming and dark-mode calls, and prototyped the date picker with the platform designer or engineer.
- **Strongest outcome (Confirmed, `adoption.csv`):** By September 2025, 14 of 19 teams were on tokens and 11 of 19 were using at least one component, up from 3 and 0 in April.
- **Other confirmed results (meeting notes):** 23 greys became 6. 9 date pickers became 1 across booking, tracking and billing. There were 11 components by 10 June.
- **Decisions at the heart of the story:**
  - Tokens as CSS variables before components, over a React library that would have left 4 of 6 apps out on day one.
  - Semantic token names plus a lookup page, over literal names.
  - A web-component wrapper for the Angular 12 apps, over a rewrite estimated at 5 months for 2 teams.
  - No dark mode in v1.
- **Targets, not results:** The February proposal promised 40% faster delivery, 100% adoption and WCAG 2.2 AA everywhere. None was hit, and speed was never measured. I'll state adoption against the 100% goal and say delivery speed was not measured.
- **Confidentiality:** The NDA reminder bars naming the client or giving commercial figures. I'll call the client "a European freight and logistics company", drop the fee, and refer to everyone by role.
- **Not read:** The handover deck is an 8-byte stub, not a real file. The Figma files and the accessibility report are not in the folder.

## What I recommend

- **Audience:** A hiring manager reading a portfolio page, since nothing in the folder names one.
- **Format:** Default Six-Part, with the Process section written as the four decisions. There is a measured outcome to open with, and the decisions carry the story.
- **Length:** 600 to 900 words.

## What I need

1. **Confidentiality.** Can I keep the name "Keel" and the agency's name? Can the two screenshots (`token-lookup-page.png`, `audit/buttons-wall.png`) be shown, or do they need client sign-off first?
2. **Your role.** What was your title, and who built the tokens and components? The notes say "we" for the build, apart from the date picker prototype.
3. **Contrast result.** Your scratch note says 8 of the 61 failing screens still fail after tokens, all in the unmigrated admin app. Do you stand behind that, and when and with what tool was the re-check run? It appears nowhere else.
4. **State at handover.** The component count stops at 11 in June. Was there a final count by 30 September, or anything else in the real handover deck I should use?
5. **Reflection.** What would you do differently? Your notes don't say, and I won't write one for you.

## Answer

> My title was Lead Product Designer (contract). I designed the tokens and the lookup page. Priyanka wrote the CSS, Jonas and Priyanka built the web components. Don't use the name Keel or the screenshots. The counts are fine. Keep the proposal targets as goals but no percentages. The contrast re-check was axe, I ran it the last week of September, my own measurement. Still 11 components at handover. What I'd do differently: get the admin app in scope from day one, and refuse to sign up to a speed target nobody can measure. Nothing else has changed.

## Reply 2

The case study is saved as `case-study.md` in the project folder. It runs about 900 words in the Default Six-Part format and contains no client name, system name, colleague names, fee or percentages.

## Sources

| Claim | Source | Label |
|---|---|---|
| 14 of 19 teams on tokens and 11 of 19 using a component by September 2025, up from 3 and 0 in April | `adoption.csv` | Confirmed |
| 6 apps, 19 teams, 11 years | `old/proposal_v1.md` | Confirmed |
| 212 screens, 47 button styles, 23 greys, 9 date pickers, 3 icon sets, frameworks per app | `audit/ui-audit.md` | Confirmed |
| 61 of 212 screens failed contrast (external consultant, 2 days) | `audit/ui-audit.md`; her report is not in the folder | Confirmed second-hand |
| 8 of those 61 still fail, all in admin (axe, last week of September) | `scratch.md` and your answer | Your own measurement |
| Two earlier attempts failed, and why | `2025-03-04 kickoff.md` | Confirmed |
| Tokens-first over a React library that left 4 of 6 apps out | `2025-03-04 kickoff.md` | Confirmed |
| 23 greys to 6; tokens v1 in booking and billing by 22 April | `2025-04-22 token debate.md` | Confirmed |
| Naming, dark mode and web-component decisions; rewrite estimated at 5 months for 2 teams | `2025-04-22 token debate.md` | Confirmed |
| 9 date pickers to 1 in booking, tracking and billing; 11 components by 10 June | `2025-06-10 steering.md` | Confirmed |
| 11 components at handover | Your answer | Unsourced, yours |
| Date picker ticket about 3 days, swap took 1 day | `2025-06-10 steering.md` | One data point, written as such |
| Head of engineering and billing lead quotes | `quotes.txt`, `2025-06-10 steering.md` | Confirmed |
| Two of the five non-adopting teams build the native driver app | `scratch.md` | Your own note |
| Proposal goals (speed, full adoption, WCAG 2.2 AA) | `old/proposal_v1.md` | Target, written as goals |
| Title and the split of who designed and who built | Your answer | Unsourced, yours |

## Open items

- **`[VISUAL NEEDED]` audit illustration:** a redrawn, non-client image such as the 23 greys side by side.
- **`[VISUAL NEEDED]` adoption chart:** a line chart of the monthly figures, April to September 2025.
- **Held back for confidentiality:** the client's name, the system name, the fee, both screenshots, and all colleague names (roles only).
- **Agency name:** you didn't say whether it could be used, so the draft says "through an agency".
- **Two quotes from client staff:** they are attributed by role only. Check whether the client needs to approve them before you publish.
- **Region:** I left "European" out of the client description, because only the fee's currency suggested it.
- **"Faster UI delivery":** the goal is in the draft without its figure, as you asked.

I can build the adoption chart from `adoption.csv` next, or cut this to a 300-word recruiter version.
