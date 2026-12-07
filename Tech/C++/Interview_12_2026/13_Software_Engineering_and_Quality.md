---
title: "Software Engineering and Quality"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# Software Engineering and Quality

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is the software development life cycle (SDLC)?

**Spoken answer**

The SDLC describes the activities involved in developing and maintaining software. These include requirements analysis, design, implementation, testing, deployment, and maintenance. The goal is to deliver software that meets the requirements while controlling quality, risk, cost, and schedule. The exact process depends on the project.

| Activity | Typical output |
|---|---|
| Requirements | Agreed requirements, acceptance criteria |
| Design | Architecture, interfaces, detailed design |
| Implementation | Source code and component checks |
| Testing | Unit, integration, system and acceptance evidence |
| Deployment | Released software or firmware |
| Maintenance | Bug fixes, updates, ongoing support |

> [!note]- Technical notes
> These activities need not occur strictly in order. Waterfall, iterative approaches, V-Model and Agile practices organize them differently. CI/CD and automated testing can improve feedback and repeatability.

## 2. What is the difference between SDLC and OOAD?

**Spoken answer**

SDLC describes the overall software development process. OOAD, or Object-Oriented Analysis and Design, is an approach for understanding a problem and designing software around objects, responsibilities, and relationships. OOAD can be used within the analysis and design activities of the SDLC. They solve different problems and do not conflict with each other.

> [!note]- Technical notes
> OOAD may use UML, use cases, class diagrams and interaction models. It is not required for every project and can be applied iteratively. Object-oriented design does not automatically produce good architecture; cohesion, coupling and clear responsibilities matter.

## 3. What is the V-Model?

**Spoken answer**

The V-Model is a development model that links each design or requirements activity with a corresponding testing activity. For example, system requirements are linked to system testing, and detailed design is linked to unit testing. The main benefit is that test planning and traceability start early instead of waiting until implementation is complete. This is useful in projects that need strong verification and documentation.

| Development side | Typical corresponding test |
|---|---|
| User / stakeholder requirements | Acceptance testing |
| System requirements / design | System testing |
| Architecture / interfaces | Integration testing |
| Detailed component design | Unit testing |

> [!note]- Technical notes
> Exact phase names and pairings vary across organizations and standards. Early test planning is not the same as executing every test in parallel with design. The V-Model can be combined with iterative or Agile practices. Change management and traceability are important trade-offs.

## 4. What is Agile, and how is it different from Waterfall?

**Spoken answer**

Agile is an approach that values working software, collaboration, and responding to change. Teams deliver work in smaller steps and use feedback to improve the product. Waterfall usually follows a more sequential plan with clearly defined phases. I think the right approach depends on the project, especially its risks, requirements, and need for traceability.

> [!note]- The four Agile values
> - Individuals and interactions over processes and tools.
> - Working software over comprehensive documentation.
> - Customer collaboration over contract negotiation.
> - Responding to change over following a plan.
> The items on the right still have value. Agile does not require Scrum or fixed-length sprints; those are specific practices.

## 5. How do you prevent hidden bugs in C++ software?

**Spoken answer**

I try to prevent bugs before they reach production. I focus on common sources of difficult issues, such as concurrency, resource ownership, undefined behavior, and unexpected side effects. I use clear design, RAII, code reviews, compiler warnings, and static analysis. I also use runtime diagnostics and tests under realistic loads. My goal is not only to fix bugs, but to make the system easier to understand and verify.

| Risk area | Prevention / detection |
|---|---|
| Concurrency | Explicit synchronization, race analysis, stress tests |
| Resource management | RAII, clear ownership, lifetime review |
| Undefined behavior | Bounds checks, type safety, warnings, sanitizers where supported |
| Side effects | Clear interfaces, limited shared state, code review |
| Logic | Requirements-based tests, edge cases, integration tests |

> [!note]- Technical notes
> The original ranks concurrency first, followed by resource bugs, UB, side effects and logic. Treat this as a personal risk-prioritization heuristic, not a universal measured ranking. High warning levels, static analysis, coding standards, runtime logging, and load testing complement one another. Tools do not replace engineering judgment.

## Quick recall

- SDLC vs OOAD? Whole development process vs analysis/design approach.
- V-Model benefit? Early test planning and traceability.
- Does Agile mean no documentation? No.
- What is proactive quality? Prevent issues by design and detect them early.
