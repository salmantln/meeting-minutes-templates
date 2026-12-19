# Minutes of weekly status meeting no. 11, Merriwether Logistics ERP implementation

*A made-up example. The people and organisations don’t exist.*

- **Project:** ERP implementation (finance, dispatch and fleet modules)
- **Date:** Wednesday 4 March 2026
- **Time:** 10:00 am to 10:55 am
- **Location:** Depot meeting room and by video
- **Chair:** Ingrid Halvorsen, project manager
- **Minutes taken by:** Ingrid Halvorsen
- **Present:** Ingrid Halvorsen, Rohan Mehta (finance workstream), Beth Callaghan (dispatch workstream), Luis Carvalho (data migration), Aisha Rahman (training and change), Kevin O'Dowd (Stratus Partners, implementation partner)
- **Apologies:** Margaret Sweeney, CFO and sponsor
- **Reporting period:** 25 February to 3 March 2026
- **Overall status:** Amber (last week: green)

## 1. Review of open actions

A-38 (confirm bank file format with Westfield Bank, Rohan Mehta): closed. A-41 (publish training calendar, Aisha Rahman): closed. A-43 (resolve duplicate customer codes, Luis Carvalho): open, carried to 11 March, see item 3. A-44 (agree test environment refresh schedule, Kevin O'Dowd): open, due 6 March.

## 2. Overall status and headline

Status moved from green to amber. The second trial data load found 3,400 customer records with duplicate codes, which puts the start of user acceptance testing at risk. Go-live on 1 June 2026 is still forecast as achievable if UAT starts by 20 April.

## 3. Status by workstream

Finance (Rohan Mehta): green. Chart of accounts loaded and reconciled to the current ledger. Next period: configure fuel surcharge invoicing, see CR-07. No help needed.

Dispatch (Beth Callaghan): green. Depot and vehicle master data signed off. Next period: dispatcher workflow walkthrough with Stratus on 10 March. Help needed: two dispatchers released for a full day.

Data migration (Luis Carvalho): amber. Trial load 2 completed; 3,400 of 18,200 customer records have duplicate codes from the two legacy systems. A de-duplication rule has been drafted. Next period: apply the rule and run trial load 3 by 18 March. Help needed: a decision from finance on which code survives where the two systems disagree.

Training and change (Aisha Rahman): green. Training calendar published; 62 of 70 users booked. Next period: super-user sessions start 16 March.

## 4. Milestones

Trial load 3 complete: baseline 11 March, forecast 18 March, amber. UAT start: baseline 13 April, forecast 20 April, amber. UAT complete: baseline 15 May, forecast 15 May, green (contingency absorbed). Go-live: baseline 1 June, forecast 1 June, green.

## 5. Risks: new and changed

R-09 (legacy data quality worse than assumed): likelihood raised from medium to high; now partly realised as I-06. R-14 (new): dispatcher availability during harvest season in May may limit UAT participation. Owner Beth Callaghan. Response: agree named UAT testers with the operations manager by 20 March.

## 6. Issues

I-06 (new): 3,400 duplicate customer codes. Impact: trial load 3 and UAT start delayed one week. Owner Luis Carvalho. Target resolution 18 March.

## 7. Change requests

CR-07: add fuel surcharge calculation to invoicing. Stratus estimate $42,000 and three weeks of configuration, no effect on go-live if approved by 13 March. Status: assessed; to be put to the steering group on 12 March. CR-05 (additional reporting licences): approved by the sponsor on 27 February, $8,600.

## 8. Budget and resources

Spend to date $611,000 against a plan of $598,000 for this point; forecast at completion $1.34 million against a budget of $1.38 million, before CR-07.

## 9. Decisions

Decided: UAT start moves to 20 April; the go-live date is not changed. Decided: where the two legacy systems disagree on a customer code, the finance system's code survives (Rohan Mehta, on behalf of the sponsor). Required from the steering group on 12 March: approval or rejection of CR-07.

## 10. Next meeting

Wednesday 11 March 2026 at 10:00 am.

## Decisions

| Decision | Outcome |
| --- | --- |
| UAT start moved from 13 April to 20 April 2026; go-live unchanged | Agreed, project manager |
| Finance system code survives where legacy customer codes conflict | Agreed, on behalf of sponsor |
| CR-07 fuel surcharge module | Referred to steering group, 12 March |

## Action items

| Action | Owner | Due |
| --- | --- | --- |
| Apply de-duplication rule and run trial load 3 | Luis Carvalho | 18 March 2026 |
| Agree named UAT testers from dispatch with the operations manager | Beth Callaghan | 20 March 2026 |
| Present CR-07 with Stratus estimate to the steering group | Ingrid Halvorsen | 12 March 2026 |
| Confirm test environment refresh schedule (A-44, carried) | Kevin O'Dowd | 6 March 2026 |
