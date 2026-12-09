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

A smart pointer is an object that acts like a normal pointer but automatically manages memory for us, and handle ownership

With raw pointers, we must remember to call `delete` manually. Smart pointers help prevent memory leaks and ownership-related bugs by releasing resources automatically when they are no longer needed.

The most common smart pointers are `unique_ptr`, `shared_ptr`, and `weak_ptr`.

## 2. When would you use `std::unique_ptr`?

**Spoken answer**

I use `unique_ptr` when an object has one owner. 
It cannot be copied, but ownership can be transferred using move semantics. 
When the owning pointer is destroyed, it releases the resource. This is my default choice when dynamic allocation is needed and ownership is exclusive.

```cpp
auto device = std::make_unique<Device>();
auto owner = std::move(device);
```

> [!note]- Technical notes
> The moved-from `unique_ptr` is empty. Custom deleters can manage non-memory resources. `make_unique` was added in C++14. With a simple deleter, overhead is usually close to a raw pointer; size is implementation-dependent.

## 3. When would you use `std::shared_ptr`?

**Spoken answer**

_I use `shared_ptr` when multiple objects need to share ownership of the same resource. 

For example, several components might need access to the same object.

`shared_ptr` keeps track of how many owners exist using reference counting. Every time a new `shared_ptr` is copied, the count increases, and when a `shared_ptr` is destroyed, the count decreases.

Once the last owner releases the object, the memory is automatically freed.

However, I don't use `shared_ptr` by default because it has some overhead from maintaining the reference count. If there is only one clear owner, I prefer `unique_ptr` because it's simpler and more efficient.

> [!note]- Technical notes
> A control block tracks strong and weak references. The managed object is destroyed when the strong count reaches zero, but the control block may remain while weak references exist. `make_shared` typically combines object and control-block allocation. Separate shared pointers sharing a control block can be used concurrently, but the object itself is not automatically thread-safe.

## 4. What is `std::weak_ptr`?

**Spoken answer**

A `weak_ptr` is a non-owning reference to an object that is managed by a `shared_ptr`.

Sometimes we need to refer to an object, but we don't want to participate in its ownership. If we used another `shared_ptr`, it would increase the reference count and keep the object alive longer than necessary.

A `weak_ptr` lets us observe the object without owning it. Because it doesn't affect the reference count, the object can still be destroyed when the last `shared_ptr` is released.

Before using the object, I call `lock()` to get a temporary `shared_ptr`. If the object has already been destroyed, `lock()` returns an empty `shared_ptr`.

A common use case is breaking circular references between objects that use `shared_ptr`.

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

I use a smart pointer to express ownership, and a raw pointer or reference for non-owning access when the lifetime is clear. 
I prefer `unique_ptr` for exclusive ownership, `shared_ptr` for genuine shared ownership, and `weak_ptr` for observing shared objects. In a resource-constrained system, I also consider whether dynamic allocation is needed at all.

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
