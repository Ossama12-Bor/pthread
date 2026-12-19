# Custom Thread Library – C

A lightweight thread library implemented in C, providing a custom implementation of a thread management interface inspired by POSIX `pthread`.

The project explores low-level thread management, cooperative scheduling, context switching, memory management, and synchronization mechanisms.

Developed as part of the Operating Systems / Systems Programming coursework at ENSEIRB-MATMECA.

## Overview

The objective of this project is to implement a custom thread management library in C, providing mechanisms to create, schedule, synchronize, and terminate threads without relying on the standard POSIX thread implementation for its internal execution.

Unlike traditional kernel-managed threads, this implementation relies on **cooperative scheduling**: threads explicitly yield control to allow another ready thread to execute.

Thread execution contexts are managed using the `ucontext` API, while a doubly linked queue (`TAILQ`) is used to organize threads and implement the scheduler.

## Features

### Thread Management

- **Thread representation:** Custom thread structure containing execution context, identifier, state, return value, and stack information.
- **Context switching:** Uses `getcontext()` and `swapcontext()` to manage and switch execution contexts.
- **Thread scheduling:** Implements cooperative scheduling through explicit context switching.
- **Thread lifecycle:** Handles thread execution, termination, and resource cleanup.
- **Thread synchronization:** Implements thread joining and waiting mechanisms.
- **Return value management:** Supports retrieving thread return values through the join mechanism.

### Scheduler

- **Cooperative scheduling:** Threads explicitly yield execution to other ready threads.
- **Circular scheduling:** Uses a queue to organize threads and implement round-robin-like scheduling.
- **Thread state management:** Tracks whether threads are ready, running, blocked, or finished.
- **Deadlock detection:** Detects situations where all threads are blocked and reports `EDEADLK`.

### Memory Management

- Dynamic allocation and deallocation of thread stacks.
- Thread resource cleanup after termination.
- Valgrind integration for tracking dynamically allocated stacks.
- Memory leak detection and debugging.

### Testing and Benchmarking

- Automated tests covering thread creation, execution, scheduling, and synchronization.
- Memory analysis using Valgrind.
- Performance comparisons between the custom implementation and POSIX `pthread`.
- Benchmarking with different numbers of threads.

## Architecture

The library is built around three main components:

### 1. Thread Management

Each thread is represented by a custom structure containing:

- Thread identifier.
- Execution context (`ucontext_t`).
- Current execution state.
- Dynamically allocated stack information.
- Return value.
- Synchronization information.
- Links to other threads in the scheduling queue.

### 2. Thread Scheduler

The scheduler relies on a `TAILQ` doubly linked queue to organize threads.

Its main responsibilities include:

- Identifying ready threads.
- Selecting the next thread to execute.
- Reorganizing the queue during context switches.
- Managing blocked and terminated threads.
- Detecting deadlock situations.

### 3. Context Switching

The `ucontext` API provides the mechanisms required to save and restore execution contexts.

The scheduler uses:

- `getcontext()` to retrieve an execution context.
- `makecontext()` to initialize a new execution context.
- `swapcontext()` to save the current context and switch to another one.
- `setcontext()` to restore a previously saved context when needed.

## Scheduling Strategy

The implementation uses cooperative scheduling.

A thread keeps executing until it explicitly calls `thread_yield()` or terminates.

When a thread yields:

1. The current execution context is saved.
2. The current thread is moved to the end of the scheduling queue.
3. The scheduler searches for another ready thread.
4. The next thread's execution context is restored.

This approach provides explicit control over scheduling and avoids relying on automatic preemption.

## Deadlock Detection

A deadlock detection mechanism is implemented to identify situations where threads are waiting indefinitely for one another.

The scheduler tracks blocked threads and checks whether all threads are waiting.

When no thread is available to execute, the join operation can return `EDEADLK`.

## Technologies

| Technology | Usage |
|---|---|
| C | Thread library implementation |
| Linux | Development and execution environment |
| `ucontext.h` | Execution context management |
| `TAILQ` | Thread scheduling queue |
| Valgrind | Memory leak detection |
| Make | Build automation |
| POSIX `pthread` | Reference implementation for benchmarking |

## Getting Started

### Prerequisites

- Linux environment.
- GCC.
- GNU Make.
- Valgrind (for memory analysis).
- Standard C development libraries.

### Compilation and Installation


Compile and install the library and test executables:

```bash
make install
```

The Makefile generates:

- A shared library: `libthread.so`.
- Test executables using the custom thread implementation.
- Reference test executables using POSIX `pthread`.

The generated files are organized under the `install/` directory.

### Running Tests

The project includes multiple test programs covering thread management and scheduling behavior.

After compilation, test executables are available in:

```text
install/bin/
```

Run the desired test executable from this directory.

### Memory Analysis

The Makefile also provides targets for executing tests under Valgrind.

Check the Makefile for the corresponding Valgrind target.

### Cleaning

Remove generated build and installation files:

```bash
make clean
```

## Performance Evaluation

The project includes performance comparisons between the custom thread implementation and POSIX `pthread`.

Benchmarks were conducted using different numbers of threads, including:

- Multiple thread creation.
- Repeated thread creation.
- Recursive Fibonacci computation.

The experiments highlight the performance differences between user-level cooperative scheduling and the standard POSIX thread implementation.



## Academic Context

**Institution:** ENSEIRB-MATMECA  
**Department:** Computer Science  
**Course:** Systems Programming  
**Academic Year:** 2024–2025

**Author:**
- Ossama Aidoun

---

*Academic project exploring low-level thread management and cooperative scheduling in C.*
