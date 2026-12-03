# Findings memo

**To:** Head of Growth, Olist
**From:** Netal Agarwal
**Date:** 4 December 2026
**Subject:** Why customers buy only once, and what to fix first

## Summary

Almost no Olist customer comes back: only 1.98% buy again within 180 days, and the first-order experience barely changes that. The best route to more repeat revenue is a planned second-purchase campaign aimed at recent, high-spending one-time buyers. Separately, late deliveries are linked to 27.73% of all bad reviews (ESTIMATE), and that damage sits in a few states, one route and a short list of sellers.

## What I found

1. **Repeat buying is structural.** 97.85% of customers never order again on a later day. Even customers who gave their first order 5 stars repeat at only 2.12%. Everything about the first order together (lateness, delivery time, freight, value, category, state, review) explains almost none of who returns (pseudo R² 0.011).
2. **The value sits in one segment.** "Promising high-value one-timers" are 14,533 recent, high-spending customers who have not returned, holding 29.48% of product revenue. Customers who did return took a median of 74 days.
3. **Late orders get bad reviews.** 62.42% of late orders receive a 1–2 star review, against 9.25% of on-time orders. I estimate that lateness adds about 3,391 bad reviews, 27.73% of the total (ESTIMATE).
4. **The damage is concentrated.** RJ and SP customers account for 50.73% of those excess bad reviews, the SP → RJ route for 21.06%, and the top 20 sellers for 24.78% (all ESTIMATE).
5. **Distance matters for lateness.** Cross-state orders arrive late 8.07% of the time, compared with 4.51% for same-state orders.

## What I recommend

1. **Second-purchase campaign for "Promising high-value one-timers".** Contact them between day 30 and day 90 after the first order, with offers tied to the category they bought. *Track:* 180-day repeat rate against a hold-out group. *ESTIMATE:* at an assumed 1%, 2% or 5% conversion, that is 145.3, 290.7 or 726.7 extra repeat customers and R$13,065.17, R$26,130.33 or R$65,325.84 of product revenue. Assumptions: the conversion rates are guesses, not measurements; each convert makes one second visit worth the median R$89.90 of all repeat customers; product revenue, not margin; campaign cost not included.
2. **Fix delivery on SP → RJ first.** Review carrier choice and promised dates on this route and for deliveries into RJ and SP. *Track:* monthly late rate and 1–2 star rate on the route. *ESTIMATE:* the route carries 714.2 excess bad reviews, assuming late orders would otherwise have been reviewed like the route's on-time orders.
3. **Delivery SLA with the top 20 sellers by excess bad reviews.** *Track:* each seller's monthly late rate and their combined share of excess bad reviews, now 24.78% (ESTIMATE, same assumption as above).

## What I tested and did not find

- **Repeat rates by state.** The differences do not survive correction for multiple testing (Holm p = 0.19), so state should not drive retention targeting.
- **Lateness and repeat buying.** Late first orders repeat at 1.58% and on-time ones at 2.01%, but the gap is not significant (p = 0.062). The data could reliably detect a gap of about 0.60 percentage points, so a large effect is unlikely, though a small one cannot be ruled out.
- **Freight share.** Its link with repeat buying is exploratory and probably confounded by what people buy, so I am not recommending any freight change.

## Limitations

The data is observational, so these are associations. ESTIMATEs depend on the assumptions stated with them. "Same state" is a rough stand-in for distance. The data ends in August 2018, and repeat rates only include customers with 180 days of follow-up.

## Next steps

1. Run the second-purchase campaign as an A/B test to measure the real conversion rate, then replace the assumed rates above.
2. Investigate the lateness spike of February and March 2018, when 14.13% and 18.96% of orders arrived late.
3. Follow up the seller SLA after one quarter and check whether late rates and bad reviews fell.
