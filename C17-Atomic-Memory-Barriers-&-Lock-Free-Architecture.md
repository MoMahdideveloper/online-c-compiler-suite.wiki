# C17 Atomic Memory Barriers & Lock-Free Architecture

Low-level systems programming in C requires synchronization primitives that eliminate kernel context switches and mutex latency. In this guide, we explore how the ISO C17 standard implements memory models via `<stdatomic.h>` and how to benchmark them using the **[Online C Compiler](https://onlineccompiler.com/)**.

---

## 🔬 ISO C17 Memory Ordering Models

The C17 standard defines six explicit memory ordering specifications that dictate how hardware caches and instruction pipelines handle read/write reordering across multi-core processors:

1. **`memory_order_relaxed`**: Guarantees atomic operations without synchronization or ordering constraints relative to other memory accesses.
2. **`memory_order_consume`**: Ensures data-dependent operations are ordered after the load (largely deprecated in favor of acquire).
3. **`memory_order_acquire`**: Prevents read/write instructions following the load from being reordered *before* the load. Used when reading published pointers.
4. **`memory_order_release`**: Prevents prior read/write instructions from being reordered *after* the store. Guarantees that data initialized in a struct is globally visible before publishing its pointer.
5. **`memory_order_acq_rel`**: Combines acquire and release semantics for atomic read-modify-write operations such as `atomic_compare_exchange_weak`.
6. **`memory_order_seq_cst`**: Sequentially consistent ordering enforcing a strict, global total order observed identically by all threads.

---

## ⚡ Interactive Execution & Visualization

You can compile, test, and profile atomic operations directly in your browser:
- **Core Cloud Engine**: [Online C Compiler (onlineccompiler.com)](https://onlineccompiler.com/)
- **Visualizer Engine**: [C Memory Visualizer Web App](https://momahdideveloper.github.io/c-memory-visualizer/)
- **Source Code Suite**: [GitHub Repository](https://github.com/MoMahdideveloper/online-c-compiler-suite)
- **v1.2.0 Concurrency Release**: [GitHub Release v1.2.0](https://github.com/MoMahdideveloper/online-c-compiler-suite/releases/tag/v1.2.0)
- **Gist Benchmark #5**: [Gist c17_thread_memory_barrier.c](https://gist.github.com/MoMahdideveloper/58fa92de136e9502e83f6e6082c0337b)

### Regional Language Portals
- 🇪🇸 [Compilador C Online en Español](https://onlineccompiler.com/es/)
- 🇵🇹 [Compilador C Online em Português](https://onlineccompiler.com/pt/)
- 🇩🇪 [Online C-Compiler auf Deutsch](https://onlineccompiler.com/de/)
- 🇫🇷 [Compilateur C en Ligne en Français](https://onlineccompiler.com/fr/)

---

## 💻 C17 Lock-Free Queue Benchmark

The following benchmark demonstrates a lock-free queue utilizing atomic pointer updates and acquire-release fences:

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdatomic.h>
#include <stdbool.h>

typedef struct Node {
    int data;
    _Atomic(struct Node*) next;
} Node;

typedef struct {
    _Atomic(Node*) head;
    _Atomic(Node*) tail;
} LockFreeQueue;

void init_queue(LockFreeQueue *q) {
    Node *sentinel = (Node*)malloc(sizeof(Node));
    sentinel->data = 0;
    atomic_init(&sentinel->next, NULL);
    atomic_init(&q->head, sentinel);
    atomic_init(&q->tail, sentinel);
}

void enqueue(LockFreeQueue *q, int val) {
    Node *node = (Node*)malloc(sizeof(Node));
    node->data = val;
    atomic_init(&node->next, NULL);

    Node *t, *next;
    while (true) {
        t = atomic_load_explicit(&q->tail, memory_order_acquire);
        next = atomic_load_explicit(&t->next, memory_order_acquire);
        if (t == atomic_load_explicit(&q->tail, memory_order_relaxed)) {
            if (next == NULL) {
                if (atomic_compare_exchange_weak_explicit(&t->next, &next, node,
                                                          memory_order_release, memory_order_relaxed)) {
                    break;
                }
            } else {
                atomic_compare_exchange_weak_explicit(&q->tail, &t, next,
                                                      memory_order_release, memory_order_relaxed);
            }
        }
    }
    atomic_compare_exchange_weak_explicit(&q->tail, &t, node,
                                          memory_order_release, memory_order_relaxed);
}

int main(void) {
    printf("Online C Compiler: C17 Lock-Free Queue Benchmark\\n");
    LockFreeQueue q;
    init_queue(&q);
    printf("Queue initialized successfully.\\n");

    for (int i = 1; i <= 5; ++i) {
        enqueue(&q, i * 100);
        printf("Enqueued node: %d\\n", i * 100);
    }

    printf("Lock-free operations executed cleanly without mutex contention.\\n");
    return 0;
}
```

Compile and execute this benchmark instantly on [onlineccompiler.com](https://onlineccompiler.com/).
