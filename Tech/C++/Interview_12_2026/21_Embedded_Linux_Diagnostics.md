---
title: "Embedded Linux Diagnostics"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Embedded Linux Diagnostics

[[00_CV_Interview_Extension_Map|Extension index]] · [[08_OS_Processes_and_System_Calls]] · [[10_Embedded_Linux_and_Boot]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. How would you debug a Linux service that crashes?

**Spoken answer**

I first collect the logs, exit status and a core dump if available. Then I reproduce the problem and use a debugger with matching symbols to inspect the call stack. I verify the root cause before changing the code.

> [!note]- Technical notes and follow-up
> GDB `bt`, `info threads`, `thread apply all bt`, `frame`, `info locals`; core dumps may be disabled or managed by systemd. Keep build IDs and matching binaries.

## 2. How would you investigate high CPU or memory usage?

**Spoken answer**

I identify which process or thread is using resources. Then I collect more detailed measurements to find the responsible code path. I compare the behavior before and after the fix.

> [!note]- Technical notes and follow-up
> Tools: `top -H`, `ps`, `/proc/PID/status`, `pmap`, `perf` when available. Distinguish RSS, virtual memory, allocations and leaks. Sampling tools have overhead.

## 3. What is a file descriptor and how do poll and epoll work?

**Spoken answer**

A file descriptor is a handle used for files, sockets and other I/O resources. Poll and epoll help an application wait for I/O readiness across multiple descriptors. This is useful for event-driven services.

> [!note]- Technical notes and follow-up
> Readiness does not guarantee an entire message is available. Handle partial reads/writes, EAGAIN, EOF and descriptor lifetime. Edge-triggered epoll requires careful draining.

## 4. What is a Linux signal?

**Spoken answer**

A signal is an asynchronous notification to a process or thread. It can indicate events such as termination or an invalid memory access. I use supported handling mechanisms and keep signal handlers safe.

> [!note]- Technical notes and follow-up
> SIGTERM can be handled; SIGKILL cannot. POSIX async-signal-safe functions only in asynchronous signal handlers. SIGSEGV may be useful for diagnosis, not normal recovery.

## 5. What is virtual memory and how does mmap work?

**Spoken answer**

Virtual memory gives processes their own address space. Mmap creates a mapping of memory, a file or a supported device into that address space. It can support efficient sharing and file access.

> [!note]- Technical notes and follow-up
> Distinguish MAP_SHARED and MAP_PRIVATE; page faults, protection and mapping lifetime matter. Check errors and alignment requirements.

## 6. How would you investigate a target-only bug?

**Spoken answer**

I compare the target and development environments, including configuration, versions, timing and hardware behavior. I collect evidence on the target and reduce the problem to a repeatable case. Then I test the fix in the same environment.

> [!note]- Technical notes and follow-up
> Cross-check architecture, ABI, optimization, endianness, driver differences and resource limits. Prepare a real LG example separately.

## Active recall

- [ ] How would you debug a Linux service that crashes?
- [ ] How would you investigate high CPU or memory usage?
- [ ] What is a file descriptor and how do poll and epoll work?
- [ ] What is a Linux signal?
- [ ] What is virtual memory and how does mmap work?
- [ ] How would you investigate a target-only bug?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
