# Sprint 18 retrospective, Mobile team, Larkspur Health

*A made-up example. The people and organisations don’t exist.*

- **Sprint:** Sprint 18, 21 September to 2 October 2026
- **Date:** Friday 2 October 2026, 2:00 pm to 3:00 pm
- **Facilitator:** Noor Haddad (scrum master)
- **Notes taken by:** Ben Oyelaran
- **Present:** Noor Haddad, Ben Oyelaran, Chloe Dubois, Marcus Lindqvist, Yara Sato, Felix Brandt
- **Absent:** None
- **Format:** Went well / didn't / ideas / actions, silent writing then dot vote

## 1. Check-in

Scores out of 5: 4, 3, 3, 4, 2, 3. Yara gave 2 and said she would explain in the second column.

## 2. Sprint facts

Goal: patients can book a follow-up appointment from the app without calling. Met in part: booking works for GP appointments, specialist booking slipped.

Planned 8 items, completed 6. Two unplanned items pulled in: an App Store rejection fix and a crash on older Android devices.

No incidents. One escalation from the clinic operations lead about the specialist booking delay.

## 3. Previous retro actions

Write a PR template with a checklist (Marcus): done, in use since day 3.

Move refinement to Tuesday so stories are ready before planning (Noor): done.

Reduce flaky UI tests below 5% (Felix): in progress, now at 8%, carried over.

## 4. What went well

The PR template cut review back-and-forth; three people noted reviews were quicker.

Pairing on the Android crash found it in an afternoon.

The clinic ops team joined the sprint review and gave useful feedback on the booking flow.

## 5. What did not go well

Specialist booking depended on a scheduling API change from the platform team that was promised for day 2 and arrived on day 8. Yara spent four days waiting and on low-value work.

The App Store rejection took a day and a half nobody had planned for.

Two stories were larger than estimated; both involved the legacy calendar module.

## 6. Ideas

Agree a cross-team dependency rule: nothing with an external dependency goes in the sprint unless the dependency is already delivered or dated in writing.

Keep a short App Store submission checklist to catch known rejection reasons.

Spike the legacy calendar module before estimating anything that touches it.

Ask the platform team to send a representative to our planning.

## 7. Vote and choose

Dot vote: dependency rule 5, calendar spike 4, App Store checklist 3, platform rep at planning 2. Top two carried into actions; the checklist was small enough to take as a third.

## 8. Actions

Add a dependency check to the definition of ready and apply it at Sprint 19 planning. Owner: Noor Haddad. By: 6 October. Works if: no Sprint 19 item is blocked on another team by day 3.

Timebox a one-day spike on the legacy calendar module and bring findings to refinement. Owner: Chloe Dubois. By: 13 October. Works if: calendar stories in Sprint 20 come in within estimate.

Write the App Store submission checklist and link it from the release runbook. Owner: Ben Oyelaran. By: 9 October. Works if: next submission passes first time.

## 9. Close

Check-out average 4. Agreed to try the sailboat format at the end-of-release retro in November.

## Action items

| Action | Owner | Due |
| --- | --- | --- |
| Add a dependency check to the definition of ready | Noor Haddad | 6 October 2026 |
| One-day spike on the legacy calendar module | Chloe Dubois | 13 October 2026 |
| Write the App Store submission checklist | Ben Oyelaran | 9 October 2026 |
| Flaky UI tests below 5% (carried from Sprint 17) | Felix Brandt | 16 October 2026 |
