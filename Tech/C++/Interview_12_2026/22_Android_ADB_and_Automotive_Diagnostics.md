---
title: "Android ADB and Automotive Diagnostics"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Android ADB and Automotive Diagnostics

[[00_CV_Interview_Extension_Map|Extension index]] · [[11_Android_Platform]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is ADB?

**Spoken answer**

Android Debug Bridge is a tool for communicating with Android devices. It supports shell commands, file transfer and log collection. I use it when I need to inspect behavior on target hardware.

> [!note]- Technical notes and follow-up
> Common commands: `adb devices`, `adb shell`, `adb logcat`, `adb pull`. Permissions, device authorization and build type affect access.

## 2. How would you investigate a service failure on Android?

**Spoken answer**

I start with logs and the service status. Then I check whether the service started correctly, whether its dependencies are available and whether communication failed. I compare timestamps across related components.

> [!note]- Technical notes and follow-up
> Depending on access: `adb logcat`, `adb shell dumpsys`, `adb shell ps -A`, tombstones, bugreport. Do not assume every device provides root access.

## 3. What is DLT?

**Spoken answer**

Diagnostic Log and Trace is a logging and tracing approach used in automotive systems. It helps developers collect structured messages from different applications and components. I use timestamps and identifiers to connect related events.

> [!note]- Technical notes and follow-up
> Common DLT concepts: application ID, context ID, log level, DLT daemon and viewer; actual project configuration may differ. Logging is not a substitute for tracing every event.

## 4. How would you automate UI testing on a target?

**Spoken answer**

I define repeatable user actions and expected results, then automate the actions and collect evidence. I handle waiting, device state and failures so tests can run reliably. I also keep a clear report for each run.

> [!note]- Technical notes and follow-up
> Your CV states Python, PowerShell, Android/Linux, ADB and client adoption; exact UI mechanism, assertions and metrics need your confirmation. Avoid fixed sleeps when a reliable readiness condition is available.

## 5. How would you investigate an IPC problem between services?

**Spoken answer**

I check whether the service is registered and reachable, then inspect request parameters, response errors and timeouts. I also look for thread blocking or version mismatches.

> [!note]- Technical notes and follow-up
> Binder concepts from note 11; service logs and interface contracts are key. Binder call may block unless asynchronous semantics apply; avoid holding locks across IPC calls without analysis.

## Active recall

- [ ] What is ADB?
- [ ] How would you investigate a service failure on Android?
- [ ] What is DLT?
- [ ] How would you automate UI testing on a target?
- [ ] How would you investigate an IPC problem between services?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
