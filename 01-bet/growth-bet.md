# The Bet · FinWise

> Module 1 · Design the Loop That Grows the Product. The growth hypothesis and where you're betting, plus the growth loop you'd test first.

## Growth hypothesis

I think FinWise's biggest problem is that users don't get real value out of the product fast enough. It shows up in two places: almost nobody converts from the trial, and most people who do pay leave within a year. Spending more on acquisition won't fix that. It just pours more people into a leaky bucket.

- **IF:** we show trial users which premium features they've been using, and what they'll lose, a few days before the reverse trial ends
- **THEN:** trial-to-paid conversion will increase by 10 to 15%
- **BECAUSE:** usage is going up but conversion isn't, so the drop seems to happen at the moment of deciding to pay, not during onboarding
- **MEASURED WITH:** an A/B test on new trial users over 6 weeks, with trial-to-paid conversion as the primary metric and 90-day churn of the new paid customers as the guardrail

_Working notes: Evidence: Only 2% of trial users convert. With a reverse trial, people get the full product from day one. If 98% still walk away, the product isn't proving its worth during the trial. 60% of paying customers churn within a year. Even the people who were convinced enough to pay don't stay, so this looks like a value problem, not a pricing or awareness problem.
More acquisition spend has stopped driving growth. That fits a retention problem: new customers mostly replace the ones who leave instead of adding to the base.

I'm assuming the trial sign-ups are mostly small businesses that are a good fit. If paid ads are bringing in the wrong audience, then the problem is targeting, not the product. Pattern that surprised me: The pattern that surprised me most was that more customers churned than converted to paid in every single month. Over the 13 months, 317 customers churned and only 128 new ones paid. The gap also got wider over time: early on it was about 2 churned for every new paying customer, and by the end it was closer to 3. That surprised me because it means FinWise's paid base is shrinking even while it spends money to bring in trials. Buying more trials can't close that gap either, since trial-to-paid stayed at about 2% every month regardless of how many people came in. Biggest drop-off: Activation. Against the data: Challenged. What the data told me: The specific data point that changes my view is Import Data usage. It went from about 31% in early 2024 (Jan–Mar) to about 45% by the end (Jul–Oct). Trial-to-paid didn't move at all and stayed between 1.9% and 2.1% every month. Modeling usage also climbed from 11% to as high as 58% with no change in conversion. So more trial users are already getting their own data into the product and using the deeper features, and they still aren't paying. The leaky-bucket part holds up: churn outnumbered new paid customers every month, and the gap got worse. But "get them to see their own numbers sooner" doesn't look like the lever, because more of them already are._

_____

## The bet

The highest-leverage experiment I'd run first is the end-of-trial test. A few days before the reverse trial ends, we show users which premium features they've been using and what they'll lose. Usage has been going up while conversion stays flat at about 2%, so the decision to pay looks like the weakest point. This test is also cheap and quick to run on users who are already in the trial.

**Not doing:** I'm not going after more paid acquisition or another big onboarding rebuild, because focusing there would pull effort from the bet above. More spend just brings in more trials that convert at the same 2%. A bigger onboarding push targets data import, which already went up without moving conversion. I'm also holding off on retention fixes for now, even though churn is the bigger long-term problem. I want to fix one leak at a time so we can tell what actually worked.

_____

## Growth loop

**Loop type:** Collaboration

I’m experimenting with a Collaboration loop because Financial software for small businesses is rarely used alone: owners work with bookkeepers, accountants and partners. Inviting them into FinWise makes the product harder to walk away from, which goes after the churn problem. It also brings in new users, since one accountant may serve many small businesses. Referral and content loops would mostly add more people at the top of the funnel, which the data shows isn't the issue.

_____
