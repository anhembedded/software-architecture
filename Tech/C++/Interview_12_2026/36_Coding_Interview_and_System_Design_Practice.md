---
title: "Coding Interview and System Design Practice"
tags: [interview, embedded, b2]
priority: medium
status: to-review
---

# Coding Interview and System Design Practice

[[00_CV_Interview_Extension_Map|Extension index]] · [[14_Advanced_C_and_Modern_CPP]] · [[24_Software_Architecture_and_SOLID]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. How do you approach a coding problem?

**Spoken answer**

I first clarify the input, expected output and constraints. Then I describe a simple correct solution, consider its time and memory cost, and improve it if needed. I test edge cases before I finish.

> [!note]- Technical notes and follow-up
> Practice: reverse a buffer safely, detect a linked-list cycle, binary search, parse a byte stream, implement a ring buffer. Discuss bounds and integer overflow.

## 2. How would you implement a circular buffer?

**Spoken answer**

I use a fixed-size array and indices for the read and write positions. When an index reaches the end, it wraps to the beginning. I define how to distinguish full from empty and what happens when the buffer is full.

> [!note]- Technical notes and follow-up
> Practice single-thread version first; then single-producer/single-consumer synchronization. Avoid assuming atomics alone make all multi-producer versions correct.

## 3. How would you design a sensor monitoring system?

**Spoken answer**

I separate sensor acquisition, data processing, communication and diagnostics. I define the sampling rate, latency and memory constraints first. I also decide how each part behaves when a sensor or communication link fails.

> [!note]- Technical notes and follow-up
> Hypothetical design exercise: draw tasks, queues, priorities, driver interfaces, error paths, watchdog strategy and tests. Explain one trade-off for each boundary.

## 4. How would you design a reliable message parser?

**Spoken answer**

I define the message format, maximum size and validation rules. I process input incrementally because a complete message may not arrive at once. I handle invalid lengths and corrupted data without accessing outside the buffer.

> [!note]- Technical notes and follow-up
> Practice length checks before indexing, endian conversions, checksum validation, resynchronization and fuzz tests. Do not cast arbitrary bytes to a native struct.

## 5. How would you evaluate an architecture proposal?

**Spoken answer**

I compare it against requirements and constraints, not just how clean the diagram looks. I consider failure isolation, runtime cost, testability and maintenance. I choose the simplest solution that meets the important needs.

> [!note]- Technical notes and follow-up
> Practice comparing one process vs several, queue vs direct call, HAL vs LL, static vs dynamic allocation, and polling vs interrupt. Give a reason and a verification plan.

## Active recall

- [ ] How do you approach a coding problem?
- [ ] How would you implement a circular buffer?
- [ ] How would you design a sensor monitoring system?
- [ ] How would you design a reliable message parser?
- [ ] How would you evaluate an architecture proposal?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
