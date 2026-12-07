---
title: "Event Driven Runtime Design"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Event Driven Runtime Design

[[00_CV_Interview_Extension_Map|Extension index]] · [[24_Software_Architecture_and_SOLID]] · [[20_Concurrency_and_Async_Advanced]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is event-driven architecture?

**Spoken answer**

In event-driven architecture, components react to events instead of directly controlling every other component. It can reduce direct dependencies and make extension easier. However, it also makes event order and failure handling important.

> [!note]- Technical notes and follow-up
> Distinguish synchronous observer callbacks, async event queues and external brokers. Define contracts, ordering, delivery and subscription lifetime.

## 2. What is the difference between a command, a query and an event?

**Spoken answer**

A command requests an action. A query asks for information without intending to change business state. An event describes something that has already happened. Keeping these concepts separate helps clarify the purpose of each message.

> [!note]- Technical notes and follow-up
> A command may return a result; a query may produce technical effects such as logging. CQRS is a broader architectural choice, not required by separate message types.

## 3. How would you design an extension lifecycle?

**Spoken answer**

I define clear stages such as registration, initialization, start and stop. I make dependencies and ownership explicit and define how failures are handled. Shutdown should release resources in a predictable order.

> [!note]- Technical notes and follow-up
> This is a design answer, not a confirmed Sagittarius implementation. Verify actual lifecycle states, ordering, dependency cycles, rollback and repeated start/stop.

## 4. How do you manage dependency lifetimes in a runtime?

**Spoken answer**

I decide which services belong to the whole application, which belong to a smaller scope and which are created for individual operations. I also define who is responsible for cleanup.

> [!note]- Technical notes and follow-up
> Common DI concepts: singleton, scoped and transient; actual implementation must be confirmed. Watch for long-lived objects holding short-lived dependencies.

## 5. How do you design a scheduler?

**Spoken answer**

I define when work becomes ready, how it is selected, and how concurrency is limited. I handle failures, cancellation and shutdown as part of the design. I also measure queue delays and execution time.

> [!note]- Technical notes and follow-up
> Consider time source, monotonic clocks, task priorities, fairness, overlapping periodic work, bounded queues and cancellation semantics.

## 6. What can go wrong in event-driven systems?

**Spoken answer**

Events may be delivered late, handled in the wrong order or processed more than once, depending on the system. Slow consumers can also build up a backlog. I define the expected behavior and add visibility into failures.

> [!note]- Technical notes and follow-up
> Do not assume at-least-once delivery for an in-process bus. Make delivery guarantees explicit; consider idempotency, correlation IDs and error isolation where required.

## 7. How would you explain Sagittarius Engine in one minute?

**Spoken answer**

Sagittarius Engine is my open-source Python project. I designed it as a reusable application runtime with extension lifecycle management, dependency injection, command and query dispatching, and event-driven communication. It also includes concurrent execution, background services and runtime diagnostics. The project helps me explore how to build a modular and observable application runtime.

> [!note]- Technical notes and follow-up
> CV-backed summary only. Prepare actual architecture diagram, example extension, dispatch flow, cancellation demo, tests and limitations. Repository content was not accessible during this review.

## Active recall

- [ ] What is event-driven architecture?
- [ ] What is the difference between a command, a query and an event?
- [ ] How would you design an extension lifecycle?
- [ ] How do you manage dependency lifetimes in a runtime?
- [ ] How do you design a scheduler?
- [ ] What can go wrong in event-driven systems?
- [ ] How would you explain Sagittarius Engine in one minute?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
