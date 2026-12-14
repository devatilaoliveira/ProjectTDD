# Milestone 1 — Technical Scope and Acceptance Agreement

*Statement of Work (SoW) — initial version of the fictional engagement*

| Party | Meeting representative |
| --- | --- |
| Fire Department of the São Paulo State Military Police (CBPMESP) | **Capt. Vilas Boas**, Client representative and acceptance owner |
| Aurora's Software | **Tech Lead**, technical representative and owner of the engineering commitment |

At the Milestone 1 meeting, Capt. Vilas Boas described the need for a mobile application. The Tech Lead proposed that the team map user needs, design the experience, prepare the technical foundation, and deliver demonstrable flows with test evidence. They agreed on the project stages, responsibilities, and evaluation approach.

## 1. Project Objective and Scope of Work

Aurora's Software will develop a **React Native** application for the users and flows the Client prioritizes during discovery. The work includes product conception, requirements, design, initial architecture, environments, implementation, verification, demonstration, and handover for acceptance testing.

The first increment will be a flow that lets a user complete a useful task. Capt. Vilas Boas and the PM will choose the flow when discovery closes, considering value, risks, and dependencies. The agreed scope and criteria form the *Requirements Baseline*: the version of requirements the team will use to design, implement, and verify the delivery. Adding flows follows the scope-change process.

React Native is the initial technology constraint. The technical team will make the remaining decisions based on product requirements. During foundation work, the developer and Tech Lead will choose the tools and libraries needed for the first build. Durable decisions will be recorded in Architecture Decision Records (ADRs). If a significant feasibility question arises, the team may run a short Technical Spike with a specific question and expected result.

## 2. Deliverables and Milestone Reviews

Milestones follow the [schedule](../milestone-schedule.md). Each milestone review checks its deliverables and completion conditions.

| Milestone | Deliverables and review evidence |
| --- | --- |
| **1 — Scope Agreement** | This Statement of Work records the responsibilities, delivery cycle, and acceptance approach agreed by Capt. Vilas Boas and the Tech Lead. |
| **2 — Product Discovery and Requirements Baseline** | The PM and Client describe users, tasks, flows, profiles, constraints, and priorities. The team documents Functional Requirements and Quality Attributes, selects the first flow, and records its Acceptance Criteria. The Client confirms the scope. Open questions identify an owner and the decision they depend on. |
| **3 — Product Design and Design Handoff** | The Designer delivers flows, a prototype, typography, Design Tokens, a visual component library, and specifications for every screen in the agreed scope. The package includes navigation, relevant states, and accessibility. The developer and QA review feasibility and test conditions with the Designer. |
| **4 — Engineering Foundation** | The developer completes repository preparation started after the agreement, defines initial architecture, installs dependencies, and configures environments and Continuous Integration (CI). The Tech Lead reviews ADRs and confirms the team can obtain the code, build the app, and run the initial suite by following the Setup Guide. See the [foundation plan](../../docs/engineering/foundation-plan.md). |
| **5 — First Product Increment** | The developer implements the flow in the app and any required backend layers. The team delivers an identifiable build, TDD evidence, QA scenarios, and traceability between criteria and tests. The increment is available in the agreed environment for a demo. |
| **6 — Product Demo and Customer Acceptance** | Capt. Vilas Boas attends the demo and may run User Acceptance Testing (UAT) scenarios with QA. The PM records feedback, the acceptance decision, defects, and change requests. |
| **7 — Access Validation and Handover for Acceptance Testing** | QA checks every in-scope profile/action combination in the Access Control Matrix, including permitted and blocked operations. The team delivers an acceptance-ready version, release notes, verification results, run instructions for the agreed environment, and recorded follow-ups. |

## 3. Quality Requirements and Verification

**Measurable requirements.** During discovery, Capt. Vilas Boas describes real operating conditions. The team converts relevant conditions into verifiable requirements, such as supported devices and operating-system versions, accessibility, response time, and behavior on constrained networks. Each approved performance target includes a metric, threshold, reference environment, measurement method, and pass criterion. Numeric targets remain open until usage conditions and the method are agreed.

**Test strategy and plan.** The Tech Lead and QA prepare a Test Strategy with the test types and risks covered by each layer. The Test Plan specifies conditions, devices or emulators, versions, profiles, test data, execution frequency, and evidence to record. The team decides which checks run on each change in CI and which run in a test environment before a milestone review. QA documents steps and expected results in Test Procedures for scenarios that need controlled execution.

**Coverage and traceability.** Before acceptance, each increment criterion must have an associated verification scenario and recorded result. The Requirements Traceability Matrix (RTM) links requirements, criteria, tests, and evidence. During foundation work, the developer and Tech Lead define how to measure Code Coverage, what code is included, and whether to use a Quality Gate. A percentage becomes an acceptance condition only when the Client agrees to the metric and measurement scope.

## 4. Required Test-Driven Development Practice

The developer uses TDD to introduce and change verifiable behavior. The team clarifies the criterion, and the developer selects the appropriate layer, such as a Unit Test, Component Test, or Integration Test. A flow that crosses the system may also need an End-to-End Test (E2E). Preparation work, such as configuring a repository or environment, has its own completion checks.

1. **Red.** Write a test for the next behavior and run it to confirm it fails for the expected reason.
2. **Green.** Make the smallest change that satisfies the behavior and run the test again.
3. **Refactor.** Improve the structure if needed while preserving behavior, and rerun relevant checks.
4. **Regression Test.** When fixing a reproducible defect, capture the incorrect behavior in a test before the fix whenever it can be automated appropriately.

The team's Definition of Done includes reviewed code, relevant passing tests, traceable criteria, and recorded evidence. The developer records examples of the Red and Green stages they observed. QA checks the delivery against the criteria and documents what was executed. The Client decides acceptance based on the delivery results.

## 5. Ownership, Acceptance, and Change Control

- **Capt. Vilas Boas, Client.** Confirms users, priorities, and business rules. Validates the access matrix with the team and decides whether submitted deliveries are accepted.
- **PM.** Leads discovery, manages the Product Backlog in GitHub Issues, and tracks work in GitHub Projects. Coordinates milestones and records decisions. Short progress and learning reviews may occur as work advances.
- **Tech Lead.** Owns Aurora's Software's technical decisions, mentors the developer, reviews architecture and tests, and explains engineering terms in English during the simulation lessons.
- **Product Designer.** Defines the experience, prepares the Design Handoff, and clarifies component and screen behavior.
- **Developer.** Prepares the technical foundation, implements flows, writes tests, and presents evidence of decisions and verification.
- **QA.** Prepares and runs scenarios, records evidence and defects, and supports the Client during acceptance testing.

The PM records the Client's decision as **accepted**, **accepted with agreed follow-ups**, or **returned for correction**. The record identifies the build, verified criteria, and disposition of each follow-up. If a request changes approved scope, the PM opens a Change Request. The team assesses its impact on design, architecture, tests, and milestones. The Client approves the change before it becomes part of the agreed requirements baseline.

## Meeting Outcome

Capt. Vilas Boas and the Tech Lead confirmed the scope agreement and assigned the PM to open discovery. The opening lesson prepares the developer for that conversation. The Tech Lead introduces the agreement's terms, explains how a requirement becomes verifiable, and leads a short Red–Green–Refactor exercise. The developer chooses the test and writes the code when implementation begins. See the [opening lesson](../../lessons/opening-lesson.md).