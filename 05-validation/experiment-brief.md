# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** Holdout Testing

**Why:** This method fits because the payoff I care about is long-term: people coming back each week, converting, and still paying a year later. Keeping 10% of new trials on the old onboarding for 6+ months lets me see whether the new flow actually changes conversion and retention, not just first-week clicks.

_____

## Hypothesis + primary metric

If we Replace the current onboarding with the short flow: connect bank → confirm bills → see your 90-day cash forecast for New trial sign-ups, with 10% kept on the old onboarding as a holdout, we expect to see % of new trials who see their forecast in the first session goes up, to 60% or more.

**Primary metric:** Time to first forecast: % of new trials who import data and see their forecast in the first session

**Success threshold:** At least 15 percentage points more new trials see their forecast in the first session than the holdout does (e.g., 45% → 60%)

_____

## Guardrail + read date

- **Guardrail:** Bank connection drop-off must not rise by more than 5 percentage points vs. the holdout
- **Read date:** 8 weeks after launch, no earlier. Trial-to-paid and retention get a second read at 6 months.

_____

## Next moves

- **If it clears your threshold:** Roll out the new flow to all trials but keep the 10% holdout. Test the weekly forecast email next to drive week-1 return visits.
- **If it doesn't:** Look at where people drop off, the bank connection step or the bills screen. Then try a leaner version that skips the bills confirmation and pushes CSV upload harder.

_____
