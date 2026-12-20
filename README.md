# Analysis-of-POSIX-Threads

This repository contains practical laboratory exercises completed as part of the Operating Systems coursework. Lab 8 focuses on POSIX Threads (Pthreads), exploring multithreading, thread creation, synchronization, concurrent execution, argument passing, and parallel performance evaluation in Linux.

## Repository Structure

```text
.
├── Lab 8/
│   ├── Output.txt
│   ├── arg_passing.c
│   ├── concurrent_exec.c
│   ├── parallel_exec.c
│   ├── sequential_exec.c
│   ├── thread_creation.c
│   └── thread_synchronization.c
│
└── README.md
```

---

# Lab 8: Analysis of POSIX Threads – From Creation and Synchronization to Parallel Performance Evaluation

### Objective

To understand how multithreading works in Linux using the POSIX Threads (Pthreads) library. The laboratory investigates thread initialization, execution, lifecycle management, synchronization, argument passing, and the performance benefits of parallel processing.

### Topics Covered

- POSIX Threads (Pthreads).
- Thread creation using `pthread_create()`.
- Thread termination and lifecycle management.
- Thread synchronization using `pthread_join()`.
- Concurrent execution and thread interleaving.
- Passing arguments to threads using pointers.
- Sequential and parallel execution.
- CPU scheduling and multicore processing.
- Execution time and performance evaluation.
- CPU utilization and speedup calculations.

## Source Files and Implementation

The laboratory contains six practical scenarios demonstrating different aspects of multithreaded programming.

| Source File | Scenario | Description |
|---|---|---|
| `thread_creation.c` | Thread Creation | Creates a new thread using `pthread_create()` and demonstrates premature process termination when the main thread exits without synchronization. |
| `thread_synchronization.c` | Thread Synchronization | Uses `pthread_join()` to ensure the main thread waits for the worker thread to finish execution. |
| `concurrent_exec.c` | Concurrent Execution | Demonstrates concurrent execution through two threads performing repeated operations with delays, illustrating execution interleaving. |
| `arg_passing.c` | Argument Passing | Demonstrates passing data to a thread through a pointer argument and accessing the original variable inside the thread function. |
| `sequential_exec.c` | Sequential Execution | Executes two computational workloads sequentially within a single thread to establish a performance baseline. |
| `parallel_exec.c` | Parallel Execution | Creates two independent threads to execute computational workloads simultaneously, demonstrating multicore processing. |

---

## Compilation and Execution

Navigate to the Lab 8 directory:

```bash
cd "Lab 8"
```

Since the programs use POSIX Threads, compile them using GCC with the `-pthread` option.

**1. Thread Creation**

```bash
gcc thread_creation.c -o thread_creation -pthread
./thread_creation
```

**2. Thread Synchronization**

```bash
gcc thread_synchronization.c -o thread_synchronization -pthread
./thread_synchronization
```

**3. Concurrent Execution**

```bash
gcc concurrent_exec.c -o concurrent_exec -pthread
./concurrent_exec
```

**4. Argument Passing**

```bash
gcc arg_passing.c -o arg_passing -pthread
./arg_passing
```

**5. Sequential Execution**

```bash
gcc sequential_exec.c -o sequential_exec -pthread
./sequential_exec
```

**6. Parallel Execution**

```bash
gcc parallel_exec.c -o parallel_exec -pthread
./parallel_exec
```

---

## Important Pthreads Functions

| Function | Purpose |
|---|---|
| `pthread_create()` | Creates a new thread within the calling process. |
| `pthread_join()` | Waits for a specified thread to terminate and collects its completion status. |
| `pthread_exit()` | Terminates the calling thread. |
| `sleep()` | Suspends execution for a specified number of seconds. |

### Thread Creation

The `pthread_create()` function initializes a new thread that executes a specified function.

```c
pthread_t thread1;

pthread_create(&thread1, NULL, newthread, NULL);
```

The arguments specify the thread identifier, thread attributes, function to execute, and arguments passed to that function.

### Thread Synchronization

The `pthread_join()` function prevents the calling thread from continuing until the specified thread has terminated.

```c
pthread_join(thread1, NULL);
```

This is important because the main thread should not terminate the entire process before its worker threads finish executing.

### Argument Passing

Pthreads use a generic `void *` argument to pass data into a thread function.

```c
int value = 10;

pthread_create(&thread1, NULL, newthread, &value);
```

Inside the thread function, the pointer can be converted back to the appropriate data type:

```c
int *value = (int *)arg;
```

The original variable must remain valid while the thread accesses it.

---

## Sequential vs. Parallel Execution

One of the main objectives of this laboratory is to compare the performance of sequential and parallel computational workloads.

Both approaches execute two computational tasks, each performing 100 million increment operations.

### Sequential Execution

In `sequential_exec.c`, both computational tasks execute one after another within the same thread.

### Parallel Execution

In `parallel_exec.c`, two independent threads execute the computational tasks concurrently, allowing the operating system to schedule them across multiple CPU cores.

### Performance Comparison

The following results are reported in the laboratory assignment:

| Performance Metric | Sequential | Parallel |
|---|---:|---:|
| User Time | 6.67 s | 6.91 s |
| System Time | 0.01 s | 0.02 s |
| CPU Utilization | 93% | 199% |
| Wall-Clock Time | 7.158 s | 3.471 s |
| Speedup Factor | 1.0× | 2.06× |

### Understanding the Results

- **User Time:** CPU time spent executing application code in user mode.
- **System Time:** CPU time spent executing operating system kernel operations.
- **CPU Utilization:** Percentage of available CPU capacity being used.
- **Wall-Clock Time:** Actual elapsed time required to complete execution.
- **Speedup Factor:** Ratio between sequential and parallel execution times.

The parallel implementation achieves approximately a 50% reduction in wall-clock execution time compared to the sequential implementation.

CPU utilization of approximately 199% indicates that two CPU cores were being used almost fully during execution.

The slight increase in user time in the parallel implementation is associated with thread creation, synchronization, and other execution overheads.

---

## Important Concepts Learned

### 1. Concurrency

Concurrency allows multiple threads to make progress over overlapping periods. The operating system scheduler manages their execution through CPU time-slicing or multicore processing.

### 2. Parallelism

Parallelism allows multiple threads to execute simultaneously on different CPU cores, reducing the time required to complete computational workloads.

### 3. Thread Lifecycle Management

Threads require proper lifecycle management. Using `pthread_join()` ensures that the main thread waits for worker threads to finish.

### 4. Process and Thread Memory

Threads belonging to the same process share its address space, including global variables and heap memory, while maintaining independent stack spaces and execution contexts.

### 5. Performance Evaluation

Comparing sequential and parallel execution demonstrates how multicore processors can improve performance when computational workloads are divided between independent threads.

---

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| C Programming Language | Implementing multithreaded applications. |
| POSIX Threads (Pthreads) | Creating and managing threads. |
| GCC | Compiling C source files. |
| Linux | Environment for thread execution and performance evaluation. |
| `pthread.h` | Provides the POSIX thread API. |
| `unistd.h` | Provides functions such as `sleep()`. |
| `time` | Measuring execution time and CPU utilization. |
| Terminal | Compiling programs and observing execution results. |
| Git | Version control and source code management. |
| GitHub | Hosting and managing the laboratory repository. |

## Overall Learning Outcomes

After completing this laboratory exercise, the following concepts were explored:

1. Understanding multithreading and the POSIX Threads library.
2. Creating and managing threads using `pthread_create()`.
3. Understanding premature process termination and thread lifecycle management.
4. Synchronizing thread execution using `pthread_join()`.
5. Observing concurrent execution and thread interleaving.
6. Passing arguments to threads using pointers.
7. Understanding shared memory and independent thread stacks.
8. Comparing sequential and parallel computational workloads.
9. Understanding CPU scheduling and multicore processing.
10. Evaluating execution performance through user time, system time, CPU utilization, and wall-clock time.

## Author

**Operating Systems – Practical Laboratory Work**

This repository contains the C source code and corresponding execution outputs for the POSIX Threads laboratory exercise.
