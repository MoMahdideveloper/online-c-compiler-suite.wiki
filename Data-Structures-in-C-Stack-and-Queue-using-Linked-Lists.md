# Data Structures in C: Stack and Queue Implementation Using Linked Lists

Implementing fundamental **data structures in C**, specifically **stack using linked list** and **queue using linked list**, represents the quintessential bridge between theoretical computer science and low-level memory engineering. Unlike fixed-size array buffers, dynamic linked list nodes allocate heap memory on demand, eliminating capacity overflows while maintaining strict $O(1)$ time complexity for insertions and deletions.

Compile, simulate, and debug dynamic data structures interactively in your browser with [Online C Compiler](https://onlineccompiler.com/).

---

## 🌐 Interactive Cloud Compilers & Regional Portals
- **Core Cloud Compiler**: [Online C Compiler (onlineccompiler.com)](https://onlineccompiler.com/)
- **Spanish Compiler**: [Compilador C en Línea](https://onlineccompiler.com/es/compilador-c-en-linea)
- **Portuguese Compiler**: [Compilador C Online](https://onlineccompiler.com/pt/compilador-c-online)
- **German Compiler**: [Online C-Compiler](https://onlineccompiler.com/de/online-c-compiler)
- **French Compiler**: [Compilateur C en Ligne](https://onlineccompiler.com/fr/compilateur-c-en-ligne)
- **Memory Visualizer**: [C Memory Visualizer (GitHub Pages)](https://momahdideveloper.github.io/c-memory-visualizer/)

---

## 1. LIFO Stack Architecture Using Linked Lists

A **Stack** operates on the Last-In, First-Out (LIFO) principle. When implemented with a singly linked list, the `top` pointer always references the head node:
- **Push ($O(1)$)**: Allocate a new `Node`, set its `next` pointer to the current `top`, and update `top` to the new node.
- **Pop ($O(1)$)**: Check for underflow (`top == NULL`), capture `top->data`, advance `top` to `top->next`, and `free()` the popped node.

```text
       Push 40                     Top
          |                         |
          v                         v
   [ Node: 40 | next ] ----> [ Node: 30 | next ] ----> [ Node: 20 | next ] ----> NULL
```

---

## 2. FIFO Queue Architecture Using Linked Lists

A **Queue** follows the First-In, First-Out (FIFO) discipline. Efficient linked list implementation maintains dual pointers: `front` (head) and `rear` (tail):
- **Enqueue ($O(1)$)**: Allocate a new `Node`. If the queue is empty, set both `front` and `rear` to the new node. Otherwise, link `rear->next = new_node` and update `rear = new_node`.
- **Dequeue ($O(1)$)**: Check for underflow (`front == NULL`), save the head value, advance `front = front->next`, and `free()` the old head. If `front` becomes `NULL`, reset `rear = NULL`.

```text
    Front (Dequeue)                                           Rear (Enqueue)
          |                                                         |
          v                                                         v
   [ Node: 10 | next ] ----> [ Node: 20 | next ] ----> [ Node: 30 | next ] ----> NULL
```

---

## 3. Dynamic Heap Allocation & Memory Safety

In dynamic data structures, every `malloc()` must be paired with an eventual `free()`. Failure to traverse and deallocate remaining nodes during teardown causes persistent memory leaks.

On [Online C Compiler (onlineccompiler.com)](https://onlineccompiler.com/), students and software engineers can execute linked list operations with real-time heap diagnostics, inspecting node pointer addresses and memory reclamation without local toolchain installation.

---

## 4. Companion Diagnostics & Visualizers
- **Interactive Memory Visualizer**: [momahdideveloper.github.io/c-memory-visualizer/](https://momahdideveloper.github.io/c-memory-visualizer/)
- **Open Source Suite**: [GitHub - MoMahdideveloper/online-c-compiler-suite](https://github.com/MoMahdideveloper/online-c-compiler-suite)
