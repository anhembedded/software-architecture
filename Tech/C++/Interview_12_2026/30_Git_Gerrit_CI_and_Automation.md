---
title: "Git Gerrit CI and Automation"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Git Gerrit CI and Automation

[[00_CV_Interview_Extension_Map|Extension index]] · [[28_MISRA_Testing_and_Safety_Mindset]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is the difference between merge and rebase?

**Spoken answer**

Merge combines histories, often with a merge commit. Rebase moves commits onto a new base by recreating them. I choose based on the team's workflow and avoid rewriting shared history without agreement.

> [!note]- Technical notes and follow-up
> Rebase changes commit identities. Resolve conflicts and run tests after either operation. `git reflog` can help recover local references.

## 2. What is Gerrit?

**Spoken answer**

Gerrit is a code review system built around Git. Developers upload changes for review, and approved changes can be submitted according to project rules. It helps teams review code before it enters the main branch.

> [!note]- Technical notes and follow-up
> Typical workflow uses `refs/for/branch` and Change-Id; exact labels and submit policy depend on the project. Do not claim admin responsibilities.

## 3. What is continuous integration?

**Spoken answer**

CI automatically checks changes through builds, tests and other quality checks. It gives developers early feedback and helps keep the main branch stable. A good CI system should be repeatable and provide useful failure reports.

> [!note]- Technical notes and follow-up
> Distinguish CI from continuous delivery/deployment. GitHub Actions can run workflows triggered by events; job permissions and secrets need care.

## 4. What is a quality gate?

**Spoken answer**

A quality gate is a defined condition that changes must pass before moving forward. It might include tests, static analysis or architecture checks. I prefer clear rules that are automated where possible and have a documented exception process.

> [!note]- Technical notes and follow-up
> Prepare real Sagittarius gate examples and actual failure conditions. Do not invent coverage thresholds or CI policies.

## 5. How would you design a reliable automation tool?

**Spoken answer**

I start with a repeated task and define its expected result. I separate configuration from logic, handle failures, and produce clear logs. I also make the tool easy for other developers to run and maintain.

> [!note]- Technical notes and follow-up
> Consider idempotency, retries only where safe, timeouts, reproducible inputs and testability. Measure saved effort if actual data is available.

## 6. How do you decide whether to automate something?

**Spoken answer**

I look at frequency, manual effort, error risk and maintenance cost. If the task repeats often and has stable rules, automation can be valuable. I start with a small solution and improve it based on feedback.

> [!note]- Technical notes and follow-up
> Use actual UI test or regression automation examples. Do not invent hours saved, percentage improvements or adoption scope.

## Active recall

- [ ] What is the difference between merge and rebase?
- [ ] What is Gerrit?
- [ ] What is continuous integration?
- [ ] What is a quality gate?
- [ ] How would you design a reliable automation tool?
- [ ] How do you decide whether to automate something?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
