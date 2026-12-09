---
title: "Concurrency and Inter-Process Communication"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# Concurrency and Inter-Process Communication

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is the difference between a mutex and a semaphore?

**Spoken answer**

A mutex protects a shared resource by allowing only one owner at a time. A semaphore manages a number of available permits or signals that an event has happened. A counting semaphore can allow several tasks to access a limited pool of resources. The key difference is ownership: a mutex is normally released by its owner, while a semaphore can be signaled by another task.

| Aspect    | Mutex               | Semaphore                         |
| --------- | ------------------- | --------------------------------- |
| Purpose   | Mutual exclusion    | Resource counting or signaling    |
| Ownership | Yes                 | Not normally                      |
| Capacity  | One owner           | One or more permits               |
| Example   | Protect shared data | Signal event or limit connections |

```cpp
std::mutex mutex;
void update() {
    std::lock_guard<std::mutex> lock(mutex);
    // Protected operation.
}
// C++20:
std::counting_semaphore<5> slots(5);
```

> [!note]- Technical notes
> A semaphore acquire waits if no permit is available, then consumes one. Release adds a permit. A binary semaphore is not automatically equivalent to a mutex. RTOS mutexes may support priority inheritance; ISR-safe semaphore APIs depend on the RTOS. Use RAII to avoid forgetting unlock on C++ scope exit.

## 2. What happens if two threads write to the same global variable?

**Spoken answer**

If two threads access the same memory location at the same time, at least one access is a write, and there is no proper synchronization, we can have a data race. 
In C++, a data race on ordinary memory causes undefined behavior. I use a mutex for shared state with several related fields, or an atomic variable for a suitable simple operation.

> [!note]- Technical notes
> The formal test involves conflicting accesses not ordered by happens-before, with at least one non-atomic access. Volatile is not synchronization. A logical race condition can exist even when individual accesses are atomic. [[03_CPP_Variables_and_Keywords]] covers volatile.

## 3. What is shared memory?

**Spoken answer**

Shared memory allows different processes to access the same memory region. 
It is useful for large data transfers because both processes can work with the same data without copying every message. 
However, we must agree on the data format, ownership, and synchronization. 
Otherwise, one process may read incomplete or inconsistent data.

> [!note]- Technical notes
> On POSIX systems, `shm_open`, `ftruncate`, and `mmap` are commonly used. 
> Processes may map the same region at different virtual addresses, so raw pointers inside a shared region are often unsuitable. 
> Use process-shared synchronization primitives where required. Shared memory setup still involves kernel operations; it is not always the fastest option for small messages.

```cpp
// Illustrative POSIX setup; production code must check every error.
int fd = shm_open("/my_shm", O_CREAT | O_RDWR, 0600);
ftruncate(fd, sizeof(int));
void* p = mmap(nullptr, sizeof(int), PROT_READ | PROT_WRITE,
               MAP_SHARED, fd, 0);
// Synchronize access before exchanging data with another process.
munmap(p, sizeof(int));
close(fd);
// The designated owner unlinks the name when no longer needed.
shm_unlink("/my_shm");
```

## 4. What are the main IPC mechanisms?

**Spoken answer**

IPC stands for Inter-Process Communication, which refers to the mechanisms that allow processes to exchange data and coordinate with each other. The two main approaches are shared memory and message passing.**

Shared memory allows multiple processes to access the same memory region, making it very efficient for transferring large amounts of data because there's no need to copy the data multiple times. However, it requires synchronization mechanisms such as mutexes or semaphores

Message passing involves sending data between processes using mechanisms like pipes, sockets, message queues, or Binder on Android. It's generally easier to manage because the communication boundaries are clearer, although it can introduce some overhead due to data copying.

| IPC | Suitable use |
|---|---|
| Shared memory | Large buffers or high-rate data |
| Pipe | Byte-stream communication |
| Unix domain socket | Local client-server communication |
| Network socket | Communication across machines or locally |
| Message queue | Discrete messages, buffered exchange |
| Binder | Android service calls and IPC |

> [!note]- Technical notes
> Shared memory usually needs separate synchronization: process-shared mutexes, semaphores or carefully designed atomics/spinlocks. Spinlocks are useful only for suitable short critical sections and scheduling conditions. gRPC is a higher-level RPC framework, not a kernel IPC primitive.

## 5. What is the difference between synchronous and asynchronous communication?

**Spoken answer**

The main difference is that synchronous communication blocks the caller until the operation is finished and a result is available. The caller basically waits before doing anything else.

With asynchronous communication, the caller starts the operation and can continue doing other work without waiting. The result is delivered later, typically through a callback, event, future, or another notification mechanism.

Asynchronous communication can improve responsiveness and overall system performance, especially for I/O operations. However, it also introduces additional complexity because we need to handle completion, error handling, and timeouts properly.

> [!note]- Technical notes
> Blocking/non-blocking describes whether a call waits; synchronous/asynchronous describes completion semantics, so these terms are not always interchangeable. Even an asynchronous send may block when a buffer is full, depending on the API. Direct communication names a peer; indirect communication uses a queue, port, or broker. Buffer ownership and capacity may be managed by the OS, library, or application.

## Quick recall

- Mutex or semaphore for a shared data structure? Usually a mutex.
- Semaphore for a pool of five resources? Counting semaphore with five permits.
- Does shared memory remove all kernel overhead? No.
- How do you choose IPC? Data size, latency, isolation, complexity, and failure handling.
