---
title: "TouchGFX and Embedded HMI"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# TouchGFX and Embedded HMI

[[00_CV_Interview_Extension_Map|Extension index]] · [[15_STM32_and_ARM_Cortex_M]] · [[17_Linker_Scripts_and_Firmware_Memory]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is TouchGFX?

**Spoken answer**

TouchGFX is a graphics framework for building embedded user interfaces on supported STM32 devices. It helps manage screens, widgets, animations and rendering while working within MCU memory and performance limits.

> [!note]- Technical notes and follow-up
> Confirm TouchGFX version, display resolution, color format and framebuffer configuration used on your STM32F469 project.

## 2. What is a framebuffer?

**Spoken answer**

A framebuffer is a memory area that stores pixel data for a display. Its size depends on resolution and pixel format. Large displays may use a significant amount of RAM, so memory placement is important.

> [!note]- Technical notes and follow-up
> A 480 by 272 RGB565 buffer needs 261,120 bytes before padding. Double buffering needs roughly twice that memory. This is an example, not your project resolution.

## 3. What is the difference between single and double buffering?

**Spoken answer**

Single buffering uses one framebuffer. Double buffering lets the application draw one frame while the display uses another. This can reduce visible tearing but requires more memory.

> [!note]- Technical notes and follow-up
> Synchronization with display refresh matters. Partial buffering and dirty regions can reduce memory or bandwidth in supported setups.

## 4. How do you separate the HMI from control logic?

**Spoken answer**

I let the UI handle presentation and user input, while control modules own the device behavior. I exchange data through well-defined interfaces or messages. The real-time control task should not depend on screen rendering speed.

> [!note]- Technical notes and follow-up
> TouchGFX commonly uses Model-View-Presenter concepts. Use safe task communication, avoid blocking the render loop, and handle stale data.

## 5. How would you improve HMI performance?

**Spoken answer**

I measure frame timing and CPU or bus usage first. Then I reduce unnecessary redraws, optimize assets or improve memory placement. I verify that the changes do not interfere with real-time control tasks.

> [!note]- Technical notes and follow-up
> Depending on device, LTDC, DMA2D and external SDRAM may matter. Verify which peripherals were used before claiming them in the interview.

## Active recall

- [ ] What is TouchGFX?
- [ ] What is a framebuffer?
- [ ] What is the difference between single and double buffering?
- [ ] How do you separate the HMI from control logic?
- [ ] How would you improve HMI performance?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
