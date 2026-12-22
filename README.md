# Birthday Swag · Birthday Perks Tracker

A mobile-friendly, independent web app for adults to track birthday rewards for themselves and their family. All profile, claim, enrollment and expiry information stays in the user's browser; no logins, analytics, payment, backend or paid API are added.

## Use
1. Create a profile using a nickname and optional birthday month/day (no birth year).
2. Review the shared perk catalog and expand cards to see eligibility, purchase requirements, official source and date checked. Mark enrolled/claimed separately for each profile; a mark is a personal checklist action, not enrollment or redemption through a merchant.
3. Save the actual expiry as displayed by the merchant. Unclaimed cards with an expiry in the next seven days appear in the reminder list and sort by deadline. Expired dates are shown as needing review, not automatically claimed.
4. Optionally download local calendar events for birthday prep (30 days before, or today when within that window) and expiry checks (three days before, or today when closer). Import them into your calendar yourself. This app does not send notifications or sync devices.
5. Reset a person's claimed statuses and expiry dates at the next birthday year; enrollment is retained. Confirm before removing profiles, deleting perks or resetting status.

## Accuracy and scope

US offers last checked December 21, 2026. Eight existing seed cards were checked against official merchant sources. Some specific reward amounts or expiration windows could not be confirmed; the catalog marks those unknown rather than promising a free item. Merchant terms can change and participation, account tier, location and receipt requirements vary. Birthday Swag is not affiliated with merchants. Links are ordinary source links, not affiliate links.

- [Starbucks rewards terms](https://www.starbucks.com/terms/rewards)
- [Sephora birthday gift](https://www.sephora.com/beauty/birthday-gift)
- [Denny’s FAQ](https://dennys.com/faqs-frequently-asked-questions)
- [IHOP rewards](https://www.ihop.com/en/rewards)
- [Baskin-Robbins](https://www.baskinrobbins.com/en) (specific birthday gift unconfirmed)
- [Ulta rewards terms](https://www.ulta.com/rewards/terms-and-conditions)
- [Panera rewards terms](https://www.panerabread.com/en-us/legal/terms-of-use.html)
- [Krispy Kreme rewards](https://www.krispykreme.com/rewards)

## Compatibility and privacy

Existing localStorage keys are retained. Only exact, untouched old seed cards are refreshed by their original IDs; custom edits, deleted cards, user profiles and per-user claim/enrollment records are not overwritten. Editing an official card removes its verification badge. Personal expiry dates use a separate per-profile key. Clearing storage removes saved data. Data is not synced or automatically backed up. The existing pinned React/Babel CDN scripts are retained; network access is needed when loading the page.

## Run and check

Open `index.html` in a browser or serve the repository with a static local web server. No build step.

```sh
node tests/core.test.cjs
```

For a manual smoke test, create two profiles; set a reward expiry, mark enrollment and claim for only one; switch users and reload to check isolation and persistence. Download a calendar event, review its date, and verify the layout at phone width. Test using fictitious profiles, not real dates.

## Deployment

This remains a single-file application (the test and README are optional when hosting). Static hosting can serve `index.html`. No host or deployment settings are changed by this branch. Production publication is separate from code review.
