---
title: "Memory and Storage"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# Memory and Storage

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What are the main memory sections of a C/C++ program?

**Spoken answer**

A typical program has several memory regions. 
The text section stores executable instructions. 
The read-only data section stores constants. 
The data section stores initialized global and static variables, while the BSS section usually stores zero-initialized variables. 

The stack is commonly used for function calls and local variables, and the heap is used for dynamic allocation. 

The exact layout depends on the target and the toolchain.

> [!note]- Technical notes
> - `.text`: executable instructions; often in Flash on microcontrollers, or executable mapped pages on Linux.
> - `.rodata`: read-only data, often in Flash or read-only pages.
> - `.data`: typically writable RAM, with initial values stored in Flash on bare metal.
> - `.bss`: normally zeroed at startup. Explicitly zero-initialized objects may also be placed here.
> - Stack: return information, saved registers, and local objects when needed. Arguments may be passed in registers.
> - Heap: dynamically managed storage, often backed by RAM.
> - CPU registers are not ordinary memory-mapped locations; peripheral registers can be memory-mapped.
> - The compiler and linker determine placement together; a linker script can define target-specific addresses and sections.

```mermaid
flowchart LR
    F[Flash] --> T[.text]
    F --> R[.rodata]
    F --> I[Initial .data values]
    I -->|Startup copies| D[RAM .data]
    M[RAM] --> D
    M --> B[.bss]
    M --> S[Stack]
    M --> H[Heap]
```

## 2. How are global and static variables initialized on a microcontroller?

**Spoken answer**

After reset, the startup code prepares the runtime environment before calling `main`. 
It normally copies initialized data from Flash to RAM and clears the BSS section. 
For C++, the runtime also runs the necessary global constructors. 
The linker script provides the addresses and sizes of these sections.

> [!note]- Technical notes
> A typical Cortex-M startup also sets up the stack through the initial stack pointer in the vector table. Startup can be written in assembly, C, or a combination. A separate bootloader is not required. Function-local static objects with dynamic initialization are normally initialized on first use, not necessarily before `main`.

## 3. What is the difference between stack and heap memory?

**Spoken answer**

The stack is normally managed automatically and follows the order of function calls. 
It is fast to allocate from, but its size is limited. 

The heap allows us to allocate memory dynamically and keep objects alive beyond the current function. 

However, heap allocation can introduce fragmentation, allocation overhead, and less predictable timing. 
In embedded systems, I try to avoid unnecessary dynamic allocation, especially in time-critical code.

> [!warning]- Interview trap
> Heap memory is not inherently slower to access than stack memory. Allocation cost and cache locality are separate issues. Stack objects also do not necessarily occupy a stack slot after optimization. RAII can manage dynamically allocated objects automatically.

## 4. What is the difference between static and dynamic allocation?

**Spoken answer**

Static storage is reserved for the lifetime of the program. 
Dynamic storage is acquired and released at runtime. 

There is also automatic storage, which is commonly used for local variables. 
In C++, I prefer to distinguish these using storage duration rather than simply calling everything static or dynamic.

| Storage duration | Typical example | Lifetime or duration |
|---|---|---|
| Static | Global variable, local `static` | Storage lasts for the program |
| Automatic | Ordinary local variable | Associated with block execution |
| Dynamic | Object created with `new` | Until destruction and deallocation |
| Thread | `thread_local` | Associated with the thread |

> [!note]- Technical notes
> Scope, object lifetime, and storage duration are different concepts. A static local object may be constructed later than program startup. Dynamic allocation is not the same as stack allocation; a custom allocator need not use a conventional heap.

## 5. What is a stack overflow?

**Spoken answer**

A stack overflow happens when a thread or task uses more stack space than it has available. 
Common causes are deep recursion, large local arrays, or a long chain of function calls. 

On Linux, a guard page can help detect it. 
On a microcontroller, it may corrupt nearby memory or cause a fault. 
I would check the stack usage and reduce unnecessary local memory before simply increasing the stack size.

> [!note]- Technical notes
> RTOS stack checks, high-water marks, compiler stack-usage reports, and hardware memory protection can help. A guard page is not guaranteed on every platform. Interrupt nesting may also affect stack usage, depending on the architecture.

## 6. What is the role of CPU registers?

**Spoken answer**

CPU registers are small, fast storage locations inside the processor. The compiler uses them to hold values, pass arguments, and perform calculations. I normally let the compiler decide which variables should use registers instead of trying to control that manually.

> [!note]- Technical notes
> The old `register` keyword never guaranteed register placement and was removed as a storage-class specifier in C++17. CPU architectural registers differ from memory-mapped peripheral registers.

## Quick recall

- What gets copied from Flash to RAM at startup? Initial `.data` values.
- What gets cleared? Typically `.bss`.
- Is stack allocation static storage? No, ordinary local objects have automatic storage duration.
- Why avoid heap allocation in hard real-time paths? Allocation time and fragmentation may be difficult to bound.
