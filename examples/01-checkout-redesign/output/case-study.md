# Fernwood mobile checkout: completion from 58.2% to 71.4%

## Overview

Mobile checkout completion at Fernwood rose from 58.2% to 71.4%, comparing the four weeks before launch with the four weeks after full rollout. The median time from starting checkout to placing an order fell from 3m 48s to 2m 05s.

Fernwood sells houseplants and pots online in the UK. When the project started in August 2025, 68% of sessions were on mobile, but mobile converted at roughly half the rate of desktop. The goal was 70% mobile checkout completion by the end of Q4.

I was the designer on a team of five: a PM, two engineers (one a contractor) and a part-time content designer. I ran the usability sessions, designed the flows and the address form, built the prototype and wrote the results readout for leadership. An engineer built the payment sheet integration, and the content designer rewrote the error messages. Kickoff to launch took seven weeks.

## 8 of 11 people never reached payment

I ran 11 usability sessions of 20 minutes each, 9 remote and 2 in the Bristol shop. The task: buy a monstera and a pot on your own phone, stopping before you pay.

Eight people did not reach the payment step. Seven of those eight got stuck on the address form, which had nine fields on mobile. The postcode field rejected a space. The keyboard covered the continue button. Autofill put a whole address into line one. Two people hit the forced account creation step, and one of them left there.

> "I just want a plant, I'm not applying for a mortgage."
> A participant who gave up at the "county" field

![The old checkout flow](visuals/flow-old.png)
*The old flow: account, then a nine-field address form, then delivery, then payment.*

## The one-page checkout I built and dropped

My first idea was to put everything on one screen. I built a prototype and tested it with 5 people. Four of them never saw the order summary, because it sat below the fold, and two thought they had been charged twice. I dropped it and went back to steps.

![One-page checkout prototype](<visuals/Screenshot 2025-09-14 at 10.32.11.png>)
*The one-page prototype. The order summary is below the fold, where four of five testers missed it.*

## Four decisions

**Address after payment.** Apple Pay and Google Pay hand over a delivery address with the payment, so I moved the payment sheet ahead of the address step. People who pay that way no longer type an address at all.

![Whiteboard of step order options](visuals/IMG_4471.jpg)
*The step orders we considered before settling on payment first.*

**Nine fields to four.** For everyone else, I cut the address form from nine fields to four and added a postcode lookup. The content designer rewrote the error messages to say what to do next: "That postcode doesn't look right. Try it without the space?"

![The new address form](visuals/address-form-v3.png)
*Postcode lookup plus four fields.*

**Guest checkout by default.** The old flow forced an account, and marketing wanted to keep it that way. I pushed for guest checkout. The compromise we shipped is guest by default, with a "save my details" checkbox on the confirmation screen, after the order is placed.

**A confirmation screen that answers the question.** Customers kept emailing to ask whether their order had gone through, and one participant asked the same thing after a test order. The new screen shows the order number in large type and states that the confirmation email has been sent.

![The new confirmation screen](visuals/confirmation-new.png)
*Order number first, then the email-sent state.*

## Results after four weeks

We launched on 6 October 2025 with the payment sheet behind a flag for 10% of traffic, and went to 100% on 13 October. An early read after two days showed 74%, but it covered only that 10% cohort, so I kept it out of the board update. For the readout I waited for four full weeks at 100%, to compare like with like against September.

| Mobile metric | 4 weeks before launch (8 Sep to 5 Oct) | 4 weeks after full rollout (13 Oct to 9 Nov) |
|---|---|---|
| Checkout completion (started checkout to order placed) | 58.2% | 71.4% |
| Median time, checkout start to order placed | 3m 48s | 2m 05s |
| "Did my order go through" support tickets | 212 | 131 |
| Average order value | £41.80 | £41.20 |

Average order value stayed flat, which we expected. Desktop, which we did not change, was unchanged. I left revenue out of the readout on purpose: October includes a seasonal uplift and we had not separated it out.

Guest checkout had a cost. Every order used to create an account. After launch, 31% of customers chose to save their details on the confirmation screen.

After the readout, the CEO asked whether we could do the same to the basket page.

## What I would do differently

I would read the support tickets before the research, not after. The "did my order go through" problem was sitting right there in the tickets.

I also never tested properly with screen reader users. I did a pass with VoiceOver myself, which is not the same as watching people who rely on it.
