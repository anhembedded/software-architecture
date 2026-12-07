---
title: "MISRA Testing and Safety Mindset"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# MISRA Testing and Safety Mindset

[[00_CV_Interview_Extension_Map|Extension index]] · [[13_Software_Engineering_and_Quality]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is MISRA C or MISRA C++?

**Spoken answer**

MISRA provides coding guidelines intended to improve the safety, security and reliability of C and C++ software, especially in critical systems. It helps reduce risky language usage and encourages consistent engineering practices.

> [!note]- Technical notes and follow-up
> MISRA is not a compiler or an automatic safety guarantee. Know the specific edition, project rule set, tool and deviation process if you used them.

## 2. What is a deviation in a coding standard?

**Spoken answer**

A deviation is a documented exception to a rule when there is a valid reason. I would explain why the rule cannot reasonably be followed, analyze the risk and record the approval and mitigation.

> [!note]- Technical notes and follow-up
> Deviation handling depends on the adopted standard and project compliance process. Do not claim formal approval responsibility unless true.

## 3. What is static analysis?

**Spoken answer**

Static analysis examines source code without executing it. It can find suspicious memory usage, rule violations and other defects early. I use it together with code review and testing because it cannot prove every behavior is correct.

> [!note]- Technical notes and follow-up
> Compiler warnings, lint tools and deeper analyzers have different coverage. Treat false positives through documented review, not blanket suppression.

## 4. What is the difference between unit, integration and system testing?

**Spoken answer**

Unit tests check a small part of the software. Integration tests check how parts work together. System tests check whether the complete system meets its requirements. All three are important because they reveal different types of problems.

> [!note]- Technical notes and follow-up
> Embedded unit tests may run on host with fakes; target tests are needed for hardware and timing. Test levels should follow requirements and risk.

## 5. What is regression testing?

**Spoken answer**

Regression testing checks whether a change breaks behavior that previously worked. Automation makes these checks repeatable and helps the team detect problems earlier. I focus on stable tests with meaningful expected results.

> [!note]- Technical notes and follow-up
> Select tests by risk and changed behavior. Manage fixtures, isolation, flaky tests, logs and maintainability. Prepare your Magentus workflow specifics.

## 6. What is the difference between a mock, stub and fake?

**Spoken answer**

A stub returns controlled responses. A fake is a simplified working implementation. A mock checks expected interactions. I choose the test double based on what the test needs to verify.

> [!note]- Technical notes and follow-up
> Terminology can vary by framework. Avoid testing internal call details when public behavior is the important contract.

## 7. What is requirements traceability?

**Spoken answer**

Traceability connects requirements to design, implementation and verification evidence. It helps the team understand what a change affects and whether a requirement has been tested.

> [!note]- Technical notes and follow-up
> Especially relevant to medical or automotive work. Do not claim a specific safety standard, ASIL or medical classification unless confirmed.

## 8. How do you make a code review effective?

**Spoken answer**

I check correctness, ownership, boundary cases, error handling and whether the design fits the requirements. I explain why an issue matters rather than only asking for a change. I also keep feedback respectful and specific.

> [!note]- Technical notes and follow-up
> Separate required fixes from suggestions. Review tests and failure paths. Automated checks should handle simple style issues when possible.

## Active recall

- [ ] What is MISRA C or MISRA C++?
- [ ] What is a deviation in a coding standard?
- [ ] What is static analysis?
- [ ] What is the difference between unit, integration and system testing?
- [ ] What is regression testing?
- [ ] What is the difference between a mock, stub and fake?
- [ ] What is requirements traceability?
- [ ] How do you make a code review effective?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
