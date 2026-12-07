---
title: CV Evidence Workbook
tags: [interview, evidence, b2]
status: to-fill
---

# CV Evidence Workbook

[[00_CV_Interview_Extension_Map]]

> [!warning] Personal evidence required
> The CV establishes responsibilities and some outcomes, but not implementation details, metrics or root causes. Fill these in from your own knowledge. Do not include confidential client data or source code.

## Story structure (STAR + reflection)

- **Situation:** What was the system and the problem?
- **Task:** What was your responsibility and the constraint?
- **Action:** What did you personally do, and why?
- **Result:** How did you verify the result? What changed?
- **Reflection:** What did you learn or what would you improve?

Spoken template: *In one of my projects, we faced [problem]. I was responsible for [scope]. I first [investigation]. Based on [evidence], I decided to [action]. We verified the result by [test or observation]. What I learned was [lesson].*

## Evidence checklist by project

### Magentus — C/Lua LIS

- [ ] System purpose and your module boundary — **Evidence:** 
- [ ] One C/Lua feature and its data/control flow — **Evidence:** 
- [ ] One regression automation test, input, assertion and result — **Evidence:** 
- [ ] AI workflow and lint tool: problem, proposal, review, adoption evidence — **Evidence:** 
- [ ] One cross-team investigation and actual communication — **Evidence:** 

### Hitachi Aloka — Ultrasound

- [ ] Actual application component and compiler/toolchain — **Evidence:** 
- [ ] One defect: symptom, reproduction, root cause, fix and verification — **Evidence:** 
- [ ] One refactoring: before/after, risks, testing and document — **Evidence:** 
- [ ] How you avoided breaking existing functionality — **Evidence:** 

### CDx — PIC migration

- [ ] Exact PIC model and compiler — **Evidence:** 
- [ ] One assembly routine mapped to C, including register/flag/timing behavior — **Evidence:** 
- [ ] Module boundaries and PlantUML diagram — **Evidence:** 
- [ ] Equivalence test cases and what was not verified — **Evidence:** 

### LG — Automotive telematics

- [ ] Module name or nonconfidential purpose, API and dependencies — **Evidence:** 
- [ ] One change request from requirement to test and handoff — **Evidence:** 
- [ ] One target-only bug with DLT/ADB evidence — **Evidence:** 
- [ ] Automation tool flow, UI interaction mechanism, reporting and client adoption — **Evidence:** 
- [ ] Actual effort savings if measured; otherwise describe the qualitative result — **Evidence:** 

### INT — STM32 control

- [ ] Control requirements and legacy PLC limitations — **Evidence:** 
- [ ] Board, clock, peripherals, display and memory configuration — **Evidence:** 
- [ ] FreeRTOS task list, priorities, timing and communication — **Evidence:** 
- [ ] Custom linker section, why it was needed, actual map evidence — **Evidence:** 
- [ ] SystemView measurement, actual issue and response — **Evidence:** 
- [ ] HMI data flow and failure handling — **Evidence:** 

### Sagittarius Engine

- [ ] Current commit/branch and README architecture diagram — **Evidence:** 
- [ ] Extension start/stop and failure behavior — **Evidence:** 
- [ ] DI registration, lookup, scopes and lifetime rules — **Evidence:** 
- [ ] Command/query/event dispatch flow and error handling — **Evidence:** 
- [ ] Async scheduler, cancellation and shutdown behavior — **Evidence:** 
- [ ] Perfetto/OTel integration: emitted data and export path — **Evidence:** 
- [ ] PySide6/QML dashboard data flow — **Evidence:** 
- [ ] Actual pytest examples, architecture rule and GitHub Actions workflow — **Evidence:** 
- [ ] Known limitation and a concrete next improvement — **Evidence:** 

### Career and HR

- [ ] Why this role and why now? — **Evidence:** 
- [ ] Reason for each project transition — **Evidence:** 
- [ ] Actual notice period and desired compensation — **Evidence:** 
- [ ] One mistake, one disagreement, one ownership story — **Evidence:** 
- [ ] Actual English collaboration experience — **Evidence:** 

## Safe ways to answer when you do not know

- I have not worked with that directly, but my understanding is that...
- I have used the tool, but I would need to check the exact configuration.
- I do not remember the exact number. What I can confirm is...
- That part was owned by another team. My responsibility was...
- I would start by checking the requirements and collecting evidence before choosing a solution.

## Practice rule

Record a 60-second project overview and a 2-minute deep dive for every project. Mark any claim that you cannot support. Replace unsupported claims with honest descriptions of scope.
