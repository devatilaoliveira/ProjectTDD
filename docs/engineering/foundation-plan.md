# Engineering Foundation Plan

Preparation starts after Milestone 1 and ends with the reproducible build in Milestone 4. Repository setup and organization can proceed during product discovery. The app architecture and libraries are chosen as requirements become clear.

| Phase | Work | Completion evidence |
| --- | --- | --- |
| **Documentation Review** | Align the agreement, milestones, roles, lessons, and workflow. | The guide points to current documents. The team agrees where to find decisions, lessons, and tickets. |
| **Repository Bootstrap** | Define the repository, visibility, and administrative owner. Use main and short-lived work branches. Agree on pull requests and main-branch protection. | A preparation pull request follows the agreed workflow. Repository rules match available access. |
| **Agent Access Model** | Identify the account or integration that will act on GitHub. Authorize required actions in Issues and Projects, including creating and editing sprint options and assigning issues to a sprint. Define who administers the repository and who can merge. | The team separately validates write access in Issues and Projects. The PM creates and edits a sprint option and confirms the issue remains assigned to it. |
| **Work Tracking Setup** | Create a GitHub Projects board with Todo → In Progress → In Review → Done and a Sprint field with one option per milestone, using matching numbers. Use GitHub Issues for Engineering Tasks, User Stories, and Bug Reports, with a title, objective, and completion criterion. | A setup issue appears on the board with clear criteria and can be linked to its pull request. |
| **Application Foundation** | Choose initial architecture, configure React Native, environments, and dependencies for the first build. Prepare the setup guide, initial suite, and CI checks. Record durable decisions in ADRs as they arise. | From a clean checkout, the developer can follow the guide, run tests, and build the app. CI runs the agreed checks on the pull request. |

For the GitHub access and work-tracking phases, follow [Validate agent access and set up the GitHub Projects board](github-issues-and-projects-setup.md). These rows form the preparation plan. As GitHub becomes available, create executable tasks as issues and track them on the board.

**Milestone 1 access-validation status:** complete in [issue #1](https://github.com/devatilaoliveira/ProjectTDD/issues/1). The account devatilaoliveira created, commented on, and edited tickets through the connector; moved the card on the [ProjectTDD board](https://github.com/users/devatilaoliveira/projects/1); and created and edited all seven Sprint options, confirming the issue retained the same Sprint 4 option ID after its description changed. The issue is closed and the card is Done. See the [event record](../../role-play/project-events/milestone-01-github-access-validation.md).

A technical issue is ready when its expected result is verifiable. A functional issue is ready when the behavior to implement has observable criteria. During delivery review, use test results and the pull request to discuss TDD decisions.