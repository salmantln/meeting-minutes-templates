# Sprint 9 planning, Insights team, Harrowgate Logistics

*A made-up example. The people and organisations don’t exist.*

- **Sprint:** Sprint 9, Monday 12 October to Friday 23 October 2026
- **Planning meeting:** Monday 12 October 2026, 10:00 am to 12:15 pm
- **Facilitator:** Rosa Delgado
- **Product owner:** Kwame Asante
- **Notes taken by:** Elin Johansson
- **Present:** Rosa Delgado, Kwame Asante, Elin Johansson, Tariq Mansour, Olivia Chen, Piotr Nowak
- **Absent:** None

## 1. Why this sprint

Kwame Asante: the operations director has asked for a daily late-delivery report by the end of October so depot managers can act the same day instead of at month end. This sprint should get the first version in front of two pilot depots.

## 2. Sprint goal

Two pilot depots receive an automated late-delivery report each morning that they trust enough to act on.

## 3. Capacity

10 working days in the sprint. Elin 10 days; Tariq 8 (on-call rotation 19 to 20 October); Olivia 7 (leave 21 to 23 October); Piotr 9 (training 15 October). Total 34 days.

Completed in the last three sprints: 31, 28 and 33 points. Planned capacity for Sprint 9: 30 points.

## 4. Items pulled into the sprint

INS-141. Define late-delivery rule with operations (cut-off times by service level). 3 points. Serves goal: yes.

INS-142. Nightly job to compute late deliveries per depot from the tracking feed. 8 points. Serves goal: yes.

INS-143. Report layout: one page per depot, top 20 late consignments with reason codes. 5 points. Serves goal: yes.

INS-144. Email delivery of the report at 6:30 am to the two pilot depot managers. 3 points. Serves goal: yes.

INS-139. Fix the duplicate depot codes in the reference table. 2 points. Serves goal: yes (needed for correct depot totals).

INS-128. Archive raw tracking events older than 18 months. 5 points. Serves goal: no; carried from Sprint 8, half done.

INS-145. Data quality check: flag consignments with no scan in 48 hours. 3 points. Serves goal: partly. Marked as stretch.

Committed: 26 points. With stretch: 29 points.

## 5. Dependencies

INS-141 depends on cut-off times from the operations team. Promised by Dana Whitlock (operations) by Tuesday 13 October.

INS-142 depends on read access to the tracking feed replica. Promised by the platform team (ticket PLAT-902) by Wednesday 14 October.

INS-144 depends on the two pilot depot managers' email addresses and sign-off from the operations director. Kwame to confirm by 13 October.

## 6. Risks and assumptions

Risk: if the tracking replica access slips past Wednesday, INS-142 cannot start and the goal is at risk. Tariq will build against a sample extract until then.

Assumption: the reason codes in the tracking feed are populated for at least 80% of late consignments. Olivia will check on day one; if not, INS-143 shrinks to a list without reasons.

Risk: Olivia's leave means INS-143 must be finished by 20 October or handed to Piotr.

## 7. Definition of done confirmed

Read out unchanged: code reviewed, tests passing in CI, deployed to staging, documentation page updated, product owner has seen it. Addition for this sprint: the report has been checked against one day's manual count at a pilot depot.

## 8. Commitment and first steps

Team commits to the goal with one reservation (replica access). Stretch: INS-145.

Day one: Elin on INS-139, Tariq on INS-142 using the sample extract, Olivia on INS-143 layout and the reason-code check, Piotr finishing INS-128.

## Action items

| Action | Owner | Due |
| --- | --- | --- |
| Chase cut-off times from Dana Whitlock | Kwame Asante | 13 October 2026 |
| Escalate PLAT-902 if not resolved by Wednesday noon | Rosa Delgado | 14 October 2026 |
| Check reason-code coverage in the tracking feed and report back at standup | Olivia Chen | 13 October 2026 |
| Confirm pilot depot managers and operations director sign-off | Kwame Asante | 13 October 2026 |
