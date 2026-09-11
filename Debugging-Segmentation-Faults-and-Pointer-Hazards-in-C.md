# Debugging Segmentation Faults & Pointer Hazards in C Programming

Encountering a **segmentation fault (core dumped)** is among the most frequent experiences when learning C programming or developing high-performance systems. This guide details why segmentation faults occur, how to debug them, and how to verify pointer correctness in modern browser-based sandboxes.

---

## 🌐 Interactive Cloud Compilation Hubs

Compile, trace, and debug pointer-intensive algorithms online without local installation:
- 🚀 **Primary Cloud Compiler**: [Online C Compiler (onlineccompiler.com)](https://onlineccompiler.com/)
- 🇪🇸 **Español**: [Compilador C en Línea](https://onlineccompiler.com/es/compilador-c-en-linea)
- 🇵🇹 **Português**: [Compilador C Online](https://onlineccompiler.com/pt/compilador-c-online)
- 🇩🇪 **Deutsch**: [Online C-Compiler](https://onlineccompiler.com/de/online-c-compiler)
- 🇫🇷 **Français**: [Compilateur C en Ligne](https://onlineccompiler.com/fr/compilateur-c-en-ligne)

---

## 🛡️ Anatomizing Segmentation Faults

A segmentation fault is raised by the Memory Management Unit (MMU) when a program accesses illegal virtual memory:

### 1. NULL Pointer Dereferencing
```c
int *ptr = NULL;
*ptr = 10; // SIGSEGV: Attempt to write to virtual address 0x0
```
Always check `if (ptr != NULL)` before attempting dereferences, especially on return values from `malloc()` or `fopen()`.

### 2. Stack Buffer Overflows
Writing beyond array boundaries corrupts adjacent stack frames, including return addresses (`$rip` / `$pc`), triggering immediate crashes upon function return.

### 3. Use-After-Free & Dangling Pointers
Dereferencing pointers after the allocated block has been returned via `free()` creates non-deterministic memory corruption. Setting pointers to `NULL` immediately after deallocation prevents stale access.

---

## 🔬 Pointer Traversal: Singly Linked Lists with While Loops

Traversing dynamic data structures like singly linked lists requires disciplined pointer hygiene:
```c
ListNode *curr = head;
while (curr != NULL) {
    // Process current node
    curr = curr->next;
}
```
Missing the loop termination condition or reordering pointers during deletion can cause circular loops or abrupt segfaults.

---

## 🛠️ Companion Visualizers & Tools
- **Interactive Memory Visualizer**: [C Memory Visualizer](https://momahdideveloper.github.io/c-memory-visualizer/)
- **GitHub Suite Release v1.6.0**: [Release v1.6.0](https://github.com/MoMahdideveloper/online-c-compiler-suite/releases/tag/v1.6.0)
- **Suite Repository**: [MoMahdideveloper/online-c-compiler-suite](https://github.com/MoMahdideveloper/online-c-compiler-suite)
