---
title: "PIC Assembly and Firmware Migration"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# PIC Assembly and Firmware Migration

[[00_CV_Interview_Extension_Map|Extension index]] · [[15_STM32_and_ARM_Cortex_M]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is the difference between PIC assembly and C?

**Spoken answer**

Assembly describes processor instructions directly. C expresses the same logic at a higher level, making the code easier to structure and test. However, the generated code must still meet hardware and timing requirements.

> [!note]- Technical notes and follow-up
> PIC families differ in instruction width, banking, working registers and stack behavior. Identify the exact device from your project; do not assume PIC16 or PIC18.

## 2. How would you migrate legacy assembly firmware to C?

**Spoken answer**

I first understand the existing behavior, including register access, state transitions and timing. Then I separate hardware-dependent code from application logic. I migrate in small parts and compare each part against the original behavior.

> [!note]- Technical notes and follow-up
> Recover requirements from code and tests; pay attention to carry flags, arithmetic overflow, interrupt behavior, bank selection and reset values. Avoid changing behavior and architecture at the same time without validation.

## 3. How do you verify functional equivalence?

**Spoken answer**

I compare the old and new implementations using the same inputs and expected outputs. I include normal operations, boundary conditions and error cases. For timing-sensitive behavior, I also compare measurements on the target.

> [!note]- Technical notes and follow-up
> Golden traces, test vectors, hardware-in-loop where available, state transition coverage and documented exceptions. Functional equivalence is not proof of safety or regulatory compliance.

## 4. Why separate hardware and application logic?

**Spoken answer**

It makes the application easier to understand, test and change. The hardware layer manages device-specific operations, while application modules focus on behavior. This reduces the impact of hardware changes.

> [!note]- Technical notes and follow-up
> A small interface or function-pointer table can be enough in C. Avoid creating heavy abstractions for every register operation.

## 5. What risks matter in medical firmware migration?

**Spoken answer**

Changes to timing, control logic and error handling can affect expected device behavior. I would identify critical requirements, preserve traceability and test both normal and failure conditions before accepting a change.

> [!note]- Technical notes and follow-up
> This is a general engineering answer, not a claim of IEC 62304 compliance. Prepare your actual pump test cases and approval boundaries without confidential details.

## Active recall

- [ ] What is the difference between PIC assembly and C?
- [ ] How would you migrate legacy assembly firmware to C?
- [ ] How do you verify functional equivalence?
- [ ] Why separate hardware and application logic?
- [ ] What risks matter in medical firmware migration?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
