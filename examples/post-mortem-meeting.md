# Post mortem report: checkout outage, Kestrel Outdoor Supply, incident INC-2026-031

*A made-up example. The people and organisations don’t exist.*

- **Incident:** Checkout unavailable on kestreloutdoor.com
- **Date of incident:** Tuesday 17 March 2026, 2:07 pm to 5:12 pm
- **Date of meeting:** Friday 20 March 2026
- **Facilitator:** Simone Achterberg, SRE lead
- **Scribe:** Dev Patel
- **Present:** Simone Achterberg, Dev Patel, Jonas Weber (payments), Mei Lin (platform), Rory Finnegan (customer support), Ana Beltrán (head of engineering)
- **Severity:** Sev 1
- **Report status:** Final, reviewed 23 March 2026
- **Audience:** Internal; customer summary published separately

## 2. Summary

For three hours and five minutes on 17 March, every checkout attempt failed with an error at the payment step. A release of the payments service included a new tax calculation library that returned no value for some postcodes, and the same release included a database migration that prevented a rollback. Detected by the checkout error-rate alert at 2:07 pm; resolved by a hotfix deployed at 4:45 pm, with the retry queue drained by 5:12 pm.

## 3. Impact

About 4,900 checkout attempts failed (from the payments log). Estimated $210,000 of orders not completed, of which roughly a third were placed the following day. 312 support tickets, 41 phone calls. Status page updated at 2:51 pm; apology email to affected customers sent 18 March. Internal effort about 38 people-hours including this review. No contractual penalties.

## 4. Timeline (all times local)

1:40 pm: payments service v4.12 deployed, including tax library upgrade and migration adding a tax_region column (deploy log).

2:07 pm: checkout error rate alert fires at 62% (monitoring). On-call engineer acknowledges at 2:11 pm.

2:15 pm: incident declared, channel opened (chat).

2:38 pm: rollback to v4.11 attempted and fails: v4.11 cannot start against the migrated schema (deploy log).

2:51 pm: status page updated; support macro issued (support lead).

3:01 pm: database engineer paged; reached at 3:24 pm (paging log).

3:20 pm: payments lead decides to hotfix forward rather than reverse the migration (chat).

4:45 pm: v4.12.1 deployed with a default tax region for null results (deploy log).

4:50 pm: error rate below 1%. 5:12 pm: retry queue drained; incident closed (monitoring).

## 5. Root causes and contributing factors

The upgraded tax library returns null rather than an error for postcodes it does not recognise, and the checkout code treated null as a failure. Contributed: every order in those postcodes failed. Not caught earlier: no test case for an unrecognised postcode; the staging dataset contains only ten postcodes.

The release bundled a schema migration with the application change, and the migration was not backward compatible. Contributed: the standard rollback failed, adding about two hours. Not caught earlier: the deploy checklist does not ask whether a migration is reversible.

The payments service deploys to all traffic at once with no canary stage. Contributed: the fault affected 100% of checkouts immediately. Not caught earlier: canary deploys were planned for Q2 and payments was not prioritised.

No database engineer was on the primary on-call rota. Contributed: 23 minutes to reach one. Not caught earlier: the rota was last reviewed in 2025.

## 6. What went well

The error-rate alert fired within seven minutes of the deploy. The status page and support macro were out within 45 minutes, and support reported customers were calmer than in previous incidents. The decision to hotfix forward was made quickly once the rollback failed and was the right call.

## 7. What went wrong

The rollback did not work, which turned a 30-minute incident into a three-hour one. It took 23 minutes to reach someone who could assess the migration. The hotfix took 85 minutes to write and deploy, mostly waiting for the full test suite, which has no fast path for emergencies.

## 8. Where we got lucky

It was a Tuesday afternoon, not the spring sale weekend, when checkout volume is five times higher. The migration added a column rather than altering one; if it had, the data would have needed repair as well. The on-call engineer happened to have worked on the tax integration last year.

## Action items

| Action | Owner | Due |
| --- | --- | --- |
| Add canary stage (5% of traffic for 15 minutes) to the payments service deploy pipeline | Mei Lin | 17 April 2026 |
| Separate schema migrations from application deploys and add a reversibility check to the deploy checklist | Jonas Weber | 10 April 2026 |
| Add test cases for unrecognised and null tax results; expand staging postcodes to the full set | Jonas Weber | 27 March 2026 |
| Add a database engineer to the primary on-call rota and review the rota quarterly | Simone Achterberg | 3 April 2026 |
