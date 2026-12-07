---
title: "Python Lua and PowerShell"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Python Lua and PowerShell

[[00_CV_Interview_Extension_Map|Extension index]] · [[20_Concurrency_and_Async_Advanced]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. Why use Python in embedded development?

**Spoken answer**

Python is useful for tooling around embedded systems. It can automate builds, tests, log analysis and communication with devices. I use C or C++ where target constraints require it, and Python where development speed is more important.

> [!note]- Technical notes and follow-up
> Python can run on some embedded targets too. Choose based on runtime footprint, timing, deployment and support needs.

## 2. How does Python manage resources?

**Spoken answer**

Python manages object memory automatically, but external resources such as files still need clear cleanup. I use context managers to guarantee cleanup when leaving a block.

> [!note]- Technical notes and follow-up
> Example: `with open(path) as f:`. CPython reference counting and cyclic GC are implementation details; never rely on immediate finalization across implementations.

## 3. What is the Python GIL?

**Spoken answer**

In conventional GIL-enabled CPython, the global interpreter lock limits simultaneous execution of Python bytecode in one interpreter. Threads are still useful for I/O. For CPU-heavy work I consider processes or native code.

> [!note]- Technical notes and follow-up
> Free-threaded CPython builds exist; behavior depends on version and configuration. Native extensions can release the GIL. It does not eliminate the need for synchronization.

## 4. What are async and await in Python?

**Spoken answer**

An async function defines a coroutine. Await lets a coroutine pause while another operation completes, giving the event loop a chance to run other tasks. This is useful for many I/O operations.

> [!note]- Technical notes and follow-up
> Calling an async function produces a coroutine object; it must be awaited or scheduled. Blocking operations can freeze the event loop. `asyncio.to_thread` can help with blocking I/O.

## 5. How do you manage cancellation in asyncio?

**Spoken answer**

When a task is cancelled, it normally receives a cancellation exception at a suspension point. I use try and finally for cleanup and let cancellation propagate when appropriate.

> [!note]- Technical notes and follow-up
> `asyncio.CancelledError` derives from BaseException in modern Python. Avoid swallowing it without a deliberate reason. TaskGroup in Python 3.11+ helps manage related tasks and failures.

## 6. What is Lua and why embed it in C?

**Spoken answer**

Lua is a lightweight scripting language designed to be embedded in applications. It can allow business logic or configuration to change without rebuilding all native code. C provides the core functionality and Lua provides flexible scripting.

> [!note]- Technical notes and follow-up
> Your CV confirms C/Lua development, not how Lua is integrated. Review the actual Lua version, APIs and business logic boundary. Do not claim embedding architecture without evidence.

## 7. How do Lua and C communicate?

**Spoken answer**

The Lua C API uses a stack to exchange values between C and Lua. C can call Lua functions, register native functions and read results. It is important to handle errors and keep the stack balanced.

> [!note]- Technical notes and follow-up
> Common APIs: `lua_gettop`, `lua_pcall`, `lua_pushinteger`, `lua_tointegerx` depending on version. Use protected calls; understand userdata and lifetime if used.

## 8. What are Lua tables and nil?

**Spoken answer**

A Lua table is the main flexible data structure. It can represent arrays, maps and objects. Nil represents the absence of a value, and assigning nil to a table key removes that entry.

> [!note]- Technical notes and follow-up
> Sequence indexing commonly starts at 1; table iteration order is not guaranteed with pairs. Only false and nil are false in conditions. Understand local versus global scope.

## 9. Why use PowerShell for automation?

**Spoken answer**

PowerShell is useful for automating commands, files and development tools, especially on Windows. Its pipeline can work with objects instead of only text. I use it when it fits the environment and makes a repeated process reliable.

> [!note]- Technical notes and follow-up
> Use parameters, exit status checks, error handling, logs and reproducible environment setup. Prepare the actual role of PowerShell in your LG tool.

## Active recall

- [ ] Why use Python in embedded development?
- [ ] How does Python manage resources?
- [ ] What is the Python GIL?
- [ ] What are async and await in Python?
- [ ] How do you manage cancellation in asyncio?
- [ ] What is Lua and why embed it in C?
- [ ] How do Lua and C communicate?
- [ ] What are Lua tables and nil?
- [ ] Why use PowerShell for automation?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
