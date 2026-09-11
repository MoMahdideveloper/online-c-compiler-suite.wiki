# Pointers in C: Pointer Arithmetic, Memory Addressing & Safety Architecture

Pointers represent the foundational abstraction in C for addressing memory directly, constructing dynamic data structures, interacting with hardware memory-mapped registers, and enabling zero-copy high-performance system execution.

Compile, inspect, and visualize pointer memory diagrams in real-time at:
- **Core Compiler**: [Online C Compiler & Debugger](https://onlineccompiler.com/)
- **Spanish Portal**: [Compilador C Online](https://onlineccompiler.com/es/)
- **Portuguese Portal**: [Compilador C Online](https://onlineccompiler.com/pt/)
- **German Portal**: [Online C Compiler](https://onlineccompiler.com/de/)
- **French Portal**: [Compilateur C en Ligne](https://onlineccompiler.com/fr/)

---

## 1. Fundamentals of Pointers in C

A pointer variable holds the memory address of another variable or dynamically allocated block in virtual memory. On 64-bit systems, pointers are 8 bytes wide (`uintptr_t`), whereas in 32-bit WebAssembly linear memory (`wasm32`), pointers are 4 bytes wide.

### Declaration and Dereferencing
```c
int val = 100;
int *ptr = &val; // Address-of operator (&) captures memory address
*ptr = 250;      // Dereference operator (*) mutates underlying value
```

---

## 2. Pointer Arithmetic Invariants

Pointer arithmetic operations (`+`, `-`, `++`, `--`) automatically scale by the size of the underlying data type (`sizeof(*p)`):

$$\text{Address}(\text{ptr} + k) = \text{ptr} + (k \times \text{sizeof}(* \text{ptr}))$$

```c
double data[4] = {1.1, 2.2, 3.3, 4.4};
double *p = data;
p += 2; // Advances by 2 * 8 = 16 bytes in memory, pointing to data[2]
```

### Pointer Subtraction
Subtracting two pointers that reference elements of the same contiguous array evaluates to the distance in elements between them, represented as type `ptrdiff_t` (defined in `<stddef.h>`).

---

## 3. Pointers and Arrays: Equivalence and Differences

While array identifiers decay into pointers when passed to functions, they possess distinct characteristics:
1. **Memory Allocation**: An array `int a[10]` allocates contiguous memory for 10 integers; a pointer `int *p` allocates only enough memory to store an address.
2. **Mutability**: An array identifier is a non-modifiable lvalue; a pointer can be reassigned.

---

## 4. Multi-Level Indirection: Double Pointers (`**`)

Double pointers are used extensively for:
- Mutating pointers within function arguments (e.g., dynamically reallocating head nodes of linked lists).
- Multi-dimensional dynamic matrices (`int **matrix`).
- Handling command-line arguments (`char *argv[]` or `char **argv`).

```c
void allocate_buffer(int **buf_ptr, size_t count) {
    *buf_ptr = (int *)malloc(count * sizeof(int));
}
```

---

## 5. Function Pointers and Jump Tables

Function pointers store addresses of executable machine code, enabling polymorphic dispatch:

```c
typedef int (*ArithmeticFunc)(int, int);

int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

ArithmeticFunc ops[2] = { add, mul };
int res = ops[1](5, 4); // Calls mul(5, 4) -> 20
```

---

## 6. Real-Time Memory Visualizer Integration

Using the in-browser visualizer on [onlineccompiler.com](https://onlineccompiler.com/), students and software engineers can trace:
- Stack frame pointer addresses and offsets.
- Heap block boundaries and alignment padding.
- Null pointer dereference traps before runtime crashes.
