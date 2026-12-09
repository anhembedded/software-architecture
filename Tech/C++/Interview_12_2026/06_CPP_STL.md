---
title: "C++ STL and Containers"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# C++ STL and Containers

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is the STL?

**Spoken answer**

STL is a collection of reusable data structures and algorithms provided by C++.

Instead of implementing things like dynamic arrays, linked lists, sorting, or searching from scratch, I can use STL components such as `vector`, `list`, `map`, and standard algorithms like `sort` or `find`.

One of the key ideas behind STL is that algorithms work with many different containers through iterators, which provide a common way to access elements.

Using STL helps me write less code, reduce bugs, and improve maintainability.

> [!note]- Technical notes
> Function objects and allocators are also important STL concepts. Numeric algorithms such as `accumulate` are provided in `<numeric>`. The C++ standard library is broader than the STL.

## 2. What are the main container categories?

**Spoken answer**

There are different types of containers in C++. 
Sequence containers store data in order, 
while ordered associative containers organize elements based on keys, and unordered containers use hashing for faster access. 
Container adaptors, such as stacks and queues, provide a more restricted interface for specific use cases. When choosing a container, I usually consider how the data will be accessed, memory efficiency, and performance requirements, especially the time complexity of operations.

| Category | Containers | Main characteristic |
|---|---|---|
| Sequence | `array`, `vector`, `deque`, `list`, `forward_list` | Sequence of elements |
| Ordered associative | `set`, `map`, `multiset`, `multimap` | Ordered keys; duplicates in multi variants |
| Unordered | `unordered_set`, `unordered_map`, `unordered_multiset`, `unordered_multimap` | Hash-based lookup |
| Adaptors | `stack`, `queue`, `priority_queue` | LIFO, FIFO, priority-based access |

> [!note]- Technical notes
> Ordered lookup is generally logarithmic; unordered lookup is average constant time but can be linear in the worst case. Adaptors do not expose iterators. `priority_queue` exposes the highest-priority element, not the whole sorted sequence.

## 3. What is the difference between an array and a vector?

**Spoken answer**

An array has a fixed number of elements, while a vector can grow or shrink at runtime. 
Both provide contiguous storage and constant-time indexed access. 
A vector manages its storage automatically, but growing it may require a new allocation and moving elements. 
For a fixed-size embedded buffer, I prefer `std::array`. If the size needs to change, `std::vector` is often a good choice.

| Aspect | `std::array` | `std::vector` |
|---|---|---|
| Size | Fixed | Resizable |
| Element storage | Within the array object | Allocator-managed |
| Index access | O(1) | O(1) |
| Append | No | Amortized O(1) |
| Reallocation | No | Possible |

> [!note]- Technical notes
> Built-in arrays differ from `std::array` and can decay to pointers in many contexts. 
> An array can live in static, automatic, or dynamic storage. 
> Vector access is not inherently slower. `reserve` can reduce reallocations, and `.at()` performs bounds checking; `operator[]` does not normally check bounds. Reallocation invalidates pointers, references, and iterators into the vector.

## 4. Why use a vector instead of an array?

**Spoken answer**

I use a vector when the number of elements is not known in advance or changes over time. 
It handles memory management and provides convenient operations such as push, insert, and erase. But when the size is fixed and memory must be predictable, an array may be a better option.

## 5. What is the difference between an array, a vector, and a list?

**Spoken answer**

Arrays and vectors store their elements next to each other in memory, so they support fast indexed access and usually have good cache locality. 
A list stores elements in separate linked nodes. It supports constant-time insertion and removal when the position is already known, but finding that position may take linear time. In practice, I usually start with a vector unless I have a specific reason to use a list.

> [!note]- Technical notes
> `std::list` is normally doubly linked; `std::forward_list` is singly linked. Node allocation, pointer overhead and poor locality can outweigh theoretical insertion advantages. `deque` supports random access and efficient operations at both ends, but its storage is not generally contiguous.

## 6. Why do we use iterators?

**Spoken answer**

Iterators provide a common way to visit elements without depending on how a container stores them. 
This allows the same algorithm to work with different containers, as long as the iterator supports the required operations.

> [!note]- Technical notes
> Iterator categories include input, output, forward, bidirectional, random access and contiguous (C++20). `std::sort` requires random-access iterators; use `list.sort()` for a list. A set already maintains key order and its iterators do not allow modification of keys.

## 7. What STL algorithms do you commonly use?

**Spoken answer**

I often use `find` and `find_if` for searching, `sort` for ordering, and `count_if` for counting elements that meet a condition. 
I also use `accumulate` for combining values. Using standard algorithms makes the intention clearer and reduces the amount of custom code I need to maintain.

| Purpose          | Algorithms                                                     |
| ---------------- | -------------------------------------------------------------- |
| Search           | `find`, `find_if`, `binary_search`                             |
| Sort             | `sort`, `stable_sort`, `partial_sort`                          |
| Count            | `count`, `count_if`                                            |
| Remove / replace | `remove`, `remove_if`, `replace`, `erase` (container-specific) |
| Numeric          | `accumulate`, `inner_product`, `adjacent_difference`           |
| Min / max        | `min_element`, `max_element`                                   |

> [!note]- Technical notes
> `stable_sort` preserves the relative order of equivalent elements. `partial_sort` sorts the selected prefix with the smallest elements under the comparator. Standard algorithms have documented requirements and complexity, but performance still depends on the workload.

## 8. What is the difference between `find` and `binary_search`?

**Spoken answer**

`find` checks elements one by one, so it works with unsorted data. 
`binary_search` uses the ordering of the range to reduce the number of comparisons. 
It is useful for sorted data when I only need to know whether a value exists.

> [!note]- Technical notes
> `find` returns an iterator; `binary_search` returns a bool. `lower_bound` can locate the position. Binary search has logarithmic comparisons on a sorted range, but iterator movement can be linear without random-access iterators.

## 9. Why does `std::remove` not change the container size?

**Spoken answer**

`std::remove` works on a range, not on the container itself. It moves the elements we want to keep toward the beginning and returns the new logical end. To actually shrink a vector, we call its erase function afterward.

```cpp
values.erase(std::remove(values.begin(), values.end(), 0), values.end());
// C++20 alternative:
std::erase(values, 0);
```

> [!warning]- Interview trap
> The tail is not guaranteed to contain exactly the removed values. `std::erase` is available for specific containers, not every container. Associative containers have their own erase operations.

## Quick recall

- Fixed-size contiguous buffer? `std::array`.
- General-purpose resizable sequence? `std::vector`.
- Ordered key lookup? `std::map` or `std::set`.
- Is a list always faster for insertion? No; finding position and memory behavior matter.
