---
title: "C/C++ Build and Toolchain"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# C/C++ Build and Toolchain

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What are the four stages of the C/C++ build process?

**Spoken answer**

The build process usually has four main stages. First, the preprocessor handles directives such as includes and macros. Next, the compiler translates the source code, often into assembly. The assembler produces object files. Finally, the linker combines object files and libraries, resolves symbol references, and produces the final executable or firmware image.

```mermaid
flowchart LR
    S[Source] --> P[Preprocessing]
    P --> C[Compilation]
    C --> A[Assembly]
    A --> L[Linking]
    L --> E[Executable / ELF]
```

| Stage | Typical GCC output | Command example |
|---|---|---|
| Preprocess | `.ii` | `g++ -E main.cpp` |
| Compile | `.s` | `g++ -S main.cpp` |
| Assemble | `.o` | `g++ -c main.cpp` |
| Link | ELF / executable | `g++ main.o -o app` |

> [!note]- Technical notes
> Toolchains may combine stages or use an integrated assembler. Object files contain machine code, symbols, relocation information, and sections. On bare metal, a linker script controls memory placement; a further conversion can produce a `.bin` or `.hex` image.

## 2. What is a cross compiler?

**Spoken answer**

A cross compiler runs on one system but generates code for another target. For example, I can build ARM firmware on an x86 development machine. The toolchain must match the target architecture, instruction set, ABI, and runtime environment.

> [!note]- Technical notes
> A bare-metal toolchain such as `arm-none-eabi-g++` differs from a Linux-target toolchain such as `aarch64-linux-gnu-g++`. Target libraries and a sysroot may be needed for embedded Linux.

## 3. What is the difference between a static and a shared library?

**Spoken answer**

A static library is normally an archive of object files. The linker includes the required code in the final executable. A shared library remains a separate binary and is loaded by the runtime loader. Static linking simplifies deployment, while shared libraries can reduce duplication and allow compatible updates. The choice depends on deployment, memory, and compatibility requirements.

| Aspect | Static | Shared |
|---|---|---|
| Typical Linux file | `.a` | `.so` |
| Code | Linked into executable as needed | Separate binary mapped at runtime |
| Update | Relink, sometimes rebuild | Replace compatible library when deployed correctly |
| Dependency | No runtime dependency on that particular archive | Runtime library must be available |
| Memory | Can duplicate code across executables | Read-only code pages may be shared |

> [!warning]- Interview trap
> Static code still needs to be accessible to the CPU at runtime; on Linux it is mapped into memory, while MCU firmware may execute from Flash. Static linking does not guarantee faster execution. Shared-library replacement requires ABI compatibility and may require restart. Creating a shared library commonly requires position-independent code (`-fPIC`) and linking with `-shared` on ELF targets; an existing archive is not always directly usable.

## 4. What is the difference between C and C++?

**Spoken answer**

C gives programmers direct control over memory and hardware with a relatively small language. 
C++ keeps much of that low-level control but adds stronger ways to express software design, including classes, templates, RAII, and generic programming. 
C++ is not only object-oriented; it supports several programming styles. 
In embedded systems, I choose language features based on the requirements and the available resources.

> [!note]- Technical notes
> Both languages support procedural programming and automatic storage. C++ adds constructors, destructors, templates, overloading, exceptions and a larger standard library. `new` and `delete` are manual ownership operations unless wrapped in RAII. C++ is not a strict superset of C.

## 5. What are the main differences between C++98, C++11, C++14, and C++17?

**Spoken answer**

C++98 established the core language and standard library. C++11 was a major update: it introduced move semantics, modern smart pointers, lambdas, type deduction with `auto`, and standard threading. C++14 refined those features and added `make_unique` and generic lambdas. C++17 added features like structured bindings, `if constexpr`, and inline variables. These updates help us write clearer and safer code.

| Version | Examples |
|---|---|
| C++98 | Classes, templates, STL, `auto_ptr` (historical) |
| C++11 | Move semantics, `unique_ptr`, `shared_ptr`, lambdas, `array`, unordered containers, `thread`, `mutex` |
| C++14 | `make_unique`, generic lambdas, relaxed `constexpr` |
| C++17 | Structured bindings, `if constexpr`, inline variables, `optional`, `variant` |

> [!note]- Technical notes
> These are selected milestones from the source's scope, not a complete history of C++. In embedded projects, toolchain support, coding standards, exception policy, and library availability can constrain which features are suitable.

## Quick recall

- Unresolved external symbol at final build stage? Usually a linker issue.
- Why use a linker script? Define memory regions and section placement.
- What does a cross compiler target? A different target architecture or environment.
- Can a static library be updated without relinking the app? Normally no.
