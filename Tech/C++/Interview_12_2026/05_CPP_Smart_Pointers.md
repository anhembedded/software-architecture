---
title: "C++ Smart Pointers and Ownership"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# C++ Smart Pointers and Ownership

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What are smart pointers?

**Spoken answer**

Smart pointers are RAII objects that help manage the lifetime of dynamically allocated objects. They make ownership explicit and release resources automatically when appropriate. C++ has three main types: `unique_ptr`, `shared_ptr`, and `weak_ptr`. I choose between them based on the ownership model, not simply because one is more convenient.

## 2. When would you use `std::unique_ptr`?

**Spoken answer**

I use `unique_ptr` when an object has one owner. It cannot be copied, but ownership can be transferred using move semantics. When the owning pointer is destroyed, it releases the resource. This is my default choice when dynamic allocation is needed and ownership is exclusive.

```cpp
auto device = std::make_unique<Device>();
auto owner = std::move(device);
```

> [!note]- Technical notes
> The moved-from `unique_ptr` is empty. Custom deleters can manage non-memory resources. `make_unique` was added in C++14. With a simple deleter, overhead is usually close to a raw pointer; size is implementation-dependent.

## 3. When would you use `std::shared_ptr`?

**Spoken answer**

I use `shared_ptr` when several components genuinely share ownership of an object. It uses reference counting, and the managed object is destroyed when the last owning shared pointer is released. It is useful, but it introduces extra memory and reference-counting overhead. I avoid it when one clear owner is enough.

> [!note]- Technical notes
> A control block tracks strong and weak references. The managed object is destroyed when the strong count reaches zero, but the control block may remain while weak references exist. `make_shared` typically combines object and control-block allocation. Separate shared pointers sharing a control block can be used concurrently, but the object itself is not automatically thread-safe.

## 4. What is `std::weak_ptr`?

**Spoken answer**

A weak pointer observes an object managed by shared pointers without owning it. It does not keep the object alive. Before accessing the object, I call `lock` to obtain a temporary shared pointer if the object still exists. Weak pointers are useful for breaking reference cycles.

```cpp
auto owner = std::make_shared<Device>();
std::weak_ptr<Device> observer = owner;
if (auto device = observer.lock()) {
    device->update();
}
```

> [!note]- Technical notes
> Checking `expired()` alone does not safely hold the object alive; use `lock()`.

## 5. How do you choose between raw and smart pointers?

**Spoken answer**

I use a smart pointer to express ownership, and a raw pointer or reference for non-owning access when the lifetime is clear. I prefer `unique_ptr` for exclusive ownership, `shared_ptr` for genuine shared ownership, and `weak_ptr` for observing shared objects. In a resource-constrained system, I also consider whether dynamic allocation is needed at all.

| Ownership need | Typical choice |
|---|---|
| Exclusive | `unique_ptr` |
| Shared | `shared_ptr` |
| Observe shared owner | `weak_ptr` |
| Borrow, required | Reference |
| Borrow, optional | Raw pointer |

> [!warning]- Interview trap
> Smart pointers do not prevent every leak or dangling reference. Shared ownership cycles can leak, and a borrowed raw pointer can outlive its owner. Do not construct two independent owning `shared_ptr`s from the same raw pointer.

## Quick recall

- Which smart pointer is the usual default? `unique_ptr` when exclusive ownership fits.
- Why use `weak_ptr`? Observe without extending lifetime and break ownership cycles.
- Is `shared_ptr` automatically thread-safe for the managed object? No.
- What does `std::move` do? Enables move overload selection; the selected operation performs the move.

Related: [[02_CPP_Resource_Management]] and [[CPP_OOP_Principles_and_Rule_of_Five]].
