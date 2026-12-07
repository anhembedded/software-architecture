---
title: "Professional Experience Deep Dive"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Professional Experience Deep Dive

[[00_CV_Interview_Extension_Map|Extension index]] · [[24_Software_Architecture_and_SOLID]] · [[31_Runtime_Diagnostics_and_Observability]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. Tell me about your current healthcare project.

**Spoken answer**

I work on a Linux-based laboratory information system for an Australian client. My main responsibilities include developing features in C and Lua, investigating defects, reviewing pull requests and automating regression tests. I also proposed an AI-assisted engineering workflow and a linting process that the team adopted.

> [!note]- Technical notes and follow-up
> Prepare: system purpose, module boundaries, actual C/Lua interaction, feature example, test method, adopted workflow and your exact responsibility. No patient data or private source code.

## 2. Tell me about the ultrasound application.

**Spoken answer**

I worked on a legacy C++ application for an ultrasound system. My responsibilities included investigating software defects, refactoring existing code and preparing technical reports. The main challenge in legacy software is improving the code while preserving existing behavior.

> [!note]- Technical notes and follow-up
> Prepare: one defect symptom, reproduction, root cause, affected component, refactoring scope, regression evidence and result. Do not claim image processing expertise unless true.

## 3. Tell me about the PIC firmware migration.

**Spoken answer**

I worked on migrating legacy PIC assembly firmware to a modular embedded C architecture for a medical pump controller. I also performed unit testing, functional equivalence validation and design documentation. The goal was to preserve the existing behavior while making the code easier to maintain.

> [!note]- Technical notes and follow-up
> Prepare: exact PIC model, compiler, old code structure, module interfaces, timing-sensitive behavior, test vectors and validation scope. See [[18_PIC_Assembly_and_Firmware_Migration]].

## 4. Tell me about your automotive module ownership.

**Spoken answer**

I worked on automotive telematics software for a Korean client. I owned software modules from implementation to change requests and design documentation. I also investigated target hardware issues and developed a UI test automation tool that the client adopted.

> [!note]- Technical notes and follow-up
> Prepare: module purpose, boundaries, one change request, DLT/ADB investigation, communication with client, test automation input/output and maintenance responsibility.

## 5. Tell me about your industrial control project.

**Spoken answer**

I worked on replacing a legacy PLC and HMI system with an STM32-based controller and touchscreen interface. I used FreeRTOS and TouchGFX, worked with custom linker scripts, and analyzed task timing using SystemView. This project gave me experience with both firmware and system-level resource constraints.

> [!note]- Technical notes and follow-up
> Prepare: control requirements, hardware diagram, tasks, priorities, timing constraints, memory regions, HMI integration and verification. Do not assume exact framebuffer, DMA or peripheral design.

## 6. What was the most complex bug you solved?

**Spoken answer**

Start with a real example. Explain the symptom, why it was difficult, how you narrowed down the cause, what you changed and how you verified the fix. Focus on the investigation rather than just the final patch.

> [!note]- Technical notes and follow-up
> Fill in: [project] / [symptom] / [initial hypotheses] / [evidence] / [root cause] / [fix] / [regression result]. This answer needs personal evidence, not a fictional story.

## 7. What did you personally own versus what did the team own?

**Spoken answer**

I explain the module or task that I was responsible for, then describe how it interacted with the work of other team members. I distinguish my own implementation and decisions from the team's overall result.

> [!note]- Technical notes and follow-up
> Fill in one concrete example of a change request, its approval boundaries, delivery, test and follow-up. Use I for your actions and we for shared outcomes.

## Active recall

- [ ] Tell me about your current healthcare project.
- [ ] Tell me about the ultrasound application.
- [ ] Tell me about the PIC firmware migration.
- [ ] Tell me about your automotive module ownership.
- [ ] Tell me about your industrial control project.
- [ ] What was the most complex bug you solved?
- [ ] What did you personally own versus what did the team own?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
