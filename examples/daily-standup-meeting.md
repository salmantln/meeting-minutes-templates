# Daily standup, Checkout squad, Fernbrook Software

*A made-up example. The people and organisations don’t exist.*

- **Date:** Wednesday 7 October 2026
- **Time:** 9:30 am to 9:42 am
- **Facilitator:** Ines Carvalho
- **Present:** Ines Carvalho, Jonah Weiss, Aditi Rao, Callum Burke, Sofia Marin
- **Absent:** None
- **Sprint:** Sprint 31, day 6 of 10
- **Sprint goal:** Customers can save a card and pay with it on a second visit

## 1. Goal check

Goal read out. Four of seven sprint items done; saved-card payment flow (CHK-412) is the critical path.

## 2. Updates

Ines Carvalho. Yesterday: finished the tokenisation call to the payment provider (CHK-409), in review. Today: pick up CHK-412 front end once Jonah's API is merged. Blockers: none.

Jonah Weiss. Yesterday: saved-card API (CHK-411), two endpoints done, one to go. Today: finish the delete endpoint and open the PR by lunch. Blockers: staging database still on the old schema; migration needs a DBA to run it.

Aditi Rao. Yesterday: reviewed CHK-409, wrote test cases for the second-visit flow. Today: finish the test plan, start automation. Blockers: needs a sandbox card that triggers the 3-D Secure challenge; provider support ticket open since Monday.

Callum Burke. Yesterday: production bug CHK-420 (duplicate order emails) root-caused to a retry loop. Today: fix and deploy behind a flag. Blockers: none, but it will take most of the day, so CHK-415 moves to tomorrow.

Sofia Marin. Yesterday: copy and error states for the saved-card screen. Today: accessibility pass on the card list. Blockers: none.

## 3. Board walk

CHK-409 in review for one day. CHK-411 in progress for three days; expected to move today. Nothing else stale.

## 4. New blockers raised today

Staging schema migration. Blocked: Jonah Weiss. Owner for unblocking: Ines Carvalho will message the platform team's DBA on-call before 10:00. By: today.

3-D Secure sandbox card. Blocked: Aditi Rao. Owner: Callum Burke knows the provider's account manager and will escalate the ticket. By: Thursday.

## 5. Parking lot

Whether saved cards should expire after 12 months of no use. Needs the product owner. Ines to book 20 minutes with Priya Shah this afternoon.

Retry loop pattern from CHK-420 probably exists in two other jobs. Callum and Jonah, 15 minutes after standup.

## 6. Announcements

Sprint review moved from Friday 2:00 pm to Friday 3:00 pm. Aditi out Friday afternoon; test results will be posted by noon.

## Blockers register

5 Oct: 3-D Secure sandbox card, Aditi Rao, owner Callum Burke, open.

7 Oct: staging schema migration, Jonah Weiss, owner Ines Carvalho, open.

2 Oct: design tokens package version conflict, Sofia Marin, owner Sofia Marin, cleared 6 Oct.

## Action items

| Action | Owner | Due |
| --- | --- | --- |
| Message platform DBA on-call about the staging migration | Ines Carvalho | 7 October 2026, 10:00 am |
| Escalate the 3-D Secure sandbox card ticket with the provider | Callum Burke | 8 October 2026 |
| Book 20 minutes with Priya Shah on saved-card expiry | Ines Carvalho | 7 October 2026 |
