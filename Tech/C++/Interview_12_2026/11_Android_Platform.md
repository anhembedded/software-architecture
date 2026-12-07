---
title: "Android Platform and Binder"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# Android Platform and Binder

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is AOSP?

**Spoken answer**

AOSP stands for Android Open Source Project. It provides the open-source foundation of Android, including the framework, system services, native libraries, runtime, and system applications. Device manufacturers can use it as a base and add hardware support and product-specific features.

> [!note]- Technical notes
> AOSP is not identical to every commercial Android distribution. Proprietary Google services and vendor components are separate from the open-source base. Android uses a Linux kernel with platform-specific configuration and components.

## 2. How is Android different from a traditional Linux distribution?

**Spoken answer**

Android uses the Linux kernel, but its user-space architecture is different from a typical desktop Linux distribution. It has its own application framework, runtime, system services, permission model, and hardware abstraction layers. So Android shares the Linux kernel foundation, but it provides a different platform for applications and devices.

## 3. What is the Android HAL?

> [!info] Supplemented topic — the original note contains only the question.

**Spoken answer**

HAL stands for Hardware Abstraction Layer. It provides standard interfaces between Android system components and device-specific hardware implementations. For example, the framework can use a standard interface to access audio or sensors without knowing every hardware detail. The HAL implementation may communicate with the corresponding kernel drivers.

> [!note]- Technical notes
> Android HAL interfaces can use AIDL; HIDL is also present in older or legacy interfaces. Many HALs run as separate binderized services. A HAL is not the same as a kernel driver: it is a platform interface and implementation above or around lower-level hardware access.

## 4. What is Binder in Android?

**Spoken answer**

Binder is Android's main inter-process communication mechanism. It allows a client in one process to call methods on a service in another process through a defined interface. The Binder driver in the Linux kernel helps manage transactions and pass data between processes. This is important because many Android services run in separate processes.

```mermaid
flowchart LR
    C[Client proxy] --> B[Binder kernel driver]
    B --> S[Service stub]
    S --> I[Service implementation]
```

> [!note]- Technical notes
> AIDL can generate client and server interfaces for Binder. Binder supports synchronous calls and one-way asynchronous transactions. It also supports caller identity and reference management. Remote calls are not the same as local calls: they have serialization, scheduling, failure and latency costs. Binder can reduce copies in some cases, but a universal performance ranking against other IPC is not justified.

## Quick recall

- AOSP vs commercial Android? Open-source base vs a product that may add proprietary services.
- HAL vs kernel driver? Platform hardware interface vs low-level hardware control.
- Binder vs shared memory? Service-oriented IPC vs a shared data region.
- Can a remote Binder call fail even if the API looks local? Yes.

Related: [[09_Concurrency_and_IPC]] and [[10_Embedded_Linux_and_Boot]].
