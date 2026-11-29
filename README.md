# TruthLoop for Breltz Bags

Prototype for the Hawky.ai PM / FDE assignment. Breltz is the fictional client from the discovery call transcript.

Live prototype: https://madhubala-06.github.io/breltz-truthloop/

## The problem I found

Breltz thinks it has a returns problem (around 30%). Two things changed how I saw it:

- That 30% mixes two things. RTO (COD parcels refused at the door) and real returns after delivery. They have different causes, so I treat them separately.
- 75 to 80% of returned Commuter bags come back unused with tags on. So it's not quality. People open the box and it isn't the bag they expected.

When I followed that, most of the wrong expectations come from Breltz's own ads and listings: the "fits up to 16-inch" text on a 15.6 inch bag, Riya's video with a small laptop and a wide shot, filtered colour reels, and a Myntra listing that still shows the old bag. On top of that, ads are scaled on Meta ROAS, and Meta never hears about returns, so the ads that overpromise look like the best ones and get more budget.

More detail is in the one page process note I submitted with the form.

## Why this workflow

I didn't want another returns dashboard that someone has to read and act on later. Breltz makes new creatives every week and approves them on WhatsApp, so the useful moment is before an ad goes out and when deciding where budget goes. TruthLoop is a loop:

1. Check every promise (ads and listings) against the real product before it goes live.
2. Fix it, keeping what works (the hook).
3. Learn from what came back after delivery: ROAS on order day vs ROAS after returns.
4. Decide: scale, revise or pause, with the reasons shown. A person approves.

The prototype follows one creative (Riya's video) through all four steps, then shows the same check on listings and on the customer's return form.

## How the logic would work

AI is used only where a rule can't do the job. Rules are used where a number or a spec gives a clear answer, so results are easy to check.

| Step | Done by |
|---|---|
| Read the ad: claims, what's shown, laptop size, who's in it | AI (video and image understanding) |
| Collect facts: product sheet, orders by creator code and UTM, returns sheet, Freshdesk tickets | Data lookup, joined on order ID |
| Compare promise with product (for example 16 inch claim vs 15.6 inch spec) | Rule |
| Sort free text complaints into clear reasons | AI |
| Suggest corrected copy and shots | AI, a person approves |
| Recommend scale, revise or pause using ROAS after returns and Breltz's own 3x / 1.8x lines | Rule, a person approves |

ROAS after returns = order value of the bags kept, minus reverse pickup (140 to 180 rupees each) and the loss on bags sold as seconds, divided by ad spend.

## What is simulated

Everything in the prototype is a static front end with sample data. There's no backend and no real AI call. The numbers inside the screens (for example 34% returned, 2.9x after returns, 23 tickets) are made up to show the flow. The numbers in the process note are the real ones from the call.

## How I'd check the recommendations are useful

- Flags vs reality: compare TruthLoop's flags with what the product team confirms, and with the return reasons that come in later. Track how often a flag was right.
- Complaint sorting: have someone label a sample of tickets by hand and compare.
- Decisions: every revise or pause is run as a test (fixed vs original), judged on money kept, not orders.
- Business level: website returns from 21 to 22% to under 12% in two quarters, margin back to 18%, and conversion not dropping.

Things that could go wrong: guessing size from a video is a judgement call, so it always shows a confidence level and needs a person. Attribution is incomplete (only about 40% of orders have a proper UTM), so creator codes and order IDs matter a lot, and some returns will stay unlinked.

## What I'd build next

1. Week 1, no software: fix the ad text and the Myntra listing, add a size picture on the website, join the returns sheet with Shopify on order ID.
2. The order to return join and the ROAS after returns view (this alone answers Sneha's question).
3. The new return form, so reasons are clear from day one.
4. The pre-launch claim check, wired into the agency approval step.
5. Sending refund events back to Meta so its algorithm stops favouring ads that bring returns.

Madhubala Esakkipandi
