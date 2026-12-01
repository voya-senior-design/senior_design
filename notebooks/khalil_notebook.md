# Voya Design Notebook — Tessneem Khalil

**Team:** Salwa Syed and Tessneem Khalil  
**Advisor:** Dr. Jillian Aurisano  
**Project:** Voya — weather-based travel discovery and social itinerary platform

> **Retrospective record:** These weekly entries reconstruct the collaborative work completed during the design semester from the project artifacts and team recollection. Both teammates worked together on the shared design activities. The hour allocations below have been confirmed by the team.

## Weekly entries

### Week 1: Project kickoff and direction

**Work:** We established Voya as our senior design project and aligned on the problem we wanted to address: making travel planning more informed through seasonal context, real traveler experiences, and transparent cost information. We discussed the project's broad purpose and began defining its scope.

**Decisions and outcomes:** Establish the project direction and focus on travel discovery, cost transparency, and itinerary sharing.

**Challenges and considerations:** Clarifying the project's scope and identifying which ideas should be prioritized for the design semester.

**Hours:** 3

### Week 2: Problem definition and scope

**Work:** We refined the problem space around budget-conscious travel planning and the difficulty of evaluating destinations using scattered and inconsistent information. We discussed how Voya could combine destination discovery, reported spending, and reusable itineraries and began distinguishing core features from ideas outside our scope.

**Decisions and outcomes:** Focus the platform on destination discovery, traveler-reported costs, and shared itineraries, rather than expanding into unrelated travel services.

**Challenges and considerations:** Balancing the project's ambitions against a manageable design scope.

**Hours:** 3

### Week 3: Stakeholders and user needs

**Work:** We considered primary and secondary stakeholders, including budget-conscious travelers, travelers sharing itineraries, people adapting existing plans, and people handling concerns about inaccurate cost data. We used these stakeholder needs to guide the user goals and feature priorities.

**Decisions and outcomes:** Identify key stakeholder groups and use their needs to guide the user stories.

**Challenges and considerations:** Representing both the primary traveler and less visible stakeholders, such as those responding to cost-data complaints.

**Hours:** 3

### Week 4: User stories, use case, and acceptance criteria

**Work:** We developed US-01 through US-05 and expanded UC-01 for viewing a transparent cost breakdown. We considered the expected behavior when sufficient data exists, when only limited data is available, and when no data exists. We documented AC-01.1 and AC-01.2 to define the main and no-data outcomes.

**Decisions and outcomes:** Connect the user stories and use case to observable acceptance criteria, including limited-data and no-data states.

**Challenges and considerations:** Ensuring that cost estimates do not imply confidence when the underlying sample is too small or unavailable.

**Hours:** 3

### Week 5: D0 high-level design

**Work:** We worked on the high-level architecture and identified the major system components and their relationships. We considered how the web client, API layer, itinerary service, cost aggregation, season search, feedback console, and data store fit together and how their interfaces support the user goals.

**Decisions and outcomes:** Organize the system into major components and describe the overall interactions and interfaces.

**Challenges and considerations:** Making the architecture understandable while keeping responsibilities separated.

**Hours:** 3

### Week 6: D1 detailed design

**Work:** We refined the detailed design, including component responsibilities, data and service relationships, interface expectations, technology decisions, and the itinerary and cost aggregation workflows. We considered how requirements would be realized by components and which assumptions would need validation.

**Decisions and outcomes:** Develop the high-level architecture into a more concrete design of data, service behavior, and interfaces.

**Challenges and considerations:** Making the design sufficiently detailed for implementation without treating design assumptions as validated implementation outcomes.

**Hours:** 3

### Week 7: D2 design refinement and review

**Work:** We refined component behavior, interface details, state handling, and edge cases. We considered failure handling, access control, concurrency, privacy, and how the system should behave when external data or user actions are incomplete, conflicting, or unsuccessful.

**Decisions and outcomes:** Refine behavior and document edge cases, failure conditions, and interaction details.

**Challenges and considerations:** Account for concurrency, failure recovery, and privacy concerns in the design.

**Hours:** 3

### Week 8: Requirements and architecture alignment

**Work:** We revisited the architecture against the project requirements and user stories, checking that the component breakdown and planned behaviors aligned with the intended scope. We discussed dependencies, component responsibilities, design tradeoffs, and documentation gaps.

**Decisions and outcomes:** Review the design against the project's requirements and user stories and refine documentation alignment.

**Challenges and considerations:** Keeping the requirements, architecture, and scope consistent as the design became more detailed.

**Hours:** 3

### Week 9: Testing strategy and traceability

**Work:** We developed the testing approach around requirement coverage and traceability. We considered component, integration, system, performance, privacy, failure-condition, and usability testing, and how test cases would map to requirements and designed components.

**Decisions and outcomes:** Plan validation at multiple levels and connect test cases back to requirements.

**Challenges and considerations:** Ensure requirements could be validated through defined tests and observable outcomes.

**Hours:** 3

### Week 10: Test plan development

**Work:** We refined test scenarios, steps, expected outcomes, environment assumptions, and pass/fail criteria. The repository test plan references TC-001 through TC-055, including additional cases TC-034 through TC-055. We considered boundary conditions, error handling, access control, reliability, and performance requirements.

**Decisions and outcomes:** Consolidate test cases and document testing environments, criteria, and milestone-linked test activities.

**Challenges and considerations:** Distinguish test plans and expected results from tests actually executed.

**Hours:** 3

### Week 11: Component and interface refinement

**Work:** We revisited component responsibilities and interface contracts, considering how the client and API would communicate, how domain errors would be mapped, and how the services would interact with stored data and external providers. We refined the documentation to support the next implementation phase.

**Decisions and outcomes:** Refine interface expectations, component boundaries, and implementation handoff documentation.

**Challenges and considerations:** Clarifying dependencies and interface expectations before implementation begins.

**Hours:** 3

### Week 12: Task breakdown and dependencies

**Work:** We organized planned implementation into 16 tasks across the system components. We identified owners, dependencies, support effort, and relationships between tasks and the architecture. We reviewed the task breakdown as an implementation plan for the next semester.

**Decisions and outcomes:** Break the design into actionable implementation tasks with ownership and dependencies.

**Challenges and considerations:** Assigning work while planning for collaboration, reviews, and integration.

**Hours:** 4

### Week 13: Timeline, effort, and risks

**Work:** We developed the implementation milestones, schedule, effort matrix, and risk register. We reviewed dependencies, buffers, and mitigation strategies for risks such as limited sample data, external provider reliability, performance, scheduling conflicts, and scope creep.

**Decisions and outcomes:** Prepare an implementation roadmap, estimates, milestone evidence, and risk mitigations.

**Challenges and considerations:** Account for external dependencies and schedule risks in the planned implementation.

**Hours:** 4

### Week 14: Final report, presentation, and handoff

**Work:** We consolidated the design-stage work into the final report and presentation, revisiting the project overview, user needs, requirements, architecture, testing, tasks, schedule, and risks. We reflected on design decisions and prepared documentation for the implementation semester.

**Decisions and outcomes:** Consolidate the semester's design artifacts into a report and presentation that can guide implementation.

**Challenges and considerations:** Providing a coherent design handoff while identifying planned work and validation that remain for the next semester.

**Hours:** 4

## Total hours

**Total documented hours: 45 hours.**

## Semester summary

Throughout the design semester, we collaboratively developed Voya from a project concept into a documented design plan. Our work included problem definition and scope, stakeholder analysis, user stories, use cases and acceptance criteria, high-level and detailed architecture, component responsibilities, requirements alignment, test planning and traceability, task allocation, milestones, effort estimates, and risk analysis. We created a design handoff to guide implementation in the following semester. The artifacts document planned behavior and planned validation; they do not claim that implementation or planned tests were completed during the design semester.
