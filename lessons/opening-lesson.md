# Lesson 1 — From Contract to First Test

This lesson connects a scope agreement to the first test a developer can write. To use it at the start of the simulation, read the [scope agreement](../role-play/project-events/milestone-01-scope-agreement.md) and the [milestone schedule](../role-play/milestone-schedule.md). Use terms that help the discussion and record questions in the Tech Lead memory.

## From Industry to Software

| Familiar practice | English term | How it appears in the project |
| --- | --- | --- |
| Boundaries of contracted work | *Scope of Work* | Discovery defines the first scope. New flows require a scope and priority decision. |
| Project stage and delivered item | *Milestone* and *Deliverable* | Milestone 4 confirms the engineering foundation. A reproducible development build is its verifiable deliverable. |
| Requirement and approval condition | *Requirement* and *Acceptance Criterion* | A requirement describes a need. A criterion describes an observable condition for accepting the delivery. The plural is *Acceptance Criteria*. |
| Test method and equipment | *Test Procedure*, *Test Environment*, and *Test Tools* | QA records preconditions, steps, and expected results. When relevant, include the device or emulator, operating-system version, app version, and test accounts. |
| Control plan | *Test Strategy*, *Test Plan*, and *Test Execution Schedule* | The strategy defines the approach. The plan details scope and validation resources. The execution schedule says what runs on each change and before a milestone, as the project requires. Automation triggers may be configured in the CI pipeline. |
| Agreed technical design | *Specification*, *Design Specification*, or *Interface Specification* | The right document depends on the decision. A prototype may guide the interface. An API Contract describes how the app and server communicate. An agreement about behavior may live in the functional specification and criteria. |
| Quality limit or target | *Quality Target* or *Performance Threshold* | For a measurable requirement, the team agrees on the metric, limit, and measurement method. A teaching example could measure login latency in a defined environment. Use Process Capability or Sigma Level only when the metric and method match those concepts. |
| Link between requirement and verification | *Requirements Traceability* | Link each test scenario to an acceptance criterion and record evidence for review. |
| Client review and internal improvement | *Customer Acceptance*, *Sprint Review*, and *Sprint Retrospective* | The Client decides whether the agreed delivery is accepted. In a Sprint Review, the team and stakeholders inspect the increment and discuss adaptations. In a retrospective, the team evaluates how it worked. |

## When to Start TDD

“Sufficiently understood behavior” is descriptive. In practice, try to write a testable acceptance criterion that distinguishes the expected result from an unexpected one. *Definition of Ready* is a term some teams use for an agreement that a work item is ready to start. That agreement applies to the work item. You can identify a testable behavior even when other parts of the delivery remain unclear.

Use a fictional login example. For a test account:

- **Given** an enabled account,
- **When** the user submits valid credentials,
- **Then** the app opens the authenticated area.

Given/When/Then organizes preconditions, action, and result. The first flow's criteria will come from discovery.

Ask the developer which part of this example they want to observe first and why. If they choose the screen transition, they could simulate a success response in a component test. If they want to verify server behavior for a valid account, they could start with an integration test. Ask what each choice proves and what behavior still needs verification.

In Red–Green–Refactor, the developer writes a test and sees it fail for the expected reason (Red), makes the smallest change that passes (Green), then improves the structure while keeping tests green (Refactor). They choose the next behavior based on what remains to satisfy the criterion. QA validation and Client acceptance use delivery evidence according to the agreed scope.