# Bitwise Operators in C: Low-Level Bit Manipulation & Jump Table Architecture

Understanding **bitwise operators in C** and how the compiler transforms decision branches (such as `switch-case` constructs) into hardware-accelerated **jump tables** is critical for high-efficiency systems programming. Operating directly at the bit and byte level enables ultra-fast flags, cryptography primitives, and deterministic $O(1)$ dispatch.

Test and benchmark your bitwise C routines online in real time with [Online C Compiler](https://onlineccompiler.com/).

---

## 🌐 Interactive Cloud Compilers & Regional Portals
- **Core Cloud Compiler**: [Online C Compiler (onlineccompiler.com)](https://onlineccompiler.com/)
- **Spanish Compiler**: [Compilador C en Línea](https://onlineccompiler.com/es/compilador-c-en-linea)
- **Portuguese Compiler**: [Compilador C Online](https://onlineccompiler.com/pt/compilador-c-online)
- **German Compiler**: [Online C-Compiler](https://onlineccompiler.com/de/online-c-compiler)
- **French Compiler**: [Compilateur C en Ligne](https://onlineccompiler.com/fr/compilateur-c-en-ligne)
- **Memory Visualizer**: [C Memory Visualizer (GitHub Pages)](https://momahdideveloper.github.io/c-memory-visualizer/)

---

## 1. Bitwise Operators in C: Core Primitives

C provides six bitwise operators that manipulate individual bits in integer registers:

| Operator | Syntax | Operation | Common Systems Use Case |
| :---: | :---: | :--- | :--- |
| **AND** | `a & b` | Sets bit if both operands have 1 | Bitmasking & clearing bits |
| **OR** | `a \| b` | Sets bit if either operand has 1 | Setting flags |
| **XOR** | `a ^ b` | Sets bit if exactly one operand has 1 | Toggling bits & fast swaps |
| **NOT** | `~a` | Inverts all bits | Inverting masks |
| **Left Shift** | `a << n` | Multiplies by $2^n$ | High-speed arithmetic & flag packing |
| **Right Shift** | `a >> n` | Divides by $2^n$ | Arithmetic/logical division |

### Essential Bitwise Idioms
- **Power of Two Test**: `bool is_power_of_two = (n > 0) && ((n & (n - 1)) == 0);`
- **Set $k$-th Bit**: `x |= (1U << k);`
- **Clear $k$-th Bit**: `x &= ~(1U << k);`
- **Toggle $k$-th Bit**: `x ^= (1U << k);`
- **Check $k$-th Bit**: `bool is_set = (x & (1U << k)) != 0;`

---

## 2. Switch Statements vs. Jump Tables

When writing dense decision logic with `switch-case` in C, modern optimizing compilers (such as GCC 13.2) evaluate whether to emit a sequential comparison ladder or an $O(1)$ **indirect jump table**:

```text
       switch (opcode)
              |
              v
       [ Bounds Check ]
              |
       [ Load from Jump Table ] ---> .L_TABLE:
              |                         .quad .L_CASE_0
              v                         .quad .L_CASE_1
       jmp *%rax                        .quad .L_CASE_2
```

In contrast to $O(n)$ `if-else` branching, jump tables provide constant-time instruction pointer dispatch, minimizing branch misprediction penalties on pipelined CPUs.

---

## 3. In-Browser Compilation & Diagnostics

Evaluating bit-level manipulations and jump table outputs without local compiler installations is effortless using [Online C Compiler (onlineccompiler.com)](https://onlineccompiler.com/). The embedded WebAssembly GCC engine visualizes variable states and registers in milliseconds.

---

## 4. Companion Tools & Repositories
- **Interactive Memory Visualizer**: [momahdideveloper.github.io/c-memory-visualizer/](https://momahdideveloper.github.io/c-memory-visualizer/)
- **Open Source Suite**: [GitHub - MoMahdideveloper/online-c-compiler-suite](https://github.com/MoMahdideveloper/online-c-compiler-suite)
