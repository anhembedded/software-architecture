---
title: "Embedded Communication and Control"
tags: [interview, embedded, b2]
priority: medium
status: to-review
---

# Embedded Communication and Control

[[00_CV_Interview_Extension_Map|Extension index]] · [[12_Embedded_Architecture_and_Protocols]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. How do UART, SPI and I2C differ?

**Spoken answer**

UART is asynchronous point-to-point serial communication. SPI uses a clock and chip-select signals and is often suitable for fast peripheral communication. I2C uses a shared two-wire addressed bus. I choose based on speed, wiring and device requirements.

> [!note]- Technical notes and follow-up
> UART needs matching baud and frame settings; SPI needs compatible clock polarity and phase; I2C uses open-drain signals and pull-ups. No universal speed ranking for all devices.

## 2. What is CAN?

**Spoken answer**

CAN is a message-based bus designed for reliable communication between controllers. Nodes arbitrate access using message identifiers. It is widely used in automotive and industrial systems.

> [!note]- Technical notes and follow-up
> Standard and extended identifiers, arbitration, error detection, bus termination, CAN versus CAN FD. Study topic only; CV does not establish hands-on CAN work.

## 3. How would you debug a communication failure?

**Spoken answer**

I start by checking power, wiring and configuration. Then I inspect the signals or logs to see whether the problem is at the electrical, protocol or application level. I change one variable at a time and verify the result.

> [!note]- Technical notes and follow-up
> Logic analyzer or oscilloscope if available; confirm baud, clock, framing, address, timeout and checksum. Do not assume all tools were used in your projects.

## 4. What is a state machine?

**Spoken answer**

A state machine models behavior using states, events and transitions. It makes control logic explicit and easier to test. I find it useful when a system reacts differently depending on its current state.

> [!note]- Technical notes and follow-up
> Define entry/exit actions, transition guards, illegal events and timeout behavior. Avoid uncontrolled shared state.

## 5. What is the difference between a PLC and MCU control system?

**Spoken answer**

A PLC provides an industrial control platform with built-in I/O and engineering tools. An MCU solution offers more control over hardware and software but requires more custom development and validation.

> [!note]- Technical notes and follow-up
> Consider environmental requirements, isolation, determinism, maintainability, fail-safe behavior and certification. Prepare actual reasons for the INT project replacement.

## Active recall

- [ ] How do UART, SPI and I2C differ?
- [ ] What is CAN?
- [ ] How would you debug a communication failure?
- [ ] What is a state machine?
- [ ] What is the difference between a PLC and MCU control system?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
