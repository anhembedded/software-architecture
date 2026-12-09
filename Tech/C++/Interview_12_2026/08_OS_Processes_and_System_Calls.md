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

A process is basically an independent running program. It has its own memory space and system resources. 
A thread, on the other hand, is a unit of execution within a process. Multiple threads inside the same process share the same memory and resources, but each thread has its own stack and CPU context. 
Processes provide better isolation and stability, while threads are more lightweight and make communication easier through shared memory. However, because threads share data, we need synchronization mechanisms like mutexes to avoid race conditions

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

A page table helps translate virtual addresses into physical addresses. 
The processor's memory management unit uses these mappings and permissions to control memory access. 
This allows an operating system to give processes separate address spaces and protect their memory.

> [!note]- Technical notes
> An MMU may cache translations in a TLB. An MPU can enforce region-based protection without virtual-memory page tables. Systems without page tables do not necessarily lack all memory isolation.

## 5. What is a process descriptor and a file descriptor?

**Spoken answer**

A process descriptor and a file descriptor are two different concepts. A process descriptor is an internal kernel data structure that represents a process. The operating system uses it to keep track of information such as the process state, PID, scheduling information, and allocated resources.

A file descriptor, on the other hand, is simply an integer that represents an open file or I/O resource within a process. For example, when a process opens a file or a socket, the OS returns a file descriptor, and the application uses that number with system calls like read(), write(), and close().

In short, a process descriptor is how the kernel manages a process, while a file descriptor is how a process refers to an open file or I/O resource.

> [!note]- Technical notes
> On Linux, `task_struct` represents a task. A descriptor table maps file descriptor numbers to open file descriptions and related kernel objects. A file descriptor is not a direct pointer to the file.

## 6. What is a system call?

**Spoken answer**

A system call is the mechanism that allows a user application to request services from the operating system kernel. User programs cannot directly access hardware or perform privileged operations, so they need to go through system calls. For example, when a program wants to open a file, create a process, or send data through a socket, it makes a system call. The CPU then switches from user mode to kernel mode, the kernel performs the requested operation, and the result is returned back to the application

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
