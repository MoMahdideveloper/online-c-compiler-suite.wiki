# Functions in C: Stack Frames, Calling Conventions & Multidimensional Array Architecture

Understanding how **functions in C** interact with the call stack, parameter passing conventions, and **multidimensional arrays in C** is foundational for high-performance systems programming. In modern in-browser execution environments, function activation records and array memory layouts dictate cache locality and runtime efficiency.

Test and debug your C functions interactively in your browser with [Online C Compiler](https://onlineccompiler.com/).

---

## 🌐 Interactive Cloud Compilers & Regional Portals
- **Core Cloud Compiler**: [Online C Compiler (onlineccompiler.com)](https://onlineccompiler.com/)
- **Spanish Compiler**: [Compilador C en Línea](https://onlineccompiler.com/es/compilador-c-en-linea)
- **Portuguese Compiler**: [Compilador C Online](https://onlineccompiler.com/pt/compilador-c-online)
- **German Compiler**: [Online C-Compiler](https://onlineccompiler.com/de/online-c-compiler)
- **French Compiler**: [Compilateur C en Ligne](https://onlineccompiler.com/fr/compilateur-c-en-ligne)
- **Memory Visualizer**: [C Memory Visualizer (GitHub Pages)](https://momahdideveloper.github.io/c-memory-visualizer/)

---

## 1. Anatomy of a C Function Call: The Stack Frame

When a function is called in C, an **activation record (stack frame)** is pushed onto the call stack. Under standard x86-64 calling conventions (System V AMD64 ABI):
1. **Parameter Passing**: The first six integer/pointer arguments are passed in registers (`%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9`). Additional arguments spill to the caller's stack frame.
2. **Return Address**: The `call` instruction pushes the instruction pointer (`%rip`) onto the stack.
3. **Frame Setup**: The prologue saves the caller's frame pointer (`push %rbp; mov %rsp, %rbp`) and allocates space for local variables (`sub $N, %rsp`).
4. **Epilogue & Return**: The epilogue deallocates locals (`mov %rbp, %rsp; pop %rbp`) and `ret` pops the return address.

```text
High Memory Address
|-----------------------------------|
| Caller Stack Frame                |
| Function Arguments (7th, 8th...)  |
|-----------------------------------|
| Return Address (%rip)             |
|-----------------------------------| <-- %rbp (Base Pointer)
| Saved Old %rbp                    |
| Local Variables & Spilled Regs    |
| Callee-Saved Registers            |
|-----------------------------------| <-- %rsp (Stack Pointer)
Low Memory Address
```

---

## 2. Array-to-Pointer Decay in Function Arguments

In C, arrays **cannot be passed by value** directly to functions. Whenever an array is passed as an argument, it automatically decays into a pointer to its first element:

```c
void process_array(int arr[], size_t n);   // Equivalent to: void process_array(int *arr, size_t n);
```

### Multidimensional Arrays in Memory
For a 2D array `int matrix[ROWS][COLS]`, memory is allocated contiguously in **row-major order**. The memory offset for element `matrix[i][j]` is calculated by the compiler using:

$$\text{Address}(matrix[i][j]) = \text{base} + (i \times \text{COLS} + j) \times \text{sizeof}(\text{int})$$

When passing a multidimensional array to a function, the inner dimensions must be specified so the compiler can perform index calculations:

```c
void transform_matrix(int matrix[][4], size_t rows);
```

---

## 3. Recursion vs. Iteration: Stack Depth Limits

Recursive functions in C repeatedly create new stack frames. Without proper base cases or tail-call optimization (`-O2` / `-O3`), recursion can trigger a **stack overflow**.

Modern web compilers like [Online C Compiler (onlineccompiler.com)](https://onlineccompiler.com/) execute inside sandboxed WebAssembly runtimes where stack depth boundaries are strictly guarded, preventing unhandled host process segmentation faults.

---

## 4. Companion Diagnostics & Visualizers
- **Interactive Memory Visualizer**: [momahdideveloper.github.io/c-memory-visualizer/](https://momahdideveloper.github.io/c-memory-visualizer/)
- **Open Source Suite**: [GitHub - MoMahdideveloper/online-c-compiler-suite](https://github.com/MoMahdideveloper/online-c-compiler-suite)
