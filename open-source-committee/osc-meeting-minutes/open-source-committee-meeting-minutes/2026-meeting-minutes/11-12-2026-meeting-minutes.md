# (11/12/2026) Meeting Minutes

## Attendees:&#x20;

| Name                     | Attendance | Role       | Voting Seat (Y/N) | Term            |
| ------------------------ | ---------- | ---------- | ----------------- | --------------- |
| Sebastian Pabon          | Yes        | Chair      | Y                 | October 2025    |
| Kambale Mechack Elie     | No         | Vice Chair | Y                 | April 2026 (2y) |
| Terence ‘Tex’ McCutcheon | Yes        | Secretary  | N                 | N/A             |
| Bernard Sibanda          | Yes        | Member     | Y                 | October 2025    |
| Reshma Mohan             | Yes        | Member     | Y                 | October 2025    |
| Pawel Jakubas            | No         | Member     | Y                 | April 2026 (2y) |
| Olivier Mwatsimulamo     | Yes        | Member     | Y                 | April 2026 (2y) |
| Bora Oben                | Yes        | Member     | Y                 | April 2026 (2y) |

Community/Other Attendees

* Aleksandr Vershilov
* Fabrizio Ferrai
* James Meidinger



**Recording:** [Open Source Committee (Intersect) - 2026/11/12 - Recording](https://drive.google.com/file/d/1Qqu9q-vBRluG7TSHEJZNe9Rs5SWnn3_e/view?usp=sharing)

**Transcript:** [Open Source Committee (Intersect) - 2026/11/12 - Transcript](https://docs.google.com/document/d/1tDrKrdQQKpaKhx6agRjaZtMgHrDpvtxK9mQT050tK9I/edit?usp=sharing)

**Chat Transcript:** [Open Source Committee Meeting – 2026/10/12 – Chat Transcript](https://drive.google.com/file/d/10H7cPsrOGDZK_nm7xB0wDtHTRPj1N2sp/view?usp=sharing)

## Intros

**Bora:** TBD\
**Bernard:** OSC - voting member\
**Kambale:** OSC Vice chair\
**Olivier:** Goma Hub Member, Milestone Reviewer-Project Catalyst, MCC and OSC\
**Pawel:** Member OSC, CF\
**Reshma:** OSC voting member\
**Sebastian:** OSC, Gimbalabs, contributor, Andamio co-founder.\
**Tex:** Open Source Program Manager, Intersect Staff, Open Source Committee Secretary

## Agenda 11.12.26

* Update on CSL Incubation
* CryptoEQ Updates - TBD
* Review/Approve CLS SoW
* Review/Approve [1694.io](http://1694.io) SoW
* Review/Approve API/CLI Tasks
* MeshAI?
* Volunteer to review BBP Mid-Year
* Volunteer to create/review End Year SIO
* Contribution Ladder/Maintainer Onboarding (pushed to 2027)
* OS Council, Committee Review, TSC Merger (pushed to next meeting)
* Open Forum

## Decisions/Actions

**Decisions**

* **Shifted Holiday Meeting Cadence:** Approved moving the meeting schedule to meet next week, followed by December 3rd and December 17th (final meeting of 2026) to accommodate the Thanksgiving holiday.
* **Rejected 1694.io Funding:** Voted against approving the statement of work and funding for 1694.io (3 "No", 2 "Abstain").
* **Deferred Canonical Ledger State (CLS) Vote:** Agreed to postpone the funding decision on the CLS statement of work until next week to allow for further follow-ups with the Ledger team and outcomes from the Node Diversity Workshop in London.
* **Deferred API CLI Tasks Vote:** Agreed to postpone the vote on approving revised milestones/tasks for the API CLI repository until next week pending technical review.
* **Deferred Contribution Ladder Discussion:** Agreed to move the discussion on formalizing the contributor-to-maintainer onboarding process for incubated repositories to next week's agenda.
* **Scheduled Separate Strategy Session:** Decided to hold a dedicated, separate brainstorming session regarding the 2027 Developer Experience working group and OSC/TSC alignment with domain-based allocation plans.

**Actions**

* **Terence:** Push internal contracting to kick off the Crypto EQ engagement before Thanksgiving.
* **Terence:** Follow up with Alexey (Ledger team lead) regarding the Canonical Ledger State repository and core maintenance overlap.
* **Terence:** Tag Bora in the shared API CLI tasks document so he and Pawel can review the technical milestones before next week.
* **Terence:** Fix a minor one-line formatting overflow in the "First Five Funded" report and publish it today.
* **Terence:** Circulate a cleaned-up version of the Bug Bounty Mid-Year Review after next week's security workshop.
* **Bora:** Review the Bug Bounty End-Year Review report once Terence shares the updated draft.
* **Sebastian:** Draft the End-of-Year Security Incident Officer retrospective report covering Mike's support through mid-July using the template Terence shared in Discord.
* **Bora & Terence:** Bora will book a separate meeting on Terence's calendar for the 2027 Developer Experience and governance alignment brainstorming session and post in Discord; Terence will extend optional invites to the rest of the committee.
* **All Committee Members:** Reach out to the Mesh AI team to continue statement of work discussions and coordinate with Terence if anyone has an existing connection.

| Topic                                           | Discussion                                                                                                                                                                                                                                                                                                                                                                                                                            | Notes                                                                                                                                                                                                                                                                                                                          |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Crypto EQ Update                                | Terence shared that conversations with Crypto EQ resumed this week and they agreed to honor the original pricing despite a nearly 90-day pause.                                                                                                                                                                                                                                                                                       | Terence aims to kick off the engagement before Thanksgiving, pending internal contracting logistics.                                                                                                                                                                                                                           |
| Holiday Meeting Cadence                         | Due to the Thanksgiving holiday in two weeks, Terence proposed shifting the bi-weekly meeting cadence to avoid holiday conflicts.                                                                                                                                                                                                                                                                                                     | Meetings are scheduled for next week, December 3rd, and December 17th (the final meeting for 2026). Calendar invites have been updated.                                                                                                                                                                                        |
| CSL in Incubation                               | Terence met with Emurgo regarding the Cardano Serialization Library (CSL). While Emurgo provides basic support, no functional work has been done for most of the year, leaving it behind for Dijkstra.                                                                                                                                                                                                                                | Transfer to Intersect is anticipated before Christmas pending final communications. Community contributors can apply to the Tooling Sustainability Program for funding to update CSL.                                                                                                                                          |
| Canonical Ledger State (CLS) SOW                | Bora, Sebastian, and Reshma raised concerns about whether CLS is a critical dependency that should fall under core maintenance budgets rather than tooling sustainability, noting potential double-dipping and lack of community-building plans. Aleksandr (submitter) clarified that while CLS sits in the Ledger repo, this bounded proposal funds Mithril integration and standardized formats for alternative nodes (like Dingo). | Fabrizio (Ledger team) joined later and confirmed the Ledger team maintains the existing code in their repo without current expansion plans. The committee deferred the vote until next week, following Aleksandr's attendance at the Node Diversity Workshop in London and Terence's follow-up with Alexi (Ledger team lead). |
| 1694.io Statement of Work                       | Bora and Olivier expressed hesitation about funding 1694.io, noting that existing platforms (such as GovTool, DRep Talk, and Cardano.org) already cover similar governance and grant-tracking features without clear differentiation or prior adoption evidence.                                                                                                                                                                      | Terence launched a live poll for committee members. The vote concluded with 3 "No" and 2 "Abstain"; funding for 1694.io was not approved.                                                                                                                                                                                      |
| API CLI Tasks                                   | Terence noted that the maintainer team for the API CLI repository lacked capacity to coach the contributor, pushing task definition and milestone approvals back to the program administrators.                                                                                                                                                                                                                                       | Sebastian requested technical review from Bora and Paul before voting. Terence will tag Bora in the shared document, and the vote is deferred to next week.                                                                                                                                                                    |
| Mesh AI                                         | Terence reported no new updates from the Mesh AI team and noted this will likely be the last time it appears on the regular agenda.                                                                                                                                                                                                                                                                                                   | Terence encouraged any committee member with connections to the Mesh team to reach out and coordinate updates with him.                                                                                                                                                                                                        |
| First Five Funded Report                        | Terence presented the near-final draft of the "First Five Funded" report, formatted to one page per tool, and thanked Reshma for her recent comments.                                                                                                                                                                                                                                                                                 | Terence will fix a minor one-line formatting overflow and publish the report later today.                                                                                                                                                                                                                                      |
| Bug Bounty Mid/End-Year Review                  | Terence shared metrics from the July–November bug bounty report compiled with Sam (Security Officer): out of 282 total reports, 76 were valid security issues, while the rest were duplicates, maintenance tasks, or non-bugs.                                                                                                                                                                                                        | Following a security workshop next week, Terence will circulate a cleaner version of the report. Bora volunteered to review it prior to publication.                                                                                                                                                                           |
| End-of-Year Security Incident Officer Report    | Terence noted the need for a retrospective report covering the support provided by Mike through mid-July before the security role transitioned.                                                                                                                                                                                                                                                                                       | Sebastian volunteered to draft the update. Terence dropped the link to the previous report template in Discord for Sebastian to modify.                                                                                                                                                                                        |
| Contribution Ladder & Maintainer Onboarding     | Terence introduced the need for a formal, lightweight process to evaluate skills and grant contributor-to-maintainer access for repositories incubated by Intersect.                                                                                                                                                                                                                                                                  | Deferred to next week's agenda to allow for a dedicated half-meeting discussion.                                                                                                                                                                                                                                               |
| 2027 Developer Experience & Governance Strategy | Bora proposed discussing a new working group for 2027 developer experience, alongside how OSC and TSC should align with Intersect and Cardano Foundation's domain-based allocation plans.                                                                                                                                                                                                                                             | Due to time constraints, Bora will schedule a separate brainstorming meeting on Terence's calendar, with optional invites sent to the rest of the committee.                                                                                                                                                                   |
