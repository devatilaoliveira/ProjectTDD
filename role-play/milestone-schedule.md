# Milestone Schedule

Milestones define the project's sequence and what must be ready to advance. The participant may study Milestone 2 for months and move from Milestone 3 to Milestone 4 in a few days. Each phase advances according to the participant's availability and completion of the work.

Use one sprint per milestone, with matching numbers. Sprint 1 corresponds to Milestone 1, Sprint 2 to Milestone 2, and so on. Sprints group the issues for a deliverable in GitHub Projects and have no fixed dates. If work starts earlier, keep the issue in the sprint for the milestone receiving the deliverable.

| Milestone | Status | Deliverable and completion condition |
| --- | --- | --- |
| 1 — Scope Agreement | Occurred in the fictional engagement | Capt. Vilas Boas, representing CBPMESP, and Aurora's Software's Tech Lead agreed on the objective, project stages, and acceptance process. [Scope agreement](project-events/milestone-01-scope-agreement.md) · [Access and board validation](project-events/milestone-01-github-access-validation.md) |
| 2 — Discovery and Requirements | Planned | Map users, flows, profiles, requirements, and open questions. The Client and team choose the first functional flow based on value and scope, record acceptance criteria, and prioritize the remaining work. |
| 3 — Product Design | Planned | Design package with typography, colors, spacing, design component library, flows, and all screens in the agreed scope. Include relevant states, accessibility, and a prototype. Designer, developer, and QA review implementation details together. |
| 4 — Engineering Foundation | Planned | Reproducible development build. The developer can clone the repository, prepare the environment, start the app, and run the initial suite by following the documentation. The team reviews configuration, initial architecture, and version-control workflow. |
| 5 — First Functional Delivery | Planned | The first flow selected in Milestone 2 works in the app and any required backend layers. The developer records TDD evidence, QA validates the criteria, and the team prepares a demo. |
| 6 — Demo and Client Feedback | Planned | The Client sees the functional delivery and records acceptance, agreed follow-ups, and any change requests with the PM. |
| 7 — Access Validation and Handover for Acceptance Testing | Planned | The Client and team confirm the access-control matrix. QA verifies every in-scope profile/action combination in a test environment. The team provides a release candidate, evidence, run instructions, and recorded follow-ups. |

After Milestone 1, document review prepares repository, access, and GitHub organization work. These setup tasks can proceed during discovery. The Designer and developer can work in parallel on Milestones 3 and 4 when dependencies allow. The Designer maintains the visual library while the developer implements components as needed. See the [foundation plan](../docs/engineering/foundation-plan.md).

In Milestone 4, the developer and Tech Lead choose the initial architecture, configure the React Native project and repository files, define development, test, and acceptance environments, and agree on code and dependency versioning. The work includes installing the app's foundation libraries, configuring quality and test tools, and validating local execution. The foundation may evolve as flows reveal new needs.

The PM prioritizes issues according to each milestone's objective and tracks work on the GitHub Projects board. During a study break or after a delivery, the team may hold a short review and retrospective. The participant chooses any Scrum cadence. Client feedback and acceptance have their own milestone.

The [project-events](project-events/) folder records meetings and decisions that change project state. Identify each record by milestone and, when there are multiple events within one milestone, by order.