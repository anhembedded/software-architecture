---
title: "C++ Variables and Keywords"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# C++ Variables and Keywords

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is the difference between scope, lifetime, and linkage?

**Spoken answer**

Scope tells us where a name is visible. 
Lifetime tells us when an object exists and can be used. 
Linkage tells us whether declarations in different places refer to the same entity. 
Storage duration describes how long storage is available. These concepts are related, but they are not the same.

| Kind | Typical scope or access | Storage / lifetime notes |
|---|---|---|
| Local | Block | Usually automatic; may be optimized into a register |
| Global | Namespace | Usually static storage; linkage depends on declaration |
| Local static | Block | Static storage; retains state across calls |
| Non-static member | Class member access | Follows containing object |
| Static member | Class | Shared by instances; usually static storage |
| Temporary | Expression context | Usually destroyed at end of full expression; exceptions apply |
| Dynamic object | Accessed via pointer/reference | Lifetime managed through ownership |
| Thread-local | Scope of declaration | One instance per thread |
| `extern` | Scope of declaration | Typically declares an entity defined elsewhere |

> [!note]- Technical notes
> A global name is not automatically visible in every source file. It needs an appropriate declaration and linkage. Temporary objects are not necessarily variables; references can extend some temporary lifetimes. Object placement depends on the implementation, not simply on the keyword used.

## 2. What does `static` mean in C++?

**Spoken answer**

It depends on the context. 
Inside a function, a static variable keeps its value between calls. 
At namespace scope, `static` gives a variable or function internal linkage. 
Inside a class, a static member belongs to the class rather than to an individual object. 
A static member function does not have a `this` pointer.

```cpp
int nextId() {
    static int id = 0;
    return ++id;
}
static void helper() {} // Internal linkage.
struct Device {
    inline static int count = 0; // C++17.
};
```

> [!warning]- Interview trap
> Since C++11, initialization of function-local statics is thread-safe, but subsequent modifications are not automatically thread-safe. The example counter needs synchronization if called concurrently.

## 3. What does `extern` mean?

**Spoken answer**

`extern` is commonly used to declare a variable or function that is defined in another translation unit. It lets different source files refer to the same entity. For a normal non-inline global variable, I put the declaration in a header and the definition in one source file.

```cpp
// config.h
extern int timeoutMs;
// config.cpp
int timeoutMs = 100;
```

> [!note]- Technical notes
> `extern` with an initializer is generally a definition. C++17 inline variables can have matching definitions in multiple translation units. `extern "C"` specifies language linkage and is commonly used at C/C++ API boundaries.

## 4. What is the difference between `const` and `constexpr`?

**Spoken answer**

`const` means that a value cannot be modified through that const-qualified object or access path. It does not mean the value is known at compile time. 
`constexpr` on a variable requires a constant-expression initializer and allows the value to be used in constant expressions. 
_A constexpr function can also run at runtime if its arguments are not compile-time constants.

```cpp
const int runtimeValue = readSensor();
constexpr int bufferSize = 128;
```

> [!note]- Technical notes
> Neither keyword guarantees a particular physical memory section. A `const` member function cannot normally modify non-mutable members through `this`, but it can have side effects elsewhere. A pointer-to-const prevents writes through that pointer, not all possible writes to the underlying object. See [[04_CPP_Pointers_and_Casts]].

## 5. What does `volatile` mean, and when do you use it?

**Spoken answer**

`volatile` tells the compiler that accesses to an object are significant and must not be removed as ordinary unused accesses. 
In embedded systems, a common use is accessing memory-mapped hardware registers, because hardware can change their values independently of the program. However, volatile is not a replacement for atomics, mutexes, or memory barriers.

```cpp
// Illustrative address; use the actual device header in production.
auto* const status = reinterpret_cast<volatile const unsigned*>(0x40000000u);
```

> [!warning]- Interview trap
> Volatile does not make a read-modify-write operation atomic. It does not make shared data thread-safe or disable all optimizations. For ISR communication, use the platform's documented atomic or critical-section mechanisms as appropriate.

## 6. What is `auto`?

**Spoken answer**

`auto` lets the compiler deduce a variable's type from its initializer. 
It reduces unnecessary type repetition and is especially useful with long iterator or template types. 
I still use explicit types when they make an interface or an important conversion easier to understand.

```cpp
auto count = 10;         // int
const int value = 3;
auto copy = value;       // int
const auto& ref = value; // const int&
```

> [!note]- Technical notes
> Modern type deduction was introduced in C++11. Plain `auto` generally drops references and top-level const. It does not decide storage duration or imply stack allocation.

## 7. What is an inline function, and when would you use it?

**Spoken answer**

An inline function can be defined in a header and included in multiple source files, as long as the definitions follow C++ rules. 
The compiler may also replace a function call with the function body to reduce call overhead. 
But the inline keyword does not force that optimization. 
I let the compiler make that decision unless profiling shows a reason to do otherwise.

```cpp
inline int add(int a, int b) { return a + b; }
```

> [!note]- Technical notes
> `inline` primarily affects the One Definition Rule (ODR). Inlining can happen without the keyword and can increase code size. C++17 also supports inline variables.

## 8. What is `mutable`?

**Spoken answer**

`mutable` allows a non-static data member to be changed even inside a const member function. A common example is a cache or a mutex that does not change the logical state of the object. I use it when the public meaning of const should remain unchanged.

> [!warning]- Interview trap
> Mutable does not provide synchronization. It is not limited to private members and should not be used to hide meaningful state changes.

## 9. What is the scope resolution operator `::`?

**Spoken answer**

The scope resolution operator tells the compiler which namespace or class a name belongs to. We use it for names like `std::cout`, for defining class member functions outside the class, and for referring to a global name with a leading `::`.

```cpp
int value = 1;
void f() {
    int value = 2;
    auto globalValue = ::value;
}
```

## 10. What is `thread_local`?

**Spoken answer**

A thread-local variable gives each thread its own instance of that variable. It is useful when each thread needs independent state without sharing it with other threads. However, it uses additional memory per thread, which matters in embedded systems.

> [!note]- Technical notes
> Its name still follows ordinary scope and linkage rules. A pointer to a thread-local object may be shared, subject to platform and lifetime constraints.

## Quick recall

- `register`: historical hint, not a guarantee; removed as a specifier in C++17.
- `volatile` vs atomic: hardware access semantics vs atomic operations and memory ordering.
- `const` vs `constexpr`: restricted modification vs constant-expression capability.
- `static` at namespace scope: internal linkage, not just visibility within a file.
