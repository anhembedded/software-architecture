---
title: "FreeRTOS and Real Time"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# FreeRTOS and Real Time

[[00_CV_Interview_Extension_Map|Extension index]] · [[09_Concurrency_and_IPC]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is an RTOS?

**Spoken answer**

An RTOS provides scheduling and synchronization tools for tasks with timing requirements. Its main purpose is predictable response, not simply high speed. A real-time system must produce correct results within required time limits.

> [!note]- Technical notes and follow-up
> Hard deadlines cannot be missed without unacceptable consequences; soft deadlines degrade quality. An RTOS alone does not guarantee deadlines.

## 2. How does FreeRTOS scheduling work?

**Spoken answer**

FreeRTOS usually runs the highest-priority ready task. If preemption is enabled, a more urgent task can preempt a lower-priority one. Equal-priority tasks may share CPU time depending on configuration.

> [!note]- Technical notes and follow-up
> Ready, running, blocked and suspended states; tick rate, time slicing and preemption are configurable. Idle task runs when no higher-priority task is ready.

## 3. What is a context switch?

**Spoken answer**

A context switch saves the execution state of one task and restores another. This lets several tasks share one CPU. It has a cost, so I avoid unnecessary switching in timing-sensitive paths.

> [!note]- Technical notes and follow-up
> Registers, stack pointer and scheduling state are involved. Cortex-M FreeRTOS ports commonly use PendSV for switching; consult port details.

## 4. When would you use a queue, mutex or task notification?

**Spoken answer**

I use a queue to transfer data between tasks, a mutex to protect shared state and a task notification for simple signaling to a task. The choice depends on ownership and communication needs.

> [!note]- Technical notes and follow-up
> Task notifications can carry a value or act like a semaphore. Mutexes are not for ISR use. ISR queue and notification APIs often have FromISR variants.

## 5. What is priority inversion?

**Spoken answer**

Priority inversion happens when a high-priority task waits for a resource held by a low-priority task, which may be delayed by a medium-priority task. Priority inheritance can reduce the delay.

> [!note]- Technical notes and follow-up
> FreeRTOS mutexes provide priority inheritance; ordinary binary semaphores do not. Keep critical sections short and avoid nested lock complexity.

## 6. How do you communicate with a task from an ISR?

**Spoken answer**

I use an ISR-safe API to signal a task or send data. The handler should finish quickly. If a higher-priority task becomes ready, I request the appropriate yield from the ISR.

> [!note]- Technical notes and follow-up
> Use port-specific ISR yield and permitted interrupt priority range. Never block inside an ISR. Avoid normal mutex APIs there.

## 7. How do you measure task timing and stack use?

**Spoken answer**

I check task execution time, wake-up delay and deadline misses with traces. I also check stack usage and test the worst realistic load. Average CPU usage alone is not enough.

> [!note]- Technical notes and follow-up
> FreeRTOS stack high-water mark is a historical minimum unused stack measure; units depend on API/port. SystemView can show scheduling and interrupt activity; tracing has overhead.

## 8. How do you implement a periodic task?

**Spoken answer**

I use an absolute or fixed-period delay mechanism so the next release is based on the expected schedule, not the time the previous iteration finished. I also define what happens if a deadline is missed.

> [!note]- Technical notes and follow-up
> FreeRTOS `vTaskDelayUntil` or `xTaskDelayUntil` depending on version; tick resolution matters. Consider execution time, jitter and overrun handling.

## 9. How do you avoid RTOS memory problems?

**Spoken answer**

I define memory budgets for tasks, queues and buffers. Where predictable allocation matters, I prefer fixed-size resources or initialization-time allocation. I measure stack use and handle allocation failures.

> [!note]- Technical notes and follow-up
> FreeRTOS supports static allocation where enabled and several heap implementations. Static allocation alone does not prevent stack overflow or races.

## Active recall

- [ ] What is an RTOS?
- [ ] How does FreeRTOS scheduling work?
- [ ] What is a context switch?
- [ ] When would you use a queue, mutex or task notification?
- [ ] What is priority inversion?
- [ ] How do you communicate with a task from an ISR?
- [ ] How do you measure task timing and stack use?
- [ ] How do you implement a periodic task?
- [ ] How do you avoid RTOS memory problems?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
