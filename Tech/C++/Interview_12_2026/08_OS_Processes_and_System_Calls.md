---
title: "OS Processes, Threads and System Calls"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# OS Processes, Threads and System Calls

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is the difference between a process and a thread?

**Spoken answer**

A process is a running program with its own address space and resources. A thread is an execution unit inside a process. Threads in the same process share memory and many resources, but each thread has its own stack and execution context. Processes provide stronger isolation, while threads make data sharing easier. The trade-off is that shared data requires careful synchronization.

| Aspect | Process | Thread |
|---|---|---|
| Address space | Normally isolated | Shared within process |
| Stack and registers | Per execution thread | Own stack and context |
| Communication | IPC | Shared memory, synchronization |
| Failure | Better isolation | A fatal thread failure may end process |
| Creation/switching | Often higher overhead | Often lower overhead |

> [!note]- Technical notes
> Linux schedules tasks; threads within a process normally share the address space and file descriptor table. Each has a thread ID, with a shared thread group ID (commonly reported as PID). Creation and switching costs depend on implementation and workload. Typical MCU RTOS tasks share an address space, although some RTOS configurations provide isolation.

## 2. Why separate services into different processes?

**Spoken answer**

I would separate services into processes when fault isolation, security, or independent deployment is important. For example, if a communication service crashes, the user interface may continue to work. Separate processes can also have different permissions and resource limits. The trade-off is additional IPC, memory usage, and deployment complexity. I would not split every module into a process without a clear reason.

> [!note]- Technical notes
> Isolation does not guarantee that a failed dependency has no system impact. Supervisors, restart policies, timeouts, and clear IPC contracts help. Distributed scaling requires additional architecture; multiple processes alone do not guarantee better performance or scalability.

## 3. What are the common process states?

**Spoken answer**

A common model includes new, ready, running, blocked, and terminated states. A ready task is waiting for CPU time. A running task is executing, while a blocked task is waiting for an event, such as I/O. The scheduler decides which ready task should run next. Some systems also have suspended or stopped states.

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready
    Ready --> Running: Dispatch
    Running --> Ready: Preemption
    Running --> Blocked: Wait for event
    Blocked --> Ready: Event occurs
    Running --> Terminated
    Terminated --> [*]
```

> [!note]- Technical notes
> This is a conceptual model, not the exact Linux task-state list. Suspension does not always mean swapping memory out; a stopped task can remain resident. Ready does not imply every page is already resident in RAM.

## 4. What is a page table?

**Spoken answer**

A page table helps translate virtual addresses into physical addresses. The processor's memory management unit uses these mappings and permissions to control memory access. This allows an operating system to give processes separate address spaces and protect their memory.

> [!note]- Technical notes
> An MMU may cache translations in a TLB. An MPU can enforce region-based protection without virtual-memory page tables. Systems without page tables do not necessarily lack all memory isolation.

## 5. What is a process descriptor and a file descriptor?

**Spoken answer**

A process descriptor is a kernel data structure that tracks a process or task, including its state, identity, and resources. A file descriptor is different: it is a small integer that identifies an open file or another I/O resource, such as a socket, within a process. Applications use file descriptors with APIs such as read, write, and close.

> [!note]- Technical notes
> On Linux, `task_struct` represents a task. A descriptor table maps file descriptor numbers to open file descriptions and related kernel objects. A file descriptor is not a direct pointer to the file.

## 6. What is a system call?

**Spoken answer**

A system call is a controlled interface that lets a user-space program request a service from the kernel. For example, opening a file or creating a socket requires kernel support. The processor enters kernel mode through an architecture-specific instruction. The kernel checks the request, performs the operation, and returns a result to user space.

```mermaid
flowchart LR
    A[Application] --> B[Library wrapper]
    B --> C[System call instruction]
    C --> D[Kernel validates and handles]
    D --> E[Return to user space]
```

> [!note]- Technical notes
> System call numbers and argument conventions depend on the architecture. A Linux `open()` wrapper may use `openat` internally. A user-to-kernel privilege transition is not necessarily a scheduler context switch. Interrupts and faults can also enter kernel mode. Memory-mapped devices or vDSO operations may not require a syscall for every access.

## Quick recall

- Why use separate processes? Isolation and independent resource/security boundaries.
- What does each thread have separately? Stack, registers and execution context.
- What is a blocked task waiting for? An event or resource.
- Does every system call cause a thread switch? No.
