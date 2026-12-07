---
title: "Advanced C and Modern CPP"
tags: [interview, embedded, b2]
priority: high
status: to-review
---

# Advanced C and Modern CPP

[[00_CV_Interview_Extension_Map|Extension index]] · [[07_CPP_Build_and_Toolchain]] · [[CPP_OOP_Principles_and_Rule_of_Five]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open the technical note only for a follow-up. Aim for 30–60 seconds per answer. These are study answers, not claims of personal experience.

## 1. What is undefined behavior?

**Spoken answer**

Undefined behavior means the language does not define what the program will do. A program may crash, appear to work, or behave differently after optimization. I try to avoid it through clear ownership, bounds checks, compiler warnings and testing.

> [!note]- Technical notes and follow-up
> Examples: signed integer overflow, invalid pointer access, and data races in C++. Unsigned overflow is defined modulo the type range. A sanitizer detects some, not all, UB.

## 2. How do function pointers work in C?

**Spoken answer**

A function pointer stores a reference to a function with a specific signature. It is useful for callbacks, state machines and hardware abstraction. It lets a module call behavior without depending on a particular implementation.

> [!note]- Technical notes and follow-up
> Example: `void (*callback)(int);`. Match the signature, check for null where appropriate, and manage callback context lifetime.

## 3. What is a macro versus a function?

**Spoken answer**

A macro is expanded by the preprocessor before compilation. A function has a type-checked interface and normal argument evaluation. I prefer functions or constexpr functions when they can express the same behavior.

> [!note]- Technical notes and follow-up
> `#define SQUARE(x) ((x)*(x))` may evaluate side effects twice; `SQUARE(i++)` is unsafe. Macros remain useful for conditional compilation.

## 4. What are padding and alignment?

**Spoken answer**

Alignment is the address requirement for a type. Padding is extra space added so that members and objects meet those requirements. This can affect RAM usage and binary interfaces.

> [!note]- Technical notes and follow-up
> Use `sizeof`, `alignof` and `offsetof` on suitable types. Packed structures may cause unaligned accesses. Do not use native struct layout as a portable wire format.

## 5. What is strict aliasing?

**Spoken answer**

The compiler can make assumptions about which types may access the same object. Accessing memory through an incompatible type can break those assumptions and cause undefined behavior. I use safe conversion methods instead.

> [!note]- Technical notes and follow-up
> For copying object representations, use `memcpy` as appropriate; C++20 `std::bit_cast` requires suitable trivially copyable types of equal size. Check lifetime, alignment and representation.

## 6. What is a C++ template?

**Spoken answer**

A template defines code for a family of types or values. The compiler creates the needed specializations. This makes generic code reusable without requiring runtime virtual dispatch.

> [!note]- Technical notes and follow-up
> Example: `template<class T> T max_value(T a,T b) { return a < b ? b : a; }`. Consider compile time, code size, constraints and error messages.

## 7. What are lvalues and rvalues?

**Spoken answer**

An lvalue usually identifies an existing object. An rvalue often represents a temporary value or an object whose resources may be reused. These categories are important for references and move semantics.

> [!note]- Technical notes and follow-up
> More precisely: lvalue and xvalue are glvalues; prvalue and xvalue are rvalues. A named rvalue-reference variable is itself an lvalue expression.

## 8. What does std::move actually do?

**Spoken answer**

It does not move anything by itself. It converts an expression so that a move operation may be selected. The receiving constructor or assignment operator decides what happens.

> [!note]- Technical notes and follow-up
> It is essentially a cast to an rvalue reference. Moving from const may copy. Standard library moved-from objects generally remain valid but unspecified unless documented otherwise.

## 9. What is a lambda expression?

**Spoken answer**

A lambda is a small callable object defined directly where it is needed. It can capture local variables and is useful for callbacks, algorithms and asynchronous operations.

> [!note]- Technical notes and follow-up
> Value capture copies; reference capture can dangle if callbacks outlive the scope. In asynchronous code make ownership explicit.

## 10. What is exception safety?

**Spoken answer**

Exception safety means the program keeps its guarantees when an exception occurs. RAII helps release resources automatically. I choose a guarantee based on the operation and its failure behavior.

> [!note]- Technical notes and follow-up
> Basic: valid state and no resource leaks; strong: operation succeeds or has no observable effects; no-throw: no exceptions escape. Embedded policies may disable exceptions.

## 11. What is the difference between C and C++ linkage?

**Spoken answer**

C++ supports overloading and usually encodes type information in symbol names. An extern C declaration requests C language linkage, which is useful when C and C++ modules communicate.

> [!note]- Technical notes and follow-up
> Keep shared headers C-compatible; use an `extern "C"` guard under `__cplusplus`. ABI compatibility still depends on types, calling conventions and toolchain.

## 12. What are map and unordered_map trade-offs?

**Spoken answer**

A map keeps keys ordered and provides logarithmic lookup. An unordered map uses hashing and normally gives constant-time lookup on average. I choose based on ordering, memory and predictable timing.

> [!note]- Technical notes and follow-up
> Hash collisions can cause linear worst-case lookup. Rehashing may invalidate iterators. Ordered maps typically use balanced trees, but the implementation is not mandated.

## 13. What is iterator invalidation?

**Spoken answer**

An iterator may become unusable after a container changes. For example, when a vector reallocates, pointers and iterators to its elements become invalid. I check container guarantees before keeping references.

> [!note]- Technical notes and follow-up
> Vector insertion without reallocation invalidates iterators at or after insertion. Erasure invalidates at or after the erased position. `reserve` can reduce reallocations.

## Active recall

- [ ] What is undefined behavior?
- [ ] How do function pointers work in C?
- [ ] What is a macro versus a function?
- [ ] What are padding and alignment?
- [ ] What is strict aliasing?
- [ ] What is a C++ template?
- [ ] What are lvalues and rvalues?
- [ ] What does std::move actually do?
- [ ] What is a lambda expression?
- [ ] What is exception safety?
- [ ] What is the difference between C and C++ linkage?
- [ ] What are map and unordered_map trade-offs?
- [ ] What is iterator invalidation?

**Practice:** Explain one trade-off and give a real example from your work only if you can verify it.
