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

SDLC stands for Software Development Life Cycle. It's a structured process that guides how software is developed, delivered, and maintained. Typically, it starts with gathering and analyzing requirements, followed by system design, implementation, testing, deployment, and ongoing maintenance.

The purpose of the SDLC is to make sure the software meets business and technical requirements while managing quality, cost, schedule, and project risks. Depending on the team and project, the SDLC can follow different models, such as Waterfall, Agile, or Scrum.

| Activity       | Typical output                                    |
| -------------- | ------------------------------------------------- |
| Requirements   | Agreed requirements, acceptance criteria          |
| Design         | Architecture, interfaces, detailed design         |
| Implementation | Source code and component checks                  |
| Testing        | Unit, integration, system and acceptance evidence |
| Deployment     | Released software or firmware                     |
| Maintenance    | Bug fixes, updates, ongoing support               |

> [!note]- Technical notes
> These activities need not occur strictly in order. Waterfall, iterative approaches, V-Model and Agile practices organize them differently. CI/CD and automated testing can improve feedback and repeatability.

## 2. What is the difference between SDLC and OOAD?

**Spoken answer**

SDLC and OOAD are related, but they focus on different things. SDLC, or Software Development Life Cycle, describes the overall process of building and maintaining software, from requirements gathering all the way to deployment and maintenance.

OOAD, which stands for Object-Oriented Analysis and Design, is a design approach used during the analysis and design phases. It focuses on identifying objects, defining their responsibilities, and modeling the relationships between them.

So, I see SDLC as the roadmap for the entire project, while OOAD is one of the techniques used to design the software within that roadmap. They complement each other rather than compete with each other

> [!note]- Technical notes
> OOAD may use UML, use cases, class diagrams and interaction models. It is not required for every project and can be applied iteratively. Object-oriented design does not automatically produce good architecture; cohesion, coupling and clear responsibilities matter.

## 3. What is the V-Model?

**Spoken answer**

The V-Model is a software development model that emphasizes verification and validation throughout the project. The idea is that every development phase has a corresponding testing phase.

For example, requirements are validated through system testing, high-level design is verified through integration testing, and detailed design is verified through unit testing.

One of the main advantages of the V-Model is that testing is planned from the beginning rather than being treated as a separate activity after coding is finished. This improves traceability and helps detect issues earlier in the development process. Because of that, the V-Model is often used in projects where quality, reliability, and documentation are critical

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

Agile and Waterfall are two different approaches to software development. Waterfall follows a sequential process where phases such as requirements, design, implementation, and testing are completed one after another. Changes later in the project can be more difficult and expensive.

Agile, on the other hand, takes an iterative approach. The work is divided into smaller increments or sprints, and the team delivers working software regularly. This allows frequent feedback from stakeholders and makes it easier to adapt to changing requirements.

In my view, Agile works well when requirements are likely to evolve, while Waterfall is often a better fit for projects with stable requirements and strong documentation or regulatory needs

> [!note]- The four Agile values
> - Individuals and interactions over processes and tools.
> - Working software over comprehensive documentation.
> - Customer collaboration over contract negotiation.
> - Responding to change over following a plan.
> The items on the right still have value. Agile does not require Scrum or fixed-length sprints; those are specific practices.

## 5. How do you prevent hidden bugs in C++ software?

**Spoken answer**

I try to prevent bugs before they reach production. 
I focus on common sources of difficult issues, such as concurrency, resource ownership, undefined behavior, and unexpected side effects. I use clear design, RAII, code reviews, compiler warnings, and static analysis. 
I also use runtime diagnostics and tests under realistic loads. 
My goal is not only to fix bugs, but to make the system easier to understand and verify.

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
