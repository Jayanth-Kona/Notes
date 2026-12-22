# Low-Latency C++ & Systems Engineering Roadmap

A structured roadmap covering CPU architecture, memory management, concurrency, compile-time C++, operating systems, and high-performance networking.

The goal is to understand how hardware executes code, how to minimize unnecessary overhead, and how to build systems capable of operating at extremely low latencies.

---

# Phase 1: CPU & Hardware Mechanics

*Understanding how the machine actually executes your code.*

Before optimizing C++, understand what makes a modern CPU fast or slow.

## 1. CPU Cache Hierarchy (L1, L2, L3)

CPU caches are small, extremely fast memory regions that store frequently accessed data and instructions.

| Cache | Approx. Size | Approx. Latency | Characteristics |
|---|---:|---:|---|
| L1 | 32–64 KB | ~1 ns | Private to each core; split into L1d and L1i |
| L2 | 256 KB–1 MB | ~4 ns | Usually private to each core |
| L3 | 8–64+ MB | ~15 ns | Typically shared across cores |
| RAM | Several GB | ~50–100+ ns | Much slower than CPU caches |

*These are approximate figures. Actual sizes and latencies depend on CPU architecture.*

### Important Concepts

- **L1d (Data Cache):** Stores frequently accessed data.
- **L1i (Instruction Cache):** Stores frequently executed instructions.
- **Cache Line (64 bytes):** The typical unit of data transferred between cache levels on modern x86 CPUs.
- **Cache Hit:** Requested data is already available in the cache.
- **Cache Miss:** Requested data must be fetched from a lower cache level or RAM.
- **Hardware Prefetcher:** Detects predictable memory access patterns, such as sequential array traversal, and fetches upcoming cache lines in advance.

**Why it matters:** Cache-friendly code minimizes expensive memory accesses and keeps the CPU supplied with data.

## 2. Pipelining & Branch Prediction

A CPU executes instructions through multiple stages rather than completing each instruction independently.

### CPU Pipelining

The CPU overlaps instruction execution using a pipeline, allowing multiple instructions to be in different execution stages simultaneously.

Modern processors can have pipelines with many stages, depending on their architecture.

### Branch Prediction

A branch is a conditional decision in your code, such as:

- `if / else`
- `switch`
- Loop conditions

Modern CPUs predict the outcome of branches to avoid waiting for the condition to resolve.

### Speculative Execution

The CPU starts executing instructions along a predicted execution path before knowing whether that path is correct.

If the prediction is wrong, speculative work is discarded and execution must recover.

### Branch Misprediction Penalty

- Incorrect predictions waste execution cycles.
- The pipeline must recover from the incorrect execution path.
- A modern CPU can lose roughly 10–20 or more cycles depending on architecture and circumstances.

### Optimization Techniques

**Branchless Programming**

Replace unpredictable conditional branches with alternative operations where appropriate.

Examples include:
- Arithmetic operations.
- Bitmasks.
- Conditional moves (`CMOV`).
- Other compiler-generated conditional instructions.

Note: Ternary operators are not automatically branchless. Always inspect the generated assembly and benchmark.

**Compiler Hints**

C++20 provides attributes to indicate likely and unlikely execution paths:

```cpp
if (condition) [[likely]] {
    // Common path
} else [[unlikely]] {
    // Rare path
}
```

These are optimization hints, not guarantees.

## 3. Instruction-Level Parallelism (ILP) & SIMD

### Instruction-Level Parallelism (ILP)

Modern CPUs execute multiple independent instructions simultaneously.

**Out-of-Order Execution:**

The CPU dynamically reorders independent instructions to keep execution units busy while waiting for slower operations to complete.

### SIMD (Single Instruction, Multiple Data)

SIMD allows one instruction to perform the same operation on multiple data elements simultaneously.

Important instruction set extensions:

| Extension | Description |
|---|---|
| SSE | 128-bit vector operations |
| AVX2 | 256-bit vector operations |
| AVX-512 | 512-bit vector operations |

For example, SIMD can process multiple integers or floating-point values using a single vector instruction.

**Why it matters:** SIMD is especially useful for numerical computations, array processing, and data-intensive workloads.

---

# Phase 2: Memory Layout & Data-Oriented Design

*Feeding the CPU efficiently by structuring data around cache behavior.*

Once you understand caches, the next step is organizing memory to minimize cache misses and unnecessary data movement.

## 1. Struct Padding & Memory Alignment

CPUs generally access aligned memory efficiently.

For example, an 8-byte `double` is naturally aligned when its address is divisible by 8.

### Struct Padding

Compilers insert padding bytes between or after struct members to satisfy alignment requirements.

Example:

```cpp
struct Example {
    char a;
    double b;
    int c;
};
```

This structure may contain unnecessary padding.

### Optimization Techniques

**Member Ordering**

Arrange struct members to reduce padding:

```cpp
struct Example {
    double b;
    int c;
    char a;
};
```

Ordering members from larger to smaller alignment requirements often reduces wasted space, though actual results depend on member types and ABI rules.

**Cache-Line Alignment**

Use `alignas(64)` when cache-line alignment is required:

```cpp
struct alignas(64) Order {
    double price;
    int quantity;
};
```

This is useful for controlling object placement and reducing false sharing in suitable designs.

## 2. AoS vs. SoA (Array of Structures vs. Structure of Arrays)

Two common ways of organizing structured data in memory.

### AoS — Array of Structures

```cpp
struct Order {
    double price;
    int qty;
};

Order orders[1000];
```

Memory layout:

```text
[price, qty] [price, qty] [price, qty] ...
```

**Advantages:**
- Fields belonging to one object are stored together.
- Good when processing all fields of each object.

### SoA — Structure of Arrays

```cpp
struct Orders {
    double price[1000];
    int qty[1000];
};
```

Memory layout:

```text
[price, price, price, ...]
[qty, qty, qty, ...]
```

**Advantages:**
- Same-type fields are stored contiguously.
- Better cache utilization when accessing only specific fields.
- Often easier to vectorize using SIMD.

**When to use:**

| AoS | SoA |
|---|---|
| Processing complete objects | Processing individual fields |
| Object-oriented access patterns | Data-oriented access patterns |
| Convenient per-object operations | Efficient bulk operations |

## 3. Hot Path vs. Cold Path

### Hot Path

The performance-critical portion of code that executes frequently.

Example: Receiving a market tick, processing an order, and making a trading decision.

Characteristics:
- Executes frequently.
- Should minimize unnecessary instructions.
- Should avoid unpredictable branches where possible.
- Should minimize cache misses and allocations.

### Cold Path

Code that executes infrequently.

Examples:
- Error handling.
- Logging.
- Initialization.
- Rare edge cases.

### Optimization Techniques

Move cold code away from frequently executed code to improve instruction-cache utilization.

Useful compiler attributes:

```cpp
[[likely]]
[[unlikely]]
```

Compiler-specific attributes:

```cpp
__attribute__((noinline, cold))
```

The goal is to keep frequently executed instructions compact and predictable.

## 4. Custom Memory Allocators (Zero-Allocation Hot Path)

Dynamic memory allocation can introduce unpredictable latency.

Operations such as:

```cpp
new
delete
malloc()
free()
```

may involve allocator synchronization, bookkeeping, page faults, or other overhead.

Similarly, `std::vector::push_back()` can trigger reallocation when capacity is exhausted.

### Rule

Avoid unpredictable memory allocation in latency-sensitive hot paths.

### Common Techniques

| Technique | Description |
|---|---|
| Object Pool | Pre-allocates objects and reuses them |
| Arena Allocator | Allocates memory from a pre-allocated region |
| Slab Allocator | Allocates fixed-size memory blocks |
| Pre-allocation | Reserves required memory during initialization |

A common approach is to allocate memory during startup and reuse it throughout the application's execution.

---

# Phase 3: Multithreading, Cores & Lock-Free Concurrency

*Understanding how multiple threads interact with physical CPU cores.*

## 1. CPU Cores, Thread Scheduling & False Sharing

### OS Scheduler

By default, the operating system dynamically schedules threads across available CPU cores.

A thread can:
- Execute on Core 1.
- Get interrupted or descheduled.
- Resume execution on Core 4.

This migration can reduce cache locality because the destination core may not have the thread's previous working data in its private caches.

### What Happens When Two Threads Run on the Same Core?

When two software threads time-share the same physical core:

- They use the same core's private L1 and L2 caches.
- They do not create the typical inter-core cache-line invalidation problem associated with false sharing.
- They still incur context-switching and scheduling overhead.

### False Sharing

False sharing occurs when different CPU cores modify different variables that happen to occupy the same cache line.

Example:

```cpp
struct Counters {
    int counterA;
    int counterB;
};
```

Suppose:
- Thread A modifies `counterA` on Core 1.
- Thread B modifies `counterB` on Core 2.
- Both variables occupy the same cache line.

Even though the threads modify different variables, the cache coherency protocol must coordinate ownership of that cache line.

This causes unnecessary cache-line invalidations and transfers.

### Cache Coherency Protocol (MESI)

MESI is a cache coherency protocol that uses four states:

- Modified
- Exclusive
- Shared
- Invalid

It helps maintain consistent views of memory across CPU caches.

**Solution:** Separate frequently modified variables onto different cache lines when necessary.

```cpp
struct alignas(64) Counter {
    int value;
};
```

## 2. CPU Pinning (Thread Affinity) & Core Isolation

### CPU Pinning

CPU pinning restricts a thread to specific CPU cores.

On Linux, one commonly used API is:

```cpp
pthread_setaffinity_np()
```

Benefits:
- Reduces unnecessary thread migration.
- Improves cache locality.
- Makes scheduling more predictable.

### Core Isolation

Linux provides the `isolcpus` boot parameter to isolate selected CPU cores from normal scheduler activity.

Example:

```bash
isolcpus=2,3
```

This can help reserve cores for latency-sensitive workloads.

Note: CPU isolation does not automatically eliminate every interrupt or kernel activity. Additional configuration may be required.

## 3. Busy-Spinning vs. Blocking (Mutexes)

### Standard Concurrency

Common synchronization mechanisms:

- `std::mutex`
- `std::condition_variable`

When a thread blocks, the operating system may put it to sleep until the required event occurs.

Waking a sleeping thread can introduce microsecond-scale latency or more, depending on the system.

### Busy-Spinning

Instead of sleeping, a thread continuously checks whether data is available.

Example:

```cpp
while (!data_ready) {
    _mm_pause();
}
```

`_mm_pause()` is a processor hint that helps reduce the cost of spin-waiting.

**Advantages:**
- Avoids sleeping and waking the thread.
- Can reduce notification latency.
- Useful for dedicated latency-sensitive CPU cores.

**Disadvantages:**
- Consumes CPU resources continuously.
- Requires a dedicated or carefully managed core.
- Can waste power and interfere with other workloads.

## 4. Lock-Free Programming & Atomics

### std::atomic & CAS

`std::atomic` provides atomic operations for safely accessing shared variables across threads.

**CAS (Compare-And-Swap):**

An atomic operation that:
1. Checks whether a value matches an expected value.
2. Replaces it with a new value if the comparison succeeds.
3. Reports whether the operation succeeded.

### Memory Ordering

Memory ordering controls how operations are observed across threads.

| Ordering | Purpose |
|---|---|
| `memory_order_relaxed` | Atomicity without additional ordering guarantees |
| `memory_order_acquire` | Prevents subsequent operations from moving before the acquire |
| `memory_order_release` | Prevents preceding operations from moving after the release |
| `memory_order_seq_cst` | Provides sequentially consistent ordering |

Understanding memory ordering is essential for avoiding race conditions and ensuring correct synchronization.

### SPSC Lock-Free Ring Buffer

**SPSC = Single Producer, Single Consumer**

A ring buffer is a fixed-size circular data structure used to transfer data between two threads.

Typical architecture:

```text
Producer Thread
      |
      v
+-------------------+
|   SPSC Ring Buffer|
+-------------------+
      |
      v
Consumer Thread
```

Characteristics:
- One producer.
- One consumer.
- Fixed-size pre-allocated storage.
- No mutex required.
- No heap allocations during normal operation.
- Uses atomic operations for synchronization.

**Why it matters:** SPSC ring buffers are widely used in low-latency systems for efficient inter-thread communication.

---

# Phase 4: Compile-Time C++ & Zero-Cost Abstractions

*Moving computation from runtime to compile time wherever possible.*

The objective is to eliminate unnecessary runtime work while keeping code maintainable.

## 1. Template Metaprogramming (TMP) & constexpr

### Template Metaprogramming

Template metaprogramming allows computations and type manipulations to happen during compilation.

Common applications:
- Compile-time calculations.
- Type checking.
- Generating lookup tables.
- Specializing algorithms for different types.

### constexpr

`constexpr` allows eligible expressions and functions to be evaluated at compile time when their inputs permit it.

Example:

```cpp
constexpr int square(int x) {
    return x * x;
}

constexpr int result = square(5);
```

### if constexpr (C++17)

Allows conditional compilation inside templates.

```cpp
if constexpr (std::is_integral_v<T>) {
    // Integral type implementation
} else {
    // Other type implementation
}
```

The discarded branch is not instantiated for the selected compile-time condition.

### C++20 Concepts

Concepts provide readable compile-time constraints on template parameters.

They replace many complicated SFINAE-based patterns.

## 2. Static Polymorphism (CRTP) vs. Dynamic Polymorphism (virtual)

### Dynamic Polymorphism

Uses virtual functions and runtime dispatch.

```cpp
struct Base {
    virtual void execute() = 0;
};
```

Typical overhead:
- Virtual function dispatch through a vtable.
- Indirect function calls.
- Potentially reduced inlining opportunities.

However, virtual calls are not automatically slow. Their actual impact depends on the compiler, optimization, and call site.

### Static Polymorphism (CRTP)

CRTP stands for **Curiously Recurring Template Pattern**.

It uses templates to resolve function calls at compile time.

```cpp
template <typename Derived>
struct Base {
    void execute() {
        static_cast<Derived*>(this)->executeImpl();
    }
};

struct Derived : Base<Derived> {
    void executeImpl() {
        // Implementation
    }
};
```

Advantages:
- Compile-time dispatch.
- Better opportunities for inlining.
- No virtual function dispatch required.

## 3. Inlining & Value Semantics

### Inlining

Inlining replaces a function call with the function's body at the call site.

Benefits:
- Avoids function call overhead.
- Enables additional compiler optimizations.

Excessive inlining can increase binary size and instruction-cache pressure.

### Move Semantics

Allows resources to be transferred instead of unnecessarily copied.

```cpp
std::move(object);
```

### RVO / NRVO

Return Value Optimization allows objects to be constructed directly in their destination instead of creating unnecessary intermediate copies.

- RVO: Return Value Optimization.
- NRVO: Named Return Value Optimization.

### std::string_view

Provides a non-owning view of a string without copying its contents.

### std::span (C++20)

Provides a non-owning view over a contiguous sequence of objects.

**Why it matters:** These features help reduce unnecessary copying and improve efficiency in performance-sensitive code.

---

# Phase 5: OS Internals & Network Bypass

*The HFT endgame: reducing operating system and networking overhead.*

Once application-level code becomes highly optimized, OS and network-stack overhead can become significant bottlenecks.

## 1. User Space vs. Kernel Space Overhead

Modern operating systems separate execution into two primary privilege levels:

### User Space

Where normal applications execute.

Examples:
- C++ trading applications.
- Market data processors.
- Business logic.

### Kernel Space

Where the operating system manages:
- Hardware access.
- Memory management.
- Process scheduling.
- Networking.
- Device drivers.

### System Calls

Applications use system calls to request services from the operating system.

For example, reading network data through a conventional socket involves interaction with the kernel networking stack.

A typical receive path:

```text
Network Card (NIC)
       |
       v
Kernel Network Stack
       |
       v
Kernel Socket Buffer
       |
       v
Application Buffer
       |
       v
User-Space Application
```

Potential overhead includes:
- System call transitions.
- Data copying.
- Kernel networking-stack processing.
- Interrupt and scheduling overhead.
- Cache pollution.

The actual cost depends on the networking API, hardware, and system configuration.

## 2. Kernel Bypass Networking

Kernel bypass networking reduces or avoids conventional kernel networking-stack involvement in the data path.

### Common Technologies

| Technology | Description |
|---|---|
| DPDK | Data Plane Development Kit for high-performance packet processing |
| Solarflare OpenOnload | Accelerated networking stack |
| Solarflare ef_vi | Low-level network interface access |
| RDMA | Remote Direct Memory Access |

### How It Works

Conventional networking:

```text
NIC → Kernel → Application
```

Kernel bypass:

```text
NIC → User-Space Application
```

Technologies such as DPDK allow applications to access packet buffers and interact with NIC hardware through user-space mechanisms.

With suitable hardware and configuration, this can significantly reduce:
- System call overhead.
- Kernel networking-stack processing.
- Unnecessary data copying.
- Network processing latency.

A common architecture involves pinned, busy-polling threads processing incoming packets directly from NIC queues.

## 3. Measuring Latency (Never Guess, Always Profile)

Optimization without measurement is guesswork.

### rdtsc — Read Time-Stamp Counter

An x86 instruction used to read the CPU's time-stamp counter.

Useful for:
- Measuring execution cycles.
- Microbenchmarking.
- Comparing implementation overhead.

Important considerations:
- Counter synchronization across cores.
- CPU frequency behavior.
- Instruction serialization.
- Measurement overhead.

For reliable measurements, understand the appropriate timing methodology rather than simply placing `rdtsc` around every function.

### Linux perf

`perf` is a Linux performance analysis tool.

Useful for measuring:
- CPU cycles.
- Instructions executed.
- Cache misses.
- Branch mispredictions.
- Function-level performance.

Example:

```bash
perf stat ./application
```

### Flamegraphs

Flamegraphs visualize where an application spends its execution time.

Useful for identifying:
- Expensive functions.
- CPU-intensive operations.
- Unexpected bottlenecks.
- Optimization opportunities.

### Compiler Explorer (Godbolt)

Website: https://godbolt.org/

Allows you to inspect the assembly generated by different C++ compilers.

Useful for:
- Understanding compiler optimizations.
- Inspecting generated machine instructions.
- Comparing different implementations.
- Verifying whether expected optimizations occurred.

---

# Learning Strategy

Do not attempt to learn Phase 5 before understanding Phase 1.

Follow the roadmap sequentially:

1. **Phase 1:** Understand how the CPU executes instructions and accesses memory.
2. **Phase 2:** Learn to organize data efficiently around cache behavior.
3. **Phase 3:** Understand thread scheduling, synchronization, atomics, and lock-free communication.
4. **Phase 4:** Learn how C++ can eliminate unnecessary runtime work through compile-time techniques.
5. **Phase 5:** Understand operating system overhead, kernel bypass, and high-performance networking.

## Practical Milestone

Build a cache-friendly C++ **Limit Order Book** backed by a **Lock-Free SPSC Ring Buffer**.

Then:

- Measure its performance.
- Analyze cache misses and branch mispredictions using `perf`.
- Inspect generated assembly using Compiler Explorer.
- Experiment with CPU pinning.
- Compare different memory layouts.
- Measure latency under different workloads.

The objective is not just to write fast code.

It is to understand **why the code is fast, where it spends its time, and how hardware and software interact to produce its performance.**