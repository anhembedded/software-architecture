---
title: "C++ Pointers and Casts"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# C++ Pointers and Casts

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is the difference between a pointer and a reference?

**Spoken answer**

A pointer stores an address. It can be null, and it can point to different objects during its lifetime. A reference is an alias for an existing object. It must be initialized and cannot be made to refer to a different object afterward. 
I use a reference when an object is required, and a pointer when the object is optional or when I need to change the target.

> [!warning]- Interview trap
> A reference can still become dangling if the referred object is destroyed. A reference is not a guarantee of valid lifetime. Raw pointers do not express ownership by themselves.

## 2. How do const pointers work?

**Spoken answer**

There are two things we can protect: the pointer itself and the data it points to. A pointer to const prevents us from changing the value through the pointer. A const pointer cannot change its target. We can also combine both forms.

```cpp
int a = 1, b = 2;
int* const p1 = &a;       // Fixed target; writable data.
const int* p2 = &a;       // Changeable target; read-only access.
const int* const p3 = &a; // Fixed target; read-only access.
```

| Declaration | Can change target? | Can write through pointer? |
|---|---|---|
| `int* const` | No | Yes |
| `const int*` | Yes | No |
| `const int* const` | No | No |

## 3. What is the `this` pointer?

**Spoken answer**

`this` points to the current object inside a non-static member function. It allows us to access the object's members and can be used to return the current object for method chaining. 
Static member functions do not have a `this` pointer because they are not associated with a specific object.

```cpp
class Config {
    int value = 0;
public:
    Config& setValue(int value) {
        this->value = value;
        return *this;
    }
};
```

> [!note]- Technical notes
> `this` is a pointer expression, not a variable of type `T* const`. In an ordinary const member function it has type `const T*`. A friend non-member function has no implicit `this`. C++23 explicit-object member functions also have no implicit `this`.

## 4. What is a `void*`?

**Spoken answer**

A void pointer is a generic object pointer. 
It can hold the address of an object without knowing its type. 
We cannot dereference it directly because the compiler needs the actual type. In C++, we must explicitly convert it back to the correct object pointer type before using it.

```cpp
int value = 42;
void* raw = &value;
int* typed = static_cast<int*>(raw);
```

> [!note]- Technical notes
> Useful in C APIs, callbacks and allocator interfaces. Standard C++ does not allow ordinary pointer arithmetic on `void*`. Function pointers are not generally interchangeable with `void*` portably.

## 5. What pointer errors are common in C++?

**Spoken answer**

Common errors include null pointer dereferences, dangling pointers, memory leaks, double deletion, and out-of-bounds access. Many of these cause undefined behavior, which means the program may crash or appear to work. I prevent them by using clear ownership, RAII, initialized pointers, and bounds checks.

| Error | Meaning | Prevention |
|---|---|---|
| Null dereference | Access through null | Validate optional pointer |
| Dangling / use-after-free | Object lifetime has ended | Manage lifetime and ownership |
| Memory leak | Owned allocation lost or not released | RAII / smart pointer |
| Double delete | Same allocation released twice | Single clear owner |
| Wild pointer | Uninitialized pointer used | Initialize to valid target or null |
| Invalid pointer | Pointer not valid for operation | Check lifetime, alignment and origin |
| Out-of-bounds | Access outside array | Use sizes and bounds checks |
| Type mismatch | Access object through invalid type | Correct casts and object types |

> [!note]- Technical notes
> Setting one pointer to null after deletion does not fix aliases. AddressSanitizer and UndefinedBehaviorSanitizer can help on supported test targets; they do not prove absence of errors.

## 6. What are the main C++ casts?

**Spoken answer**

C++ provides four named casts. I use `static_cast` for ordinary explicit conversions, `dynamic_cast` when I need a checked conversion in a polymorphic hierarchy, `const_cast` to change const qualification, and `reinterpret_cast` for low-level conversions. C-style casts are less clear because they can combine several kinds of conversion.

| Cast               | Typical purpose                             | Key risk                            |
| ------------------ | ------------------------------------------- | ----------------------------------- |
| `static_cast`      | Numeric conversions, known type conversions | Unchecked downcast; narrowing       |
| `dynamic_cast`     | Checked downcast or cross-cast              | RTTI cost/availability; failure     |
| `const_cast`       | Change const/volatile qualification         | Modifying truly const object is UB  |
| `reinterpret_cast` | Low-level pointer/integer conversions       | Alignment, aliasing, invalid access |
| C-style cast       | Legacy explicit conversion                  | Can hide unsafe conversion          |

> [!note]- Technical notes
> A failed pointer `dynamic_cast` returns `nullptr`; a failed reference cast throws `std::bad_cast`. A cross-cast can reach another base of the same most-derived object. Checked runtime casts generally require a polymorphic source type. `static_cast` is checked for permitted conversions at compile time, but the conversion itself may execute at runtime. `reinterpret_cast` does not make dereferencing an unrelated type valid.

## Quick recall

- Can you use `this` in a static function? No.
- Can a reference be reassigned to another object? No.
- Can `void*` be dereferenced directly? No.
- Can `const_cast` safely modify a truly const object? No.
- Can `dynamic_cast` fail with a reference? Yes, it throws `std::bad_cast`.
