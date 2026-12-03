# Phase 8: Presenting the findings

Phase 8 added no new analysis. It turned the results into three documents: the README (for recruiters and reviewers), `reports/findings_memo.md` (for a business reader) and `docs/numbers_trace.md` (proof that every figure comes from an output file). All numbers below are traced in `docs/numbers_trace.md`.

## 1. How to present findings

- **Answer first, method last.** A manager reads the top of the page and decides whether to read on. So the README opens with the question, the answer and the dashboard; how I did it comes further down.
- **Lead with the decision, not the chart.** "Run a second-purchase campaign for 14,533 customers" is something a reader can act on. "The cohort grid is mostly below 0.5%" is not, until you say what it means.
- **Separate facts from estimates.** Counts and rates (62.42% vs 9.25% bad reviews) are facts about the data. Figures like 3,391.2 excess bad reviews or the campaign revenue are ESTIMATES that rest on assumptions. Label them and state the assumptions next to them, every time.
- **Say what you tested and didn't find.** Rejected ideas (state differences, lateness → repeat buying) show the analysis was honest and stop the reader from acting on them.
- **Exact numbers, traced.** Every number in the documents is copied from an output, not remembered. If I couldn't trace one, I removed it. This is why "~30% of revenue" became 29.48%, and why "mostly in the 30–90 day window" was dropped: the output (`q05_02`) does not say that.

## 2. The memo structure

| Section | What it does | Our example |
|---|---|---|
| Header (To / From / Date / Subject) | Says who it is for and what it is about | Head of Growth; "Why customers buy only once, and what to fix first" |
| Summary (3 sentences) | The whole memo for someone who reads nothing else | Repeat buying is 1.98%; re-engage high-value one-timers; lateness drives bad reviews |
| What I found | The evidence, with numbers | 5 points |
| What I recommend | Prioritised actions, each with a metric to track and an ESTIMATE with assumptions | Campaign, SP → RJ delivery, seller SLA |
| What I tested and did not find | Ideas the reader should not act on | State repeat rates, lateness → repeat, freight share |
| Limitations | How far the evidence goes | Observational data, estimates, distance proxy, data ends Aug 2018 |
| Next steps | How to turn estimates into measurements | A/B test, Feb–Mar 2018 spike, SLA follow-up |

The order is a pyramid: conclusion first, then support, then caveats. Each recommendation names a metric to track because a recommendation with no way to check it can't be judged afterwards.

## 3. "Walk me through your recommendations": a model answer

Keep it to about a minute, in this order: **problem → what I found → what to do → how we'd know it worked → what I'm unsure of.**

> "Olist's problem is that almost nobody comes back: 97.85% of customers never order again on a later day, and only 1.98% return within 180 days. My first guess was that bad first experiences, like late deliveries, drive people away. The data didn't support that. Even 5-star customers repeat at about 2%, and a regression on everything about the first order explains about 1% of who returns. So retention is structural, and the fix is active re-engagement.
>
> My first recommendation is a second-purchase campaign for the 14,533 'Promising high-value one-timers', who hold 29.48% of product revenue, contacting them between day 30 and day 90. I'd run it as an A/B test with a hold-out group, because the conversion rate is the big unknown. My revenue figures at 1%, 2% and 5% conversion are estimates, not forecasts.
>
> Second, delivery reliability, but for reputation, not retention. Late orders get bad reviews 62.42% of the time against 9.25% on time. The damage is concentrated: the SP → RJ route alone carries about 21% of the excess bad reviews, so that's where I'd start, and then agree a delivery SLA with the 20 sellers who account for about a quarter.
>
> What I'm not sure about: this is observational data, so the review link is an association, and I can't rule out a small effect of lateness on repeat buying. The power analysis says the data could only detect a gap of about 0.6 percentage points."

Tips: if they interrupt, go deeper on the part they asked about. If they ask "why not X?", answer with what you tested ("I tested state differences; they don't survive the Holm correction").

## 4. Interview questions

**1. Why did you write a separate memo when you already have a dashboard?**
They serve different readers. The dashboard lets someone explore; the memo makes a case and asks for a decision. A Head of Growth wants three actions and their cost of being wrong, in one page, without clicking anything.

**2. How do you make sure the numbers in your report are right?**
Every figure is copied from a query or notebook output, and `docs/numbers_trace.md` lists each one with its file, row, column and exact value. A small script re-read every cited cell and checked that every number in the README and memo appears in the trace. Rounded figures are flagged, for example 3,391.2 written as "about 3,391".

**3. Your campaign estimate says R$26,130.33 at 2% conversion. How confident are you?**
Not very, and I say so. The 2% is an assumption, not a measurement; the R$89.90 per second visit is the median of all repeat customers, not just high-value ones; it's product revenue, not margin; and campaign cost isn't included. That's why the first next step is an A/B test to measure the real conversion rate.

**4. Why is delivery reliability a recommendation if lateness doesn't affect repeat buying?**
Because it affects reviews, strongly: 62.42% vs 9.25% bad-review rate. Bad reviews are public and hurt every seller on the platform, so it's a reputation lever, not a retention lever. I kept the two arguments separate on purpose.

**5. Why prioritise SP → RJ over, say, the states with the highest late rate?**
Because it is where most of the damage is. SP → RJ carries 714.2 excess bad reviews, 21.06% of the national total (ESTIMATE). A small state can have a high late rate but few orders, so fixing it moves the total much less.

**6. What would you do differently with more time or data?**
Run the A/B test, look into the February–March 2018 lateness spike (14.13% and 18.96% of orders late), and get distance in kilometres instead of using same-state as a proxy. Marketing-contact data would also help, because the regression shows the first order explains almost nothing about who returns.

**7. Why did you include "what I tested and did not find"?**
So nobody acts on a pattern that isn't there. State repeat rates look different in a ranked table, but the differences disappear after correcting for 15 tests (Holm p = 0.19). Showing rejected ideas also shows the reader I didn't only report what fitted the story.
