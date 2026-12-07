---
title: "Software Architecture and SOLID"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Software Architecture and SOLID

[[00_CV_Interview_Extension_Map|Extension index]] · [[CPP_OOP_Principles_and_Rule_of_Five]] · [[13_Software_Engineering_and_Quality]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is software architecture?

**Spoken answer**

Software architecture defines the main parts of a system, their responsibilities and how they interact. It helps us manage change and important requirements such as reliability, performance and testability. Good architecture fits the actual problem.

> [!note]- Technical notes and follow-up
> Architecture decisions involve constraints and trade-offs. A diagram alone is not architecture; describe dependency direction and runtime interactions.

## 2. What is Clean Architecture?

**Spoken answer**

Clean Architecture separates business rules from frameworks and external systems. The main idea is that core logic should not depend directly on details such as databases, UI or hardware. This makes important behavior easier to test and change.

> [!note]- Technical notes and follow-up
> Dependency rule: source-code dependencies point toward higher-level policy. Use interfaces/adapters where useful; do not force every small embedded module into multiple layers.

## 3. What are the SOLID principles?

**Spoken answer**

SOLID is a set of design principles that helps keep software easier to change. It focuses on clear responsibilities, extension, valid substitution, focused interfaces and dependency direction. I treat them as guidance, not rigid rules.

> [!note]- Technical notes and follow-up
> SRP: reason to change; OCP: extend without unnecessary modification; LSP: preserve behavioral contracts; ISP: focused interfaces; DIP: high-level policy not dependent on low-level details.

## 4. What is dependency injection?

**Spoken answer**

Dependency injection means giving an object the dependencies it needs instead of making it create them internally. This makes dependencies explicit and helps testing. It can be as simple as passing a dependency through a constructor.

> [!note]- Technical notes and follow-up
> Example: `Controller(Driver& driver)`. DI is one way to implement dependency inversion; a DI container is optional. Consider lifetime, ownership and composition root.

## 5. What is modular architecture?

**Spoken answer**

A modular architecture divides a system into parts with clear responsibilities and interfaces. I try to keep each module focused and reduce dependencies between modules. This makes changes easier to understand and test.

> [!note]- Technical notes and follow-up
> Define public contracts, dependency rules and ownership. Prefer meaningful boundaries rather than creating many tiny modules without purpose.

## 6. What is coupling and cohesion?

**Spoken answer**

Coupling describes how much modules depend on each other. Cohesion describes how closely the responsibilities within a module belong together. I aim for low unnecessary coupling and strong cohesion.

> [!note]- Technical notes and follow-up
> Some coupling is required for collaboration. Measure change impact, shared assumptions and dependency direction, not only number of imports.

## 7. When do you use composition instead of inheritance?

**Spoken answer**

I use composition when a class needs a capability rather than being a specific kind of another class. It gives more flexibility and often makes testing easier. I use inheritance when the relationship is meaningful and the contract can be preserved.

> [!note]- Technical notes and follow-up
> Prefer substitutable interfaces over inheritance only for code reuse. Embedded designs can also use static polymorphism if runtime dispatch is not required.

## 8. Which design patterns are useful in embedded systems?

**Spoken answer**

I choose patterns based on the problem. For example, State can clarify control logic, Adapter can isolate hardware APIs, and Observer can notify components about changes. I avoid introducing patterns just to make the code look more advanced.

> [!note]- Technical notes and follow-up
> Also review Strategy, Factory, Command and Facade. Describe consequences: allocation, dispatch overhead, lifetime, event order and testability.

## 9. How do you make a technical decision?

**Spoken answer**

I start with requirements and constraints. Then I compare realistic options, including risks and maintenance cost. If the decision is uncertain, I run a small experiment and record why I selected the final approach.

> [!note]- Technical notes and follow-up
> Prepare a real example: alternative options, criteria, decision, evidence, result and what you would change. Do not invent an outcome.

## Active recall

- [ ] What is software architecture?
- [ ] What is Clean Architecture?
- [ ] What are the SOLID principles?
- [ ] What is dependency injection?
- [ ] What is modular architecture?
- [ ] What is coupling and cohesion?
- [ ] When do you use composition instead of inheritance?
- [ ] Which design patterns are useful in embedded systems?
- [ ] How do you make a technical decision?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
