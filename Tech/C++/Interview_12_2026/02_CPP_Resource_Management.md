---
title: "C++ Resource Management"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# C++ Resource Management

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is the difference between `new` and `malloc`?

**Spoken answer**

`new` is a C++ expression that normally allocates memory and initializes an object. _For class types, it calls the constructor. 

`malloc` is a C library function that only allocates raw memory. It does not call constructors and returns a `void*`. 

If allocation fails, ordinary `new` throws an exception, while `malloc` returns a null pointer. In modern C++, I usually prefer RAII rather than managing memory directly.

| Aspect | `new` expression | `malloc` |
|---|---|---|
| Result | Typed pointer | `void*` |
| Initialization | Initializes object; may call constructor | No constructor call |
| Failure | Usually `std::bad_alloc` | Null pointer |
| Release | `delete` / `delete[]` | `free` |

> [!note]- Technical notes
> `operator new` is the allocation function and is distinct from a new-expression. Allocation functions can be replaced or overloaded where allowed. `new (std::nothrow)` can return null. Placement new can construct an object in existing storage. Modern C++ has special implicit-lifetime rules for some types, but `malloc` does not run constructors.

## 2. What is the difference between `delete` and `free`?

**Spoken answer**

`delete` destroys an object and releases its storage.
`free` releases memory without calling a destructor. 
We must use the matching allocation and deallocation methods. _For example, memory obtained through `malloc` must not be released with `delete`.

> [!note]- Technical notes
> `free` also matches `calloc`, `realloc` and other compatible C allocation functions. `operator delete` can be customized; the delete-expression itself is not overloaded like an ordinary operator. Mismatched deallocation is undefined behavior.
> 
> I don't remember every detail off the top of my head, but I believe the main differences are the parameters they take, how the allocated memory is initialized, and whether they're used for allocation or reallocation of memory

## 3. What is the difference between `delete` and `delete[]`?

**Spoken answer**

`delete` is used for a single object created with `new`. 
`delete[]` is used for an array created with `new[]`. 

_For an array of class objects, it calls the destructor of each element before releasing the storage. Using the wrong form leads to undefined behavior.

```cpp
int* value = new int(42);
delete value;
int* values = new int[5];
delete[] values;
```

> [!tip]- Practical choice
> Prefer `std::vector`, `std::array`, or `std::unique_ptr<T[]>` when appropriate. They communicate ownership or size more clearly.

## 4. What is RAII?

**Spoken answer**

RAII stands for Resource Acquisition Is Initialization. 
The idea is to connect a resource's lifetime to an object's lifetime. 
_The object manages the resource and releases it automatically when it is destroyed. 
This helps prevent resource leaks and makes cleanup reliable, even when a function returns early or throws an exception. RAII is useful for memory, files, sockets, and locks.

```cpp
std::mutex mutex;
void update() {
    std::lock_guard<std::mutex> lock(mutex);
    // Access shared data.
} // Automatically unlocks.
```

> [!note]- Technical notes
> An RAII wrapper may acquire a resource in its constructor or take ownership of an existing resource. If construction fails, already constructed subobjects are cleaned up. Prefer the Rule of Zero when existing RAII types can manage ownership for you. See [[CPP_OOP_Principles_and_Rule_of_Five]].

## 5. What is stack unwinding?

**Spoken answer**

When an exception is thrown, C++ looks for a matching handler. As control leaves the affected scopes, fully constructed local objects are destroyed in reverse order. This process is called stack unwinding. RAII makes it useful because resources are automatically released during cleanup.

> [!warning]- Interview trap
> Exception handling is performed by the runtime using compiler-generated information, not by the compiler searching for handlers at runtime. If no handler exists, `std::terminate` is called; whether unwinding happens first is implementation-defined. In embedded builds with exceptions disabled, RAII still works for normal scope exit.

## Quick recall

- Does `malloc` call a constructor? No.
- Is `new` the same as `operator new`? No; the latter allocates storage.
- Can RAII manage hardware resources? Yes, if ownership and cleanup are well defined.
- What is the main benefit of RAII? Predictable ownership and automatic cleanup.
