---
title: "GCC GDB CMake and Build Debugging"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# GCC GDB CMake and Build Debugging

[[00_CV_Interview_Extension_Map|Extension index]] · [[07_CPP_Build_and_Toolchain]] · [[17_Linker_Scripts_and_Firmware_Memory]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is GCC and what build options matter?

**Spoken answer**

GCC is a compiler toolchain used for C and C++. Important options control warnings, optimization, debug information and the language standard. I select options based on the target and project requirements.

> [!note]- Technical notes and follow-up
> Examples: `-Wall -Wextra`, `-g`, `-O0/-Og/-O2/-Os`, `-std=c++17`; `-Wall` does not enable every warning. Compare debug/release behavior carefully.

## 2. What is the difference between a compiler error and linker error?

**Spoken answer**

A compiler error occurs when a source file cannot be translated correctly. A linker error occurs when compiled objects cannot be combined, for example because a required symbol is missing. I inspect the error stage before trying a fix.

> [!note]- Technical notes and follow-up
> Undefined reference: missing definition/library, wrong linkage or link order. Multiple definition: duplicate external definitions or build configuration errors.

## 3. What is CMake?

**Spoken answer**

CMake describes how a software project should be configured and built. It generates or drives build systems such as Ninja or Make. I prefer target-based configuration because it makes dependencies and compile options explicit.

> [!note]- Technical notes and follow-up
> Use `add_library`, `add_executable`, `target_link_libraries`, `target_include_directories`. PRIVATE/PUBLIC/INTERFACE govern usage requirements. Cross-compiling may use a toolchain file.

## 4. How do you use GDB?

**Spoken answer**

I use GDB to stop the program, inspect variables, examine call stacks and understand the state when a problem occurs. For embedded targets it can connect through a debug server. I start with evidence rather than adding random changes.

> [!note]- Technical notes and follow-up
> Commands: `break`, `next`, `step`, `continue`, `bt`, `print`, `watch`, `info registers`, `x`. Optimized code can make variables unavailable or alter stepping.

## 5. How do you investigate a crash in release mode only?

**Spoken answer**

I compare optimization, timing and configuration between builds. I look for undefined behavior, uninitialized memory and concurrency problems. I try to reproduce the issue with debug symbols while keeping relevant release settings.

> [!note]- Technical notes and follow-up
> Use sanitizers on supported host builds, compiler warnings, core dumps and logging. Debugging instrumentation can change timing; verify on target.

## 6. What is an ABI?

**Spoken answer**

An application binary interface defines how compiled code works together, including calling conventions, data layout and symbol rules. Two components can have compatible source APIs but incompatible binaries.

> [!note]- Technical notes and follow-up
> Check architecture, compiler/runtime versions, packing, exception/RTTI settings and library version. Relevant for shared libraries, C/C++ boundaries and target builds.

## Active recall

- [ ] What is GCC and what build options matter?
- [ ] What is the difference between a compiler error and linker error?
- [ ] What is CMake?
- [ ] How do you use GDB?
- [ ] How do you investigate a crash in release mode only?
- [ ] What is an ABI?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
