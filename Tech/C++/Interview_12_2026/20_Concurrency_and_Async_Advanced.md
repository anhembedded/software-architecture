---
title: "Concurrency and Async Advanced"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Concurrency and Async Advanced

[[00_CV_Interview_Extension_Map|Extension index]] · [[09_Concurrency_and_IPC]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is a race condition versus a data race?

**Spoken answer**

A race condition means the result depends on the order or timing of operations. A data race is a specific problem involving conflicting memory accesses without proper synchronization. In C++, a data race causes undefined behavior.

> [!note]- Technical notes and follow-up
> Two potentially concurrent conflicting actions, at least one non-atomic, without happens-before. A race condition can exist even when every individual access is synchronized.

## 2. What is a deadlock?

**Spoken answer**

A deadlock happens when tasks or threads wait for each other and none can continue. I reduce this risk by using a consistent lock order, limiting lock scope and avoiding callbacks while holding locks.

> [!note]- Technical notes and follow-up
> Four classic necessary conditions: mutual exclusion, hold and wait, no preemption, circular wait. Use `std::scoped_lock` for multiple mutexes where appropriate.

## 3. What are atomics and memory ordering?

**Spoken answer**

Atomics let threads access shared values without data races on those atomic objects. Memory ordering controls how those accesses relate to other operations. I use the simplest correct synchronization model first.

> [!note]- Technical notes and follow-up
> `std::atomic` is not always lock-free. Relaxed provides atomicity but not general publication; release/acquire can establish synchronization if the load observes the relevant release. Default sequential consistency is easier to reason about.

## 4. What is a condition variable?

**Spoken answer**

A condition variable lets a thread wait until a condition becomes true instead of continuously checking it. I protect the condition with a mutex and use a predicate when waiting.

> [!note]- Technical notes and follow-up
> `cv.wait(lock, [&]{ return ready; });` handles spurious wakeups. Update shared predicate under the correct lock; notifications are not stored as state.

## 5. What is a thread pool?

**Spoken answer**

A thread pool reuses a limited number of worker threads to execute tasks. It avoids creating a new thread for every job and can control resource usage. A good design also defines queue limits and shutdown behavior.

> [!note]- Technical notes and follow-up
> Distinguish CPU-bound and I/O-bound jobs. Consider bounded queues, backpressure, cancellation, exceptions and worker lifetime.

## 6. What is the difference between concurrency, parallelism and asynchronous execution?

**Spoken answer**

Concurrency is about managing several activities at the same time. Parallelism means executing them at the same instant. Asynchronous execution means the caller can continue while another operation is pending.

> [!note]- Technical notes and follow-up
> An event loop may be concurrent without parallelism. Async does not automatically mean a separate thread or nonblocking implementation.

## 7. How do you design cooperative cancellation?

**Spoken answer**

I provide a cancellation signal that workers check at safe points. When cancellation is requested, tasks stop accepting new work, clean up their resources and exit in a controlled way.

> [!note]- Technical notes and follow-up
> C++20 `std::stop_token` and Python task cancellation are different mechanisms. Define timeout, cleanup ownership, error handling and what cannot be cancelled safely.

## 8. What is backpressure?

**Spoken answer**

Backpressure is a way to prevent producers from overwhelming consumers. When the system is full, it can slow producers down, reject new work or apply a defined drop policy.

> [!note]- Technical notes and follow-up
> Use bounded queues; choose block, reject, drop or coalesce based on requirements. Measure queue depth, latency and dropped work.

## Active recall

- [ ] What is a race condition versus a data race?
- [ ] What is a deadlock?
- [ ] What are atomics and memory ordering?
- [ ] What is a condition variable?
- [ ] What is a thread pool?
- [ ] What is the difference between concurrency, parallelism and asynchronous execution?
- [ ] How do you design cooperative cancellation?
- [ ] What is backpressure?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
