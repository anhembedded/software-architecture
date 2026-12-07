---
title: "STM32 and ARM Cortex M"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# STM32 and ARM Cortex M

[[00_CV_Interview_Extension_Map|Extension index]] · [[12_Embedded_Architecture_and_Protocols]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. How does an STM32 start after reset?

**Spoken answer**

On a Cortex-M device, the processor normally obtains the initial stack pointer and reset handler from the vector table. Startup code prepares the C runtime, initializes memory and eventually calls main. Board and boot configuration may change the exact path.

> [!note]- Technical notes and follow-up
> Review VTOR where supported, reset handler, .data copy, .bss clearing, clock setup and C++ constructors. STM32F469 is Cortex-M4; confirm the actual startup file used in your project.

## 2. What is memory-mapped I/O?

**Spoken answer**

Memory-mapped I/O means hardware registers appear at specific addresses in the processor address space. Software reads or writes these addresses to control peripherals. Access must follow the hardware reference manual.

> [!note]- Technical notes and follow-up
> Use vendor register definitions, appropriate volatile access and required barriers; read-modify-write may be unsafe for write-one-to-clear or concurrently changed registers.

## 3. What is an interrupt?

**Spoken answer**

An interrupt lets the processor respond to an event without continuously polling it. The processor runs an interrupt handler and then returns to the interrupted execution. I keep handlers short and move longer work outside them.

> [!note]- Technical notes and follow-up
> Consider priority, interrupt latency, shared state, nesting and ISR-safe RTOS functions. The Cortex-M exception mechanism saves part of the context automatically.

## 4. What is NVIC?

**Spoken answer**

The NVIC is the interrupt controller integrated into Cortex-M processors. It manages interrupt enabling, priorities and pending interrupts. It helps the processor respond to more urgent events first.

> [!note]- Technical notes and follow-up
> Lower numerical priority usually means greater urgency on Cortex-M. Implemented bits, grouping, and RTOS priority limits matter.

## 5. What is DMA?

**Spoken answer**

Direct memory access transfers data between memory and peripherals, or between supported memory locations, without CPU handling every element. It can reduce CPU load and improve throughput.

> [!note]- Technical notes and follow-up
> Prepare buffers, lifetime, alignment, transfer length and completion handling. On cache-equipped MCUs consider cache maintenance. Check bus and memory accessibility for the specific MCU.

## 6. What are HAL and LL?

**Spoken answer**

HAL provides higher-level driver APIs and hides many hardware details. LL exposes lower-level operations with more direct control. I choose based on maintainability, timing and the need for precise hardware control.

> [!note]- Technical notes and follow-up
> They can be mixed carefully, but ownership and state of a peripheral must remain consistent. Neither API guarantees performance without measurement.

## 7. What are timers, PWM and watchdogs?

**Spoken answer**

Timers count time or events and can generate interrupts or PWM signals. PWM controls the duty cycle of an output. A watchdog can reset a system when software fails to respond correctly.

> [!note]- Technical notes and follow-up
> Check clock source, prescaler, counter period, interrupt timing, and safe recovery. A watchdog should be fed only after meaningful health checks, not blindly in an ISR.

## 8. How would you design a reliable peripheral driver?

**Spoken answer**

I separate initialization, data transfer and error handling. I define who owns the peripheral, use timeouts and avoid blocking critical execution paths. I also test failure cases, not only successful transfers.

> [!note]- Technical notes and follow-up
> Check DMA/ISR completion, bus errors, recovery, concurrency, state transitions and hardware tests. Do not claim a specific design was used unless verified.

## Active recall

- [ ] How does an STM32 start after reset?
- [ ] What is memory-mapped I/O?
- [ ] What is an interrupt?
- [ ] What is NVIC?
- [ ] What is DMA?
- [ ] What are HAL and LL?
- [ ] What are timers, PWM and watchdogs?
- [ ] How would you design a reliable peripheral driver?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
