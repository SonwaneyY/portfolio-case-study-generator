# A design system that 14 of 19 teams adopted, after two that nobody used

In seven months, 14 of a freight company's 19 product teams moved onto a shared set of design tokens, and 11 of them were using at least one shared component. The company had tried to build a design system twice before. Both times the result was a Figma library that no team picked up.

**Role:** Lead Product Designer (contract, through an agency)
**Team:** me and two people from the client's platform team
**Timeline:** March to September 2025
**Client:** a freight company, anonymised under NDA

I ran the UI audit, set the adoption strategy, and designed the tokens and the token lookup page. One platform colleague wrote the token CSS, and the two of them built the web components.

## 6 apps, 212 screens, 47 button styles

The company runs six web apps: booking, tracking, customs documents, a driver app, billing and admin. Nineteen product teams had built them over 11 years.

In March 2025 I went through all six apps and captured 212 screens. I counted 47 distinct button styles, 23 greys, 3 icon sets and 9 date pickers, of which 4 were home-grown and 5 came from different libraries. An external accessibility consultant ran a separate two-day spot check and found that 61 of the 212 screens failed contrast.

The apps did not share a framework. Booking and tracking were Angular 12, billing was React, the driver app was React Native, and admin was server-rendered. At kickoff, team leads said this was why the earlier attempts failed: the components did not match their framework, so adopting them meant rebuilding everything.

[VISUAL NEEDED: a redrawn, non-client illustration of the audit, such as the 23 greys side by side]

## Four decisions

**Tokens before components.** A platform colleague wanted to start with a React component library, because billing was React. That would have left four of the six apps out on day one. I proposed starting with colour, type and spacing tokens as CSS variables, which every app could take whatever its framework. We went with tokens and agreed to revisit components in May. Tokens v1 shipped to booking and billing by 22 April and took 23 greys down to 6.

**Semantic names, with a lookup page.** Two team leads wanted literal token names such as `grey-200`, because they could read them. A platform colleague wanted semantic names such as `text-muted`. Literal names were how the company had arrived at 23 greys, so I chose semantic names and designed a lookup page that shows the literal value behind each one. The leads accepted the naming after seeing the page. The billing lead said later: "I was a no in March. The lookup page is what got me."

**Web components for the Angular apps.** We had three options for booking and tracking: rewrite their UI in new components, which a platform colleague estimated at five months for two teams; wrap the new components as web components so Angular 12 could use them without a rewrite; or leave those apps on tokens only. We chose the wrapper and started with the date picker, the worst offender. By 10 June one date picker was live in booking, tracking and billing in place of the 9, and the system had 11 components.

**No dark mode in v1.** The customs team asked for it. I said no, because it would double the QA surface and nobody had budget for that. It was logged for v2. The customs lead was still asking for it in September.

## What changed

Adoption was tracked monthly per team, at the head of engineering's request.

| | April 2025 | September 2025 |
|---|---|---|
| Teams on tokens | 3 of 19 | 14 of 19 |
| Teams using at least one component | 0 of 19 | 11 of 19 |

[VISUAL NEEDED: line chart of the monthly adoption figures, April to September 2025]

On 3 June a focus ring fix shipped through the tokens. The head of engineering said: "This is the first time a design change went out to every app on the same day."

In the last week of September I re-ran an automated contrast check with axe on the 61 screens that had failed. Eight still failed. All eight are in the admin app, which was not migrated.

The billing lead reported that a broken date picker used to cost their team about three days per ticket, and that swapping in the shared one took one day. That is a single data point.

## What did not land

The original proposal set three goals: faster UI delivery, adoption by every team within six months, and WCAG 2.2 AA across all apps. None was fully met.

Five teams were on nothing at handover. Two of them build the driver app, which is native and was out of scope. Delivery speed was never measured, because the company had no clean cycle-time data per team. The admin app still fails contrast on eight screens.

The system had 11 components when my contract ended on 30 September, and a platform colleague took over as its owner.

## What I would do differently

I would get the admin app in scope from day one. It is where every remaining contrast failure sits. And I would refuse to sign up to a speed target that nobody can measure.
