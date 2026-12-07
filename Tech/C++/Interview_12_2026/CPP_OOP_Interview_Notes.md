---
title: "C++ OOP - Interview Questions"
aliases:
  - C++ OOP Interview
  - Object-Oriented Programming
tags:
  - cpp
  - oop
  - interview
  - embedded
  - software-engineering
status: reviewing
---

# C++ OOP — Interview Questions

> [!abstract] Interview preparation
> **Target:** Middle–Senior Embedded Software Engineer  
> **Language:** English — natural spoken answers  
> **Approach:** Definition → Mechanism → Design perspective → Engineering judgment

> [!tip] How to practice
> Start with the **Spoken answer**. Use the technical notes only when the interviewer asks a follow-up. Try to explain the concept naturally rather than memorizing every sentence.

## Table of Contents

- [[#1. What is the difference between a class and an object?]]
- [[#2. What is a constructor?]]
- [[#3. What is a copy constructor?]]
- [[#4. What are access specifiers in C++?]]
- [[#5. What is the difference between overloading and overriding?]]
- [[#6. Why should a base-class destructor be virtual?]]
- [[#7. When should we use a virtual destructor?]]
- [[#9. What is a friend class?]]
- [[#10. What is a friend function?]]
- [[#11. What are the two main types of polymorphism?]]
- [[#12. How does the compiler know whether a pure virtual function has been overridden?]]
- [[#13. What are static data members and static member functions?]]
- [[#14. When should we use multiple inheritance?]]
- [[#15. What is virtual inheritance?]]
- [[#16. Can we overload a destructor?]]
- [[#17. What is the difference between shallow copy and deep copy?]]
- [[#18. What is the difference between struct, class, and union?]]
- [[#Useful Interview Expressions]]
- [[#Interview Answer Framework]]

---

## 1. What is the difference between a class and an object?

### Spoken answer

From a programmer's perspective, a **class is a blueprint, while an object is a concrete instance of that blueprint**.

A class defines the structure and behavior of its objects. Based on the class definition, the compiler determines the memory layout, generates code for member functions as needed, and may generate supporting structures such as a virtual table.

An object is an actual instance of a class. It occupies memory and can have its own state. If the class is polymorphic, the object typically also contains a virtual table pointer, or v-pointer.

In short, the class defines what an object should be, while the object is the actual realization of that definition.

> [!note]- Technical notes
> - Non-static data members belong to individual objects; static data members do not.
> - Member function code is not duplicated for every object.
> - V-tables and v-pointers are common compiler implementation mechanisms, not requirements of the C++ standard.
> - A class may have no non-static data members, but complete class objects still have nonzero size.

---

## 2. What is a constructor?

### Spoken answer

A constructor is a special member function that is automatically invoked when an object is initialized.

Its main responsibility is to establish a valid initial state for the object. This typically involves initializing member variables, acquiring necessary resources, and establishing class invariants.

In embedded systems, for example, a constructor may initialize a software component or acquire a hardware resource, depending on the design.

> [!note]- Technical notes
> - Prefer member initializer lists for direct initialization.
> - Base classes and members are initialized before the constructor body executes.
> - Members are initialized in declaration order, not initializer-list order.
> - An explicit constructor invocation such as `Device{}` constructs an object; a constructor is not an ordinary method that can be called on an existing object to reinitialize it.
> - Resource acquisition during construction is a common part of RAII.

---

## 3. What is a copy constructor?

### Spoken answer

A copy constructor is a special constructor used to initialize a new object from an existing object of the same type.

The important distinction is that a copy constructor creates a new object, while a copy assignment operator modifies an object that already exists.

### Example

```cpp
MyClass obj1;
MyClass obj2 = obj1; // Copy construction
obj2 = obj1;         // Copy assignment
```

> [!note]- Technical notes
> A typical copy constructor has the signature `MyClass(const MyClass& other)`.
> An implicitly defined copy constructor performs memberwise copying of base subobjects and non-static data members. Whether that duplicates underlying resources depends on their types and ownership semantics.

---

## 4. What are access specifiers in C++?

### Spoken answer

Access specifiers define how class members can be accessed. There are three types: public, private, and protected.

- **Public:** Members can be accessed from outside the class.
- **Private:** Members can only be accessed by the class itself and its friends.
- **Protected:** Members can also be accessed by derived classes, subject to C++ access rules.

From a design perspective, access specifiers help enforce encapsulation and control how other components interact with an object.

> [!note]- Technical notes
> - `class` uses private member and base-class access by default.
> - `struct` uses public member and base-class access by default.
> - Protected access has additional restrictions when a derived class accesses a base member through an object expression.

---

## 5. What is the difference between overloading and overriding?

### Spoken answer

Both are mechanisms associated with polymorphism in C++, but the main difference is when the function call is resolved.

**Overloading** is a form of compile-time polymorphism. It allows multiple functions to have the same name but different parameter lists. The compiler selects the appropriate function based on the arguments and overload resolution rules.

**Overriding** happens when a derived class provides its own implementation of a virtual function declared in a base class. When we call that function through a base-class pointer or reference, the implementation is selected based on the actual type of the object.

Under typical compiler implementations, virtual dispatch uses a v-table and a v-pointer.

In short, overload resolution takes place at compile time, while virtual dispatch can take place at runtime.

### Example

```cpp
void print(int value);
void print(double value); // Overloading

class Base {
public:
    virtual void run() {}
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void run() override {} // Overriding
};
```

> [!note]- Technical notes
> - Overload resolution is performed by the compiler, not the linker.
> - Name mangling commonly gives overloaded functions distinct linker symbols.
> - Return type alone generally cannot distinguish function overloads.
> - `override` allows the compiler to detect an incorrect overriding declaration.
> - A compiler may devirtualize a virtual call if it can determine the target.

---

## 6. Why should a base-class destructor be virtual?

### Spoken answer

The main reason is to ensure that a derived object is destroyed correctly when it is deleted through a base-class pointer.

If the base-class destructor is virtual, the derived-class destructor is called first, followed by the base-class destructor.

Without a virtual destructor, ordinary deletion of a derived object through a base-class pointer results in undefined behavior. This can lead to incomplete cleanup, resource leaks, or other unexpected behavior.

### Example

```cpp
class Base {
public:
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    ~Derived() override = default;
};

Base* ptr = new Derived();
delete ptr;
```

> [!warning]- Interview trap
> Do not say that a non-virtual destructor always causes only the base destructor to run. The ordinary polymorphic deletion scenario without a virtual destructor is **undefined behavior**, so the standard does not guarantee that outcome.

---

## 7. When should we use a virtual destructor?

### Spoken answer

A virtual destructor is necessary when a base class is intended to support polymorphic destruction through a base-class pointer.

This is particularly common for interfaces and objects that are owned through base-class pointers.

However, not every class needs a virtual destructor. A common C++ guideline is that a base-class destructor should be either **public and virtual, or protected and non-virtual**.

In embedded systems, I prefer not to introduce virtual functions unnecessarily, especially when runtime polymorphism is not required.

> [!note]- Technical notes
> - A public virtual destructor permits polymorphic deletion.
> - A protected non-virtual destructor prevents ordinary external deletion through a base pointer.
> - A class does not need to own resources to require correct polymorphic destruction.
> - A virtual destructor may introduce per-object overhead if it makes an otherwise non-polymorphic class polymorphic.

---

## 9. What is a friend class?

### Spoken answer

A friend class is a class that has been explicitly granted access to the private and protected members of another class.

It is declared using the `friend` keyword.

From a design perspective, friendship allows two classes to cooperate closely without exposing internal implementation details through the public interface. However, I would use it carefully because it can increase coupling.

### Example

```cpp
class A {
    friend class B;

private:
    int value = 0;
};
```

> [!note]- Technical notes
> Friendship is not automatically reciprocal, inherited, or transitive.

---

## 10. What is a friend function?

### Spoken answer

A friend function is a function that is granted access to the private and protected members of a class without being a member of that class.

A typical use case is operator overloading, where a non-member function needs access to the internal state of an object.

Like friend classes, friend functions should be used carefully to avoid unnecessary coupling.

### Example

```cpp
class Counter {
    friend bool operator==(const Counter& a, const Counter& b);

private:
    int value = 0;
};

bool operator==(const Counter& a, const Counter& b) {
    return a.value == b.value;
}
```

---

## 11. What are the two main types of polymorphism?

### Spoken answer

There are two main types of polymorphism commonly discussed in C++: compile-time polymorphism and runtime polymorphism.

**Compile-time polymorphism**, also known as static polymorphism, means the appropriate behavior is determined at compile time. Examples include function overloading, operator overloading, and templates.

**Runtime polymorphism**, also known as dynamic polymorphism, means the appropriate behavior is selected at runtime based on the actual type of the object. It is typically achieved through inheritance and virtual functions.

> [!note]- Embedded perspective
> Static polymorphism can avoid virtual dispatch overhead and enable inlining, but template instantiations may increase code size. Dynamic polymorphism supports runtime substitution and flexible interfaces. The choice depends on the system's requirements.

---

## 12. How does the compiler know whether a pure virtual function has been overridden?

### Spoken answer

A pure virtual function defines a requirement that must be satisfied before a derived class can be instantiated.

During compilation, the compiler analyzes the inheritance hierarchy and checks whether every pure virtual function has a non-pure final overrider.

If any pure virtual function remains pure in the derived class, that class is still abstract. The compiler allows us to define abstract classes, but it reports an error if we try to create an object of one.

This is a compile-time validation mechanism, whereas the v-table is a typical implementation mechanism for runtime virtual dispatch.

### Example

```cpp
class Interface {
public:
    virtual void execute() = 0;
    virtual ~Interface() = default;
};

class Concrete : public Interface {
public:
    void execute() override {}
};
```

> [!note]- Technical notes
> - A derived class can inherit an implementation from an intermediate base class.
> - It does not necessarily need to declare its own override.
> - A pure virtual function may have an out-of-class definition, but it remains pure.
> - The compiler determines abstractness using language rules, not by inspecting a runtime v-table.

---

## 13. What are static data members and static member functions?

### Spoken answer

In a C++ class, the `static` keyword makes a member associated with the class rather than with an individual object.

A **static data member** is shared among all instances of the class. It exists independently of individual objects and is not part of their individual memory layouts.

A **static member function** can be called directly through the class name without creating an object. Since it doesn't have a `this` pointer, it cannot directly access non-static members without an object.

Traditionally, static data members are declared inside the class and defined outside the class in a source file. Since C++17, we can also define them directly inside the class using `inline static`.

### Example

```cpp
class Device {
public:
    inline static int count = 0; // C++17

    static int getCount() {
        return count;
    }
};

int count = Device::getCount();
```

> [!note]- Technical notes
> Traditional definition:
> ```cpp
> // Device.hpp
> class Device {
> public:
>     static int count;
> };
>
> // Device.cpp
> int Device::count = 0;
> ```
> - A non-inline static data member that requires a definition is normally defined in one translation unit.
> - `extern` is not needed for the in-class declaration of a static data member.
> - Static member functions can be defined inside or outside the class.
> - Shared mutable static state may require synchronization in concurrent systems.

---

## 14. When should we use multiple inheritance?

### Spoken answer

Multiple inheritance allows a class to inherit from more than one base class.

Technically, it's a useful feature. However, from a software architecture perspective, I generally prefer composition over multiple implementation inheritance because it reduces coupling and makes the system easier to test and maintain.

Instead of designing a class to be many different things, I usually prefer designing it to contain or use different components.

That being said, I wouldn't completely avoid multiple inheritance. For example, implementing multiple abstract interfaces can be a clean and reasonable design.

### Example — Composition over inheritance

```cpp
// Multiple implementation inheritance
class StudentAthlete : public Student, public Athlete {};

// Composition alternative
class Student {
private:
    AthleteRole athleteRole;
};
```

> [!note]- Design trade-offs
> Multiple implementation inheritance can introduce:
> - Increased coupling and ambiguous member resolution.
> - Diamond inheritance and duplicated base subobjects.
> - More complex construction, destruction and maintenance.
>
> Prefer composition when the relationship is **has-a** or **uses-a**. Use public inheritance when there is a meaningful, substitutable **is-a** relationship.

---

## 15. What is virtual inheritance?

### Spoken answer

Virtual inheritance is a C++ mechanism used to address the diamond problem in multiple inheritance.

Suppose two classes inherit from the same base class, and another class inherits from both of them.

Without virtual inheritance, the final derived object contains two separate subobjects of the common base class. This can introduce ambiguity and duplicate state.

Virtual inheritance ensures that the most-derived object contains only one shared virtual base subobject.

However, it may introduce additional memory and runtime overhead, depending on the implementation. In embedded systems, I would only use it when the design genuinely requires it.

### Diagram

```mermaid
graph TD
    A[Common base A] --> B[Derived B]
    A --> C[Derived C]
    B --> D[Most-derived D]
    C --> D
```

### Example

```cpp
class A {};
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};
```

> [!note]- Technical notes
> - Without virtual inheritance on either path: two `A` base subobjects.
> - With both paths using virtual inheritance: one shared `A` virtual base subobject.
> - The most-derived class is responsible for initializing virtual base classes.
> - Virtual inheritance does not eliminate every possible member-name ambiguity.

---

## 16. Can we overload a destructor?

### Spoken answer

No, not in the traditional sense. A destructor doesn't accept any parameters and doesn't have a return type. It is automatically invoked during object destruction.

If different cleanup behaviors are required, we can implement them using internal state, separate cleanup functions, or resource-management objects.

Normally, I would prefer RAII to manage cleanup automatically.

> [!note]- C++20 nuance
> Since C++20, class templates can have multiple constrained prospective destructors. Overload resolution selects the destructor for a specialization. This is different from conventional parameter-based overloading.

---

## 17. What is the difference between shallow copy and deep copy?

### Spoken answer

The main difference is how the underlying resources are handled during copying.

A **shallow copy** copies member values without duplicating the underlying resources they refer to. For example, if an object contains a raw pointer, a shallow copy copies the pointer address rather than the memory it points to. As a result, both objects may refer to the same resource.

A **deep copy** creates an independent copy of the underlying resource, allowing each object to manage its own resource independently.

In embedded systems, resources aren't limited to dynamically allocated memory. They can also include file handles, network sockets, mutexes, or hardware peripherals such as SPI and UART.

Not every resource can or should be copied. A class that owns a hardware peripheral may need to be non-copyable or support ownership transfer through move semantics.

From my perspective, the fundamental consideration is **resource ownership and lifetime management**. That's why I prefer RAII and the Rule of Zero whenever possible.

### Diagram

```mermaid
graph LR
    subgraph S[Shallow copy]
        A[Object A] --> R[Shared resource]
        B[Object B] --> R
    end
    subgraph D[Deep copy]
        C[Object A] --> R1[Resource 1]
        E[Object B] --> R2[Resource 2]
    end
```

> [!note]- Technical notes
> - A shallow copy is not inherently incorrect; shared or non-owning references can be intentional.
> - Copying an owning raw pointer without handling ownership can cause double deletion or dangling pointers.
> - `std::vector` provides value-like copying of its elements; `std::shared_ptr` shares ownership; `std::unique_ptr` is movable but not copyable.
> - Mutexes and hardware resources often require non-copyable wrappers.
> - Rule of Zero: delegate resource management to appropriate member types instead of writing special member functions manually.

---

## 18. What is the difference between struct, class, and union?

### Spoken answer

All three keywords are used to define user-defined types in C++, but they have different characteristics and typical design purposes.

**Struct:** Technically, a struct is almost identical to a class. The main language-level difference is that its default member access and inheritance access are public. From a design perspective, I typically use structs to represent passive data, configuration parameters, or data transfer objects. Conceptually, I see a struct as a collection of related data.

**Class:** A class has private member access and private inheritance by default. I typically use classes to represent entities that encapsulate state, behavior, and responsibilities. Conceptually, I see a class as a self-contained entity with its own state and behavior.

**Union:** A union allows different members to share the same memory region. Its size is sufficient to accommodate its largest member, including alignment and padding. Normally, only one member is active at a time. In embedded systems, unions can be useful for memory-efficient data representation, but we need to be careful about active member lifetime and undefined behavior.

### Example

```cpp
#include <cstdint>

struct UartConfig {
    uint32_t baudRate;
    uint8_t dataBits;
    uint8_t stopBits;
};

class UartDriver {
public:
    void initialize();
    void transmit();

private:
    UartConfig config;
};

union Payload {
    uint32_t raw;
    uint8_t bytes[4];
};
```

### Quick comparison

| Aspect | Struct | Class | Union |
| --- | --- | --- | --- |
| Default member access | Public | Private | Public |
| Default inheritance access | Public | Private | No inheritance |
| Memory | Non-static members and base subobjects, with possible padding | Same principles as struct | Members share storage |
| Typical design intent | Related data | Encapsulated state and behavior | Alternative representations |
| Virtual functions | Supported | Supported | Not supported |

> [!note]- Technical notes
> - Struct and class have the same capabilities apart from default access rules. The distinction between passive data and encapsulated behavior is a design convention.
> - A class or struct may contain virtual pointers depending on its implementation and inheritance hierarchy.
> - Object size is not necessarily the simple sum of member sizes due to alignment, padding, base subobjects, and other layout optimizations.
> - Do not assume reading an inactive union member is portable C++ type punning. Prefer suitable alternatives such as `std::memcpy` or `std::bit_cast` (C++20) when appropriate.
> - For a type-safe discriminated union, consider `std::variant` when supported and suitable for the target.

---

## Useful Interview Expressions

| English | Vietnamese meaning |
| --- | --- |
| From a technical perspective... | Xét về mặt kỹ thuật... |
| From a design perspective... | Xét về góc độ thiết kế... |
| Under the hood... | Về cơ chế hoạt động bên dưới... |
| The fundamental difference is... | Sự khác biệt về bản chất là... |
| The main responsibility is... | Trách nhiệm chính là... |
| Under typical compiler implementations... | Theo cách hiện thực thông thường của compiler... |
| A typical use case would be... | Một trường hợp sử dụng điển hình là... |
| In practice, I generally prefer... | Trong thực tế, tôi thường ưu tiên... |
| However, there is a trade-off. | Tuy nhiên, có sự đánh đổi. |
| It depends on the ownership model. | Điều đó phụ thuộc vào mô hình sở hữu tài nguyên. |
| This introduces unnecessary complexity. | Điều này gây ra sự phức tạp không cần thiết. |
| Unless the design genuinely requires it. | Trừ khi thiết kế thực sự cần đến nó. |
| In the context of embedded systems... | Trong bối cảnh hệ thống nhúng... |
| The key consideration here is... | Yếu tố quan trọng cần cân nhắc là... |
| That being said... | Tuy nhiên, nói vậy không có nghĩa là... |

---

## Interview Answer Framework

> [!tip] Four levels of an engineering answer
> 1. **Definition:** What is it?
> 2. **Mechanism:** How does it work under the hood?
> 3. **Design perspective:** Why and when should we use it?
> 4. **Engineering judgment:** What would I choose in a real project, and why?

Start with levels 1 and 2. Expand into levels 3 and 4 when the interviewer asks for practical applications or trade-offs.

### Self-review checklist

- [ ] I can explain the concept without reading the note.
- [ ] I can describe how it works at compiler, memory, or runtime level where relevant.
- [ ] I can distinguish C++ language guarantees from implementation details.
- [ ] I can give a practical embedded example.
- [ ] I can explain the design trade-offs without making absolute claims.

