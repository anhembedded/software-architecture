---
title: "C++ OOP Principles and Rule of Five"
aliases:
  - Four Pillars of OOP
  - C++ Rule of Five
  - C++ Resource Management Interview
tags:
  - cpp
  - oop
  - interview
  - embedded
  - resource-management
status: reviewing
---

# C++ OOP Principles and Rule of Five

> [!abstract] Interview preparation
> **Target:** Middle–Senior Embedded Software Engineer  
> **Language:** English — natural spoken answers  
> **Approach:** Definition → Mechanism → Design perspective → Engineering judgment

> [!tip] How to practice
> Start with the **Spoken answer**. Use the technical notes when the interviewer asks follow-up questions. Focus on explaining the ideas naturally rather than memorizing every sentence.

Related: [[CPP_OOP_Interview_Notes]]

## Table of Contents

- [[#1. What is encapsulation?]]
- [[#2. What is polymorphism?]]
- [[#3. What is inheritance?]]
- [[#4. What is abstraction?]]
- [[#5. What is the difference between abstraction and encapsulation?]]
- [[#6. What are the four pillars of OOP?]]
- [[#7. What is the Rule of Five?]]
- [[#8. What are the six special member functions in C++?]]
- [[#9. What are the Rule of Three and the Rule of Zero?]]
- [[#10. Do resource-owning classes always need the Rule of Five?]]
- [[#Useful Interview Expressions]]
- [[#Self-review Checklist]]

---

# Part I — Object-Oriented Programming Principles

## 1. What is encapsulation?

### Spoken answer

Encapsulation is about building self-contained objects that manage their own state and behavior.

An object hides its internal implementation details and exposes a clear public interface. Rather than allowing other components to modify its internal state directly, it controls how that state can be accessed and changed.

This helps protect data integrity, reduce coupling, and make the system easier to maintain and evolve.

### Example — UART driver

```cpp
class UartDriver {
public:
    bool initialize();
    bool transmit(const uint8_t* data, size_t size);

private:
    bool initialized_ = false;
    // Internal hardware configuration and state.
};
```

The caller uses the public interface without needing to manage the driver's internal state or hardware details directly.

> [!note]- Technical notes
> - Encapsulation combines state and behavior within a controlled boundary.
> - Access specifiers are language mechanisms that support encapsulation, but encapsulation is a broader design principle.
> - A class should protect its invariants through meaningful operations rather than exposing unrestricted setters for every member.
> - Encapsulation does not guarantee low coupling by itself; the quality of the interface matters.

> [!quote]- Quick interview answer
> Encapsulation means hiding internal implementation details and controlling access to an object's state through a clear public interface.

---

## 2. What is polymorphism?

### Spoken answer

Polymorphism means that different types can fulfill the same contract in their own ways.

They share a common concept or interface, but their actual behavior can be different.

A simple example is calling `draw()` on different shapes. A circle and a rectangle implement the operation differently, but the caller interacts with them through the same interface.

This allows us to write code that depends on a common abstraction rather than a specific implementation.

### Example — Runtime polymorphism

```cpp
class Shape {
public:
    virtual ~Shape() = default;
    virtual void draw() const = 0;
};

class Circle : public Shape {
public:
    void draw() const override {
        // Draw a circle.
    }
};

class Rectangle : public Shape {
public:
    void draw() const override {
        // Draw a rectangle.
    }
};

void render(const Shape& shape) {
    shape.draw();
}
```

> [!note]- Technical notes
> - Runtime polymorphism is commonly implemented through virtual functions and inheritance.
> - Compile-time polymorphism can be achieved through templates and function or operator overloading.
> - Virtual dispatch selects the appropriate final overrider based on the object's dynamic type.
> - A v-table and v-pointer are common implementation techniques, not requirements of the C++ standard.
> - In embedded systems, static polymorphism may be useful when runtime flexibility is not required. Consider memory, timing, code size, and testability.

> [!quote]- Quick interview answer
> Polymorphism allows different types to provide different behaviors behind a common interface or contract.

---

## 3. What is inheritance?

### Spoken answer

Inheritance is a relationship where a more specific type builds on a more general one.

A derived class can reuse or extend the characteristics and behavior of its base class. It can also provide its own implementation of virtual functions.

From a design perspective, I usually use public inheritance when there is a meaningful is-a relationship. If the goal is simply to reuse functionality, I generally prefer composition.

### Example — Device interface

```cpp
class Sensor {
public:
    virtual ~Sensor() = default;
    virtual float read() = 0;
};

class TemperatureSensor : public Sensor {
public:
    float read() override {
        return 25.0f; // Illustrative value.
    }
};
```

A temperature sensor is a specific type of sensor and can be used wherever the sensor contract is expected.

> [!note]- Technical notes
> - Public inheritance normally represents an is-a relationship and should preserve the base class's behavioral contract (Liskov Substitution Principle).
> - Private inheritance has different semantics and is not public substitutability.
> - Inheritance does not give a derived class direct access to private base members.
> - Composition often provides better separation when there is no genuine subtype relationship.

> [!quote]- Quick interview answer
> Inheritance allows a more specific type to build on a general type by extending or refining its behavior.

---

## 4. What is abstraction?

### Spoken answer

Abstraction is about identifying what is essential and expressing it as a higher-level concept.

Instead of exposing every implementation detail, we create a simplified model that captures the behavior and relationships needed to solve a particular problem.

For example, a communication interface may expose operations such as `send()` and `receive()` without requiring the caller to understand how SPI, UART, or another underlying transport works.

This allows different parts of the system to work at the appropriate level of abstraction.

### Example — Communication interface

```cpp
class CommunicationInterface {
public:
    virtual ~CommunicationInterface() = default;
    virtual bool send(const uint8_t* data, size_t size) = 0;
};
```

The abstraction describes what the component does, rather than how it does it. A concrete implementation supplies the transport-specific behavior.

> [!note]- Technical notes
> - Abstraction is not limited to abstract classes or virtual functions.
> - Functions, APIs, templates, data types, and modules can all provide abstractions.
> - A useful abstraction hides irrelevant details while preserving important constraints, such as timing, errors, and ownership.
> - In embedded systems, hiding hardware details does not mean ignoring hardware limitations.

> [!quote]- Quick interview answer
> Abstraction means focusing on the essential characteristics of a concept while hiding details that are unnecessary at the current level of understanding.

---

## 5. What is the difference between abstraction and encapsulation?

### Spoken answer

Abstraction is about deciding what matters to the caller, while encapsulation is about controlling how the implementation and internal state are accessed.

For example, a UART driver's `transmit()` function is an abstraction of the communication process. Keeping its registers, buffers, and internal state private is an example of encapsulation.

The two principles complement each other, but they address different aspects of software design.

| Principle | Main question | Example |
| --- | --- | --- |
| Abstraction | What should the caller know? | A `transmit()` operation. |
| Encapsulation | How is access to the implementation controlled? | Private registers and buffers. |

> [!warning]- Interview trap
> Both principles can hide details, but abstraction primarily defines the relevant model or contract; encapsulation primarily establishes boundaries and controls access.

---

## 6. What are the four pillars of OOP?

### Concise spoken answer

- **Encapsulation:** Hide internal details and control access to an object's state through a clear interface.
- **Abstraction:** Focus on essential concepts and hide unnecessary complexity.
- **Inheritance:** Model a relationship where a more specific type builds on a general one.
- **Polymorphism:** Allow different types to fulfill the same contract in their own ways.

### How the four principles work together

```mermaid
flowchart TD
    A[Abstraction: define the contract]
    B[Encapsulation: protect the implementation]
    C[Inheritance: establish a subtype relationship]
    D[Polymorphism: provide different behaviors]
    A --> B
    A --> C
    C --> D
```

> [!note]- Design perspective
> The diagram illustrates one common object-oriented design, not a required sequence. Abstraction and encapsulation can exist without inheritance. Polymorphism can also be achieved without inheritance, for example through templates.

---

# Part II — Special Member Functions and Resource Management

## 7. What is the Rule of Five?

### Spoken answer

The Rule of Five is a C++ design guideline related to resource management.

It says that if a class needs to explicitly define or delete one of the five resource-related special member functions, we should consider the other four as well.

These are the destructor, copy constructor, copy assignment operator, move constructor, and move assignment operator.

This is particularly important when a class directly owns resources such as heap memory, file handles, network sockets, or hardware resources. We need to decide how those resources are copied, transferred, and released to avoid problems like resource leaks and double deletion.

However, I generally prefer the Rule of Zero whenever possible, by delegating resource ownership to RAII types such as smart pointers or standard containers.

### The five functions

| Special member function | Typical signature | Responsibility |
| --- | --- | --- |
| Destructor | `~T()` | Release owned resources. |
| Copy constructor | `T(const T&)` | Initialize a new object from an existing one. |
| Copy assignment | `T& operator=(const T&)` | Replace an existing object's state by copying. |
| Move constructor | `T(T&&)` | Initialize from an rvalue, potentially transferring resources. |
| Move assignment | `T& operator=(T&&)` | Replace an existing object's state, potentially transferring resources. |

> [!warning]- Interview trap
> The **default constructor is not part of the Rule of Five**. C++ has six kinds of special member functions in total, but only five are covered by this rule. The rule is a guideline, not a requirement to implement all five manually. Some can be defaulted or deleted as appropriate.

> [!quote]- Very short interview answer
> The Rule of Five says that if a class explicitly manages resource-related special member functions, we should consider all five: the destructor, copy constructor, copy assignment, move constructor, and move assignment. The goal is to ensure safe resource ownership and lifetime management.

---

## 8. What are the six special member functions in C++?

### 8.1. Default constructor

#### Spoken answer

A default constructor is a constructor that can be called without arguments. Its responsibility is to establish the object's initial state.

If no constructor or constructor template is user-declared, the compiler can implicitly declare a default constructor. However, it may be deleted if the object's members or base classes cannot be initialized appropriately.

```cpp
Device device{};
```

> [!note]- Technical notes
> - A constructor whose parameters all have default arguments can also be a default constructor.
> - Declaring another constructor generally prevents implicit declaration of the default constructor.
> - Use `T() = default;` when an explicitly defaulted constructor is appropriate.
> - Default construction does not always zero-initialize every member.

### 8.2. Destructor

#### Spoken answer

The destructor is called when an object is destroyed. Its main responsibility is to clean up any resources owned by that object.

In C++, this is a fundamental part of RAII, where resource lifetime is tied to object lifetime.

```cpp
~Device() = default;
```

> [!note]- Technical notes
> - Member and base class destructors are invoked automatically during destruction.
> - Destructors should normally not allow exceptions to escape.
> - Use a public virtual destructor when destruction through a base-class pointer is supported.

### 8.3. Copy constructor

#### Spoken answer

A copy constructor is used to initialize a new object from an existing object of the same type.

It defines how the object's state is copied, including how any resources owned by the object should be handled.

```cpp
Device a;
Device b = a; // Copy construction, if copying is supported.
```

> [!note]- Technical notes
> - The typical signature is `T(const T&)`.
> - The implicitly defined copy constructor performs memberwise copying of base classes and non-static data members.
> - Copying an owning raw pointer without duplicating or otherwise managing the resource can lead to double deletion.
> - Non-copyable types can explicitly delete their copy constructor.

### 8.4. Copy assignment operator

#### Spoken answer

The copy assignment operator is used when we assign one existing object to another.

Unlike copy construction, the destination object already exists, so we need to handle its current state and resources before or while replacing them with the copied state.

```cpp
Device a;
Device b;
b = a; // Copy assignment, if copying is supported.
```

> [!note]- Technical notes
> - The typical signature is `T& operator=(const T&)`.
> - A custom implementation must consider self-assignment, existing resources, and exception safety.
> - Copy-and-swap is one possible implementation strategy, not a universal requirement.

### 8.5. Move constructor

#### Spoken answer

A move constructor initializes a new object from an rvalue.

For resource-owning types, it often transfers ownership of the underlying resource instead of creating an independent copy. This can avoid expensive allocations and copying.

```cpp
Device a;
Device b = std::move(a); // Move construction if a suitable move is selected.
```

> [!note]- Technical notes
> - The typical signature is `T(T&&)`.
> - `std::move()` does not move anything by itself; it casts its argument to an rvalue expression so overload resolution can select a move operation.
> - Move operations do not necessarily transfer ownership or guarantee better performance; their behavior depends on the type.
> - A resource-owning type should leave the source in a safe state for destruction and any other operations promised by its contract. Standard-library types generally have a valid but unspecified moved-from state unless otherwise specified.
> - Mark move operations `noexcept` when they truly cannot throw. This can help standard containers use move operations during reallocation.

### 8.6. Move assignment operator

#### Spoken answer

The move assignment operator assigns from an rvalue to an object that already exists.

For a resource-owning class, it typically handles the destination's existing resource and then transfers ownership from the source object.

The main difference from a move constructor is that the destination already has an established lifetime and may already own resources.

```cpp
Device a;
Device b;
b = std::move(a); // Move assignment if a suitable move is selected.
```

> [!note]- Technical notes
> - The typical signature is `T& operator=(T&&)`.
> - Consider the destination's existing resources and possible self-move assignment.
> - If a move operation is unavailable, overload resolution may select a copy operation instead, or fail if no suitable operation exists.

### Construction vs assignment

| Operation | Destination already exists? | Source category (typical) |
| --- | --- | --- |
| Copy construction | No | lvalue |
| Copy assignment | Yes | lvalue |
| Move construction | No | rvalue |
| Move assignment | Yes | rvalue |

> [!note]- Technical nuance
> The source categories in this table describe typical use, not strict restrictions. A copy operation taking `const T&` can also accept rvalues, and guaranteed copy elision can avoid a copy or move entirely in certain expressions.

---

## 9. What are the Rule of Three and the Rule of Zero?

### Spoken answer

The Rule of Three is the older C++ guideline. If we need to explicitly manage a destructor, copy constructor, or copy assignment operator, we should consider all three.

The Rule of Five extends that idea to include move construction and move assignment, which were introduced in C++11.

The Rule of Zero takes a different approach. Instead of implementing these functions ourselves, we rely on RAII types to handle resources automatically. This makes the class simpler and reduces the risk of resource-management bugs.

In practice, I prefer the Rule of Zero unless the class itself is responsible for implementing a resource ownership mechanism.

| Guideline | Focus |
| --- | --- |
| Rule of Three | Destruction and copying. |
| Rule of Five | Destruction, copying, and moving. |
| Rule of Zero | Delegate ownership to types with correct lifetime semantics. |

### Example — Rule of Zero

```cpp
#include <cstdint>
#include <vector>

class Packet {
private:
    std::vector<std::uint8_t> payload_;
};
```

The vector manages its own storage. `Packet` can rely on the compiler-generated special member functions, with copy and move behavior inherited from its members' semantics.

> [!note]- Embedded perspective
> The Rule of Zero does not require dynamic allocation. A fixed-size `std::array`, a suitable RAII hardware wrapper, or a project-specific resource handle can be more appropriate when memory usage and timing must be predictable.

---

## 10. Do resource-owning classes always need the Rule of Five?

### Spoken answer

Not necessarily. It depends on how the class manages ownership and what operations make sense for the resource.

For example, if a class owns a hardware peripheral exclusively, copying may not be meaningful. In that case, I would explicitly disable copying. Depending on the hardware and ownership model, moving might also be disabled.

If the class delegates ownership to an existing RAII type, it may not need to define any special member functions at all.

The important thing is to design the class around a clear ownership model rather than blindly implementing all five functions.

### Example — Exclusive, non-copyable hardware resource

```cpp
class PeripheralOwner {
public:
    explicit PeripheralOwner(Peripheral& peripheral);
    ~PeripheralOwner();

    PeripheralOwner(const PeripheralOwner&) = delete;
    PeripheralOwner& operator=(const PeripheralOwner&) = delete;

    PeripheralOwner(PeripheralOwner&&) = delete;
    PeripheralOwner& operator=(PeripheralOwner&&) = delete;

private:
    Peripheral& peripheral_;
};
```

This is a conceptual example: `Peripheral`, acquisition, release, and exclusivity enforcement are project-specific. The reference itself does not establish ownership; the class's resource-management contract and implementation must do that.

> [!note]- Technical notes
> - A user-declared destructor, copy constructor, copy assignment operator, move constructor, or move assignment operator can prevent implicit declaration of move operations.
> - Declaring a move constructor or move assignment operator can cause implicitly declared copy operations to be defined as deleted.
> - Members and base classes can also make compiler-generated special member functions deleted.
> - `= default` and `= delete` are useful ways to express deliberate ownership semantics.
> - Exclusive hardware handles, locks, and sockets should not be blindly duplicated. Their copy and move policies depend on their underlying APIs and contracts.

---

## Useful Interview Expressions

| Expression | When to use it |
| --- | --- |
| At a higher level of abstraction... | Explain the concept rather than its implementation. |
| From a design perspective... | Discuss architectural intent. |
| They fulfill the same contract in different ways. | Describe polymorphism. |
| The caller does not need to know the implementation details. | Explain abstraction or encapsulation. |
| I prefer composition when there is no meaningful is-a relationship. | Discuss inheritance trade-offs. |
| It depends on the ownership model. | Discuss copy and move semantics. |
| The destination object already exists. | Distinguish construction and assignment. |
| I would explicitly disable copying. | Explain exclusive ownership. |
| I prefer to delegate resource management to an RAII type. | Explain the Rule of Zero. |
| The goal is to maintain a valid object state. | Discuss invariants and lifetime. |

---

## Self-review Checklist

- [ ] Explain all four OOP pillars naturally, without reading notes.
- [ ] Distinguish abstraction from encapsulation using an embedded example.
- [ ] Explain when composition is preferable to inheritance.
- [ ] Name all five functions in the Rule of Five without including the default constructor.
- [ ] Name all six kinds of special member functions in C++.
- [ ] Explain copy construction versus copy assignment.
- [ ] Explain move construction versus move assignment.
- [ ] Explain what `std::move()` actually does.
- [ ] Explain the Rule of Three, Five, and Zero.
- [ ] Explain why an exclusively owned hardware resource may be non-copyable or non-movable.
- [ ] Explain how RAII can work without heap allocation.
