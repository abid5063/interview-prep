# Operating System Concepts

This file focuses on the OS concepts most likely to appear in a verbal engineering assessment. The emphasis is on clear differentiation, memory behavior, concurrency risk, and practical production relevance.

## 1. Process vs Thread

### Core Theoretical Concepts

**Process**

- A process is an independent program in execution with its own virtual address space, system resources, and execution context.
- Processes are isolated from each other by the operating system.
- Communication between processes usually requires explicit mechanisms such as `pipes`, `sockets`, `shared memory`, or `message queues`.

**Thread**

- A thread is a lighter execution unit inside a process.
- Threads in the same process share the same address space and many process resources, but each thread has its own stack and program counter.
- Because threads share memory, they are efficient for concurrency but vulnerable to synchronization issues.

**Key Differences**

- Processes provide stronger isolation but are heavier to create and switch.
- Threads are lighter and enable efficient parallel work within a process, but shared memory creates race conditions if not controlled.

**Memory Allocation Intuition**

- Each process has its own virtual memory space.
- Threads within a process share heap and global memory, but each thread has its own stack for function calls and local execution state.

### Direct Viva Questions & Answers

**Q: What is the difference between a process and a thread?**

- A process is an isolated program in execution with its own address space, while a thread is a lightweight execution unit inside a process that shares the process memory with other threads. Processes give stronger isolation, while threads give cheaper concurrency.

**Q: Why are threads faster than processes?**

- Threads are usually faster to create and switch because they share the same process resources and address space, which reduces overhead compared with separate processes.

**Q: What is the risk of using threads?**

- The main risk is shared-memory concurrency problems such as race conditions, deadlocks, and inconsistent state if synchronization is not handled carefully.

### Scenario-Based / STAR

**Scenario: Concurrent Request Handling In A Wallet Service**

- **Situation:** A wallet backend must process many requests concurrently while maintaining low latency.
- **Task:** Choose an execution model that balances concurrency, performance, and safety.
- **Action:** I would consider a multithreaded service or async model for efficient request handling, but I would isolate critical state updates, use thread-safe components, and keep side effects well controlled. For high-risk or isolated workloads, I might use separate processes or service boundaries.
- **Result:** The service can handle concurrent requests efficiently while reducing the risk of shared-state corruption.

### Critical Keywords

- `process`
- `thread`
- `virtual address space`
- `shared memory`
- `stack`
- `heap`
- `context switch`
- `isolation`

## 2. Concurrency, Synchronization, And Race Conditions

### Core Theoretical Concepts

**Concurrency**

- Concurrency means multiple tasks make progress during overlapping time periods.
- It does not always mean true parallel execution; that depends on CPU cores and scheduling.

**Parallelism**

- Parallelism means tasks literally execute at the same time on different cores or processing units.

**Race Condition**

- A race condition occurs when multiple threads or processes access shared data and the final result depends on timing or execution order.
- Race conditions create nondeterministic bugs and data inconsistency.

**Critical Section**

- A critical section is a part of code that accesses shared resources and must not be executed by more than one thread at the same time.

**Mutex**

- A mutex is a mutual exclusion lock.
- Only one thread can hold the mutex at a time.
- It is typically used to protect a critical section.

**Semaphore**

- A semaphore is a synchronization primitive based on a counter.
- A `binary semaphore` behaves similarly to a lock in some contexts.
- A `counting semaphore` allows a limited number of threads to access a resource simultaneously.

**Mutex vs Semaphore**

- A mutex is generally used for exclusive ownership of a critical section.
- A semaphore is used for signaling or controlling access to a limited number of resources.

### Direct Viva Questions & Answers

**Q: What is a race condition?**

- A race condition happens when multiple concurrent execution units access shared state and the result depends on timing. It can lead to inconsistent data or nondeterministic failures.

**Q: What is the difference between a mutex and a semaphore?**

- A mutex provides mutual exclusion and is typically owned by one thread at a time to protect critical sections. A semaphore uses a counter and is useful for signaling or limiting access to a fixed number of resources.

**Q: How do you prevent race conditions?**

- I prevent race conditions by minimizing shared mutable state, using synchronization primitives such as mutexes, designing atomic operations where possible, and applying clear concurrency boundaries.

### Scenario-Based / STAR

**Scenario: Double Debit Risk**

- **Situation:** Two concurrent debit requests hit the same wallet almost at the same time.
- **Task:** Prevent inconsistent balance updates and double spending.
- **Action:** I would protect the balance update path using transactional guarantees or locking, ensure the read-modify-write sequence is atomic, and introduce idempotency keys where appropriate for duplicate requests.
- **Result:** The wallet state remains consistent, duplicate side effects are avoided, and financial correctness is preserved.

### Critical Keywords

- `concurrency`
- `parallelism`
- `race condition`
- `critical section`
- `mutex`
- `semaphore`
- `atomicity`
- `shared mutable state`
- `idempotency`

## 3. Deadlocks

### Core Theoretical Concepts

**Deadlock**

- A deadlock is a state where two or more execution units are permanently blocked because each is waiting for resources held by the others.

**Four Necessary Conditions For Deadlock**

- `Mutual Exclusion`: At least one resource cannot be shared.
- `Hold and Wait`: A process holds one resource while waiting for another.
- `No Preemption`: Resources cannot be forcibly taken away.
- `Circular Wait`: There is a cycle of processes waiting on each other.

**Deadlock Prevention**

- Prevention means designing the system so at least one of the four necessary conditions cannot hold.
- For example, enforce resource ordering to break circular wait or require all resources to be requested upfront to break hold and wait.

**Deadlock Avoidance**

- Avoidance means the system checks whether granting a resource request could lead to an unsafe state and avoids that situation.
- The classic theoretical example is `Banker's algorithm`.

**Deadlock Detection And Recovery**

- Some systems allow deadlocks to occur, then detect them and recover by terminating or rolling back one participant.

### Direct Viva Questions & Answers

**Q: What is a deadlock?**

- A deadlock is a situation where multiple processes or threads are blocked forever because each is waiting for a resource held by another.

**Q: What are the four necessary conditions for deadlock?**

- The four conditions are mutual exclusion, hold and wait, no preemption, and circular wait.

**Q: How can deadlocks be prevented?**

- Deadlocks can be prevented by breaking at least one necessary condition, for example by enforcing a global lock acquisition order so circular wait cannot happen.

### Scenario-Based / STAR

**Scenario: Lock Ordering Problem In Settlement Service**

- **Situation:** A settlement component locks account records and ledger records in inconsistent order across different workflows.
- **Task:** Eliminate the risk of deadlock under concurrent load.
- **Action:** I would define a global lock ordering policy, review all workflows that acquire multiple locks, reduce lock holding time, and test concurrency behavior under stress conditions.
- **Result:** The system avoids circular wait, improves reliability, and reduces stuck transaction handling during high traffic.

### Critical Keywords

- `deadlock`
- `mutual exclusion`
- `hold and wait`
- `no preemption`
- `circular wait`
- `resource ordering`
- `unsafe state`
- `deadlock prevention`
- `deadlock avoidance`

## 4. CPU Scheduling

### Core Theoretical Concepts

**CPU Scheduling**

- CPU scheduling determines which ready process or thread gets CPU time next.
- Scheduling affects throughput, response time, waiting time, and fairness.

**Round Robin**

- Round Robin gives each process a fixed time quantum in cyclic order.
- It improves fairness and responsiveness in time-sharing systems.
- Too small a quantum causes high context-switch overhead.
- Too large a quantum makes it behave more like First-Come, First-Served.

**Shortest Job First, SJF**

- SJF selects the process with the shortest expected execution time.
- It can minimize average waiting time in theory.
- It is difficult in practice because the exact future burst time is often unknown.
- It can also starve long jobs.

**Preemptive vs Non-Preemptive**

- Preemptive scheduling can interrupt a running task.
- Non-preemptive scheduling lets a task run until it blocks or finishes.

### Direct Viva Questions & Answers

**Q: What is Round Robin scheduling?**

- Round Robin is a preemptive scheduling algorithm where each process gets CPU time for a fixed time slice in cyclic order. It improves fairness and responsiveness.

**Q: What is the advantage of SJF?**

- SJF can minimize average waiting time if job lengths are known or predicted accurately, but it may starve longer jobs and is harder to implement in real systems.

**Q: Why does time quantum matter in Round Robin?**

- The time quantum matters because if it is too small, context-switch overhead rises, and if it is too large, interactive responsiveness decreases.

### Scenario-Based / STAR

**Scenario: Choosing A Scheduling Analogy For Request Fairness**

- **Situation:** A reviewer asks how OS scheduling intuition applies to backend services handling mixed request types.
- **Task:** Explain the trade-off clearly.
- **Action:** I would say Round Robin resembles fair sharing under mixed demand, while SJF resembles prioritizing short tasks for average efficiency. In backend design, a similar trade-off appears between fairness, tail latency, and starvation risk.
- **Result:** This demonstrates that I understand not only definitions, but also how scheduling ideas map to real system design decisions.

### Critical Keywords

- `CPU scheduling`
- `Round Robin`
- `time quantum`
- `SJF`
- `preemptive`
- `non-preemptive`
- `fairness`
- `waiting time`
- `response time`

## 5. Virtual Memory And Paging

### Core Theoretical Concepts

**Virtual Memory**

- Virtual memory gives each process the illusion of a large, private memory space, even though physical RAM is limited and shared.
- It enables isolation, efficient memory use, and execution of programs larger than physical memory.

**Paging**

- Paging divides virtual memory into fixed-size `pages` and physical memory into `frames`.
- The operating system maps pages to frames using page tables.

**Page Fault**

- A page fault occurs when a process accesses a page that is not currently in physical memory.
- The operating system must load it from disk or another backing store, which is much slower than RAM access.

**Thrashing**

- Thrashing happens when the system spends excessive time swapping pages in and out instead of doing useful work.
- It typically occurs under severe memory pressure.

**Why This Matters**

- Memory pressure can severely affect latency-sensitive services.
- In production, poor memory behavior can cause slowdowns, crashes, or unstable performance.

### Direct Viva Questions & Answers

**Q: What is virtual memory?**

- Virtual memory is an abstraction that gives each process its own logical address space and allows the operating system to use physical memory efficiently with isolation.

**Q: What is paging?**

- Paging is a memory management technique where virtual memory is divided into pages and physical memory into frames, with mappings maintained by page tables.

**Q: What is a page fault?**

- A page fault occurs when the required page is not currently in RAM, so the operating system must fetch it, which increases access latency significantly.

### Scenario-Based / STAR

**Scenario: Performance Drop Due To Memory Pressure**

- **Situation:** A backend model-serving node starts showing latency spikes during peak hours.
- **Task:** Identify whether memory management is contributing to the slowdown.
- **Action:** I would inspect memory usage, swap behavior, and page fault trends. If the process footprint exceeds healthy limits, I would optimize memory usage, scale the service, or isolate workloads so the node does not thrash.
- **Result:** The service regains predictable latency and avoids severe performance collapse caused by memory pressure.

### Critical Keywords

- `virtual memory`
- `paging`
- `page`
- `frame`
- `page table`
- `page fault`
- `swap`
- `thrashing`

## 6. Additional OS Topics Worth Revising

### Core Theoretical Concepts

**System Call**

- A system call is the controlled interface through which a user-space program requests services from the operating system kernel.

**User Mode vs Kernel Mode**

- User mode restricts direct hardware and critical resource access.
- Kernel mode has full privilege to manage hardware and core OS operations.

**Context Switch**

- A context switch happens when the CPU changes from one task to another and saves and restores execution state.
- Too many context switches add overhead.

**Inter-Process Communication, IPC**

- IPC mechanisms include pipes, sockets, shared memory, and message queues.
- The choice depends on locality, performance, and isolation needs.

### Direct Viva Questions & Answers

**Q: What is a system call?**

- A system call is the interface that lets a user program request services like file operations, process control, or network access from the operating system kernel.

**Q: Why are context switches expensive?**

- Context switches are expensive because the CPU must save and restore execution state, and switching too frequently also harms cache efficiency.

**Q: Why is kernel mode separated from user mode?**

- The separation improves safety and stability by preventing user programs from directly performing privileged operations.

### Scenario-Based / STAR

**Scenario: IPC Design For A Local Risk Engine**

- **Situation:** Two local services on the same machine must exchange high-frequency decisions with low latency.
- **Task:** Select a suitable IPC approach.
- **Action:** I would evaluate the latency and isolation trade-off between sockets and shared memory. If isolation and simplicity matter most, local sockets may be enough. If throughput and latency are the priority and complexity is manageable, shared memory can be considered with strict synchronization.
- **Result:** The IPC design matches the performance target without compromising maintainability or correctness.

### Critical Keywords

- `system call`
- `kernel mode`
- `user mode`
- `context switch`
- `IPC`
- `shared memory`
- `socket`
- `message queue`

## 7. High-Scoring Answer Templates

### Template: Compare Two OS Concepts

- `The first concept is ...`
- `The second concept is ...`
- `The key difference is isolation, overhead, or shared-state behavior.`
- `In production, this matters because ...`

### Template: Concurrency Answer

- `The risk is a race condition on shared state.`
- `The critical section is ...`
- `I would use synchronization, atomicity, or transactional control.`
- `The goal is consistency without unnecessary lock contention.`

### Template: Deadlock Answer

- `Deadlock requires four conditions.`
- `The cleanest practical prevention is often resource ordering.`
- `I would also reduce lock scope and test under concurrency.`

## 8. Bangladesh-Specific OS Angles

### Core Theoretical Concepts

**Why OS Topics Matter More In Local Financial Systems**

- In Bangladesh, a large mobile financial service must often operate under bursty demand, cost sensitivity, and strict correctness requirements.
- OS concepts directly affect `service stability`, `resource efficiency`, and `recovery behavior` during traffic spikes or incidents.

**Relevant Real-World Pressures**

- `Salary disbursement windows` and `festival peaks` can create sudden concurrency pressure.
- `Model-serving nodes` or analytics services may compete for CPU and memory with transactional services if isolation is weak.
- `Background jobs` such as reconciliation, reporting, or alerts must not starve critical online transaction paths.

**Practical Framing For Interviews**

- A strong answer should connect OS theory to `latency`, `resource isolation`, `correctness`, and `graceful degradation`.

### Direct Viva Questions & Answers

**Q: Why does process isolation matter in a financial platform?**

- Process isolation matters because a failure or memory corruption in one component should not easily compromise another critical component. In high-trust financial systems, isolation supports reliability and operational safety.

**Q: Why is thread synchronization especially important in payment systems?**

- It is especially important because shared-state mistakes can directly affect balances, transaction status, or audit correctness. A concurrency bug in finance is not only technical; it can become a business and trust problem.

**Q: Why should batch jobs be separated from critical online services?**

- They should be separated because heavy background workloads can consume CPU, memory, or I/O and increase latency for user-facing transactions if resource isolation is poor.

### Scenario-Based / STAR

**Scenario: Reconciliation Job Affects Online Latency**

- **Situation:** A nightly reconciliation or reporting workload begins consuming excessive CPU and memory on shared infrastructure, and user-facing transaction APIs start slowing down.
- **Task:** Protect online transaction performance without losing operational workloads.
- **Action:** I would separate critical and non-critical workloads through process or service isolation, set resource limits where applicable, move heavy jobs away from peak windows, and monitor contention at CPU, memory, and I/O levels.
- **Result:** User-facing latency remains stable while batch processing continues in a controlled and predictable way.

### Critical Keywords

- `resource isolation`
- `CPU contention`
- `memory pressure`
- `I/O contention`
- `graceful degradation`
- `critical path protection`

## 9. Production Reliability Add-Ons

### Core Theoretical Concepts

**Crash Recovery Thinking**

- In payment-adjacent systems, process crashes must be handled so that state can be recovered safely and duplicate side effects are minimized.
- OS reliability discussions often become stronger when you mention `durability`, `retries`, and `safe restart behavior`.

**Lock Contention**

- Even if deadlock is avoided, too much locking can reduce throughput and increase latency.
- So the goal is not just correctness, but `correctness with acceptable performance`.

**Scheduling Analogy For Service Prioritization**

- OS scheduling concepts help explain why systems may prioritize urgent or short tasks differently, but a production design must also protect fairness and prevent starvation.

### Direct Viva Questions & Answers

**Q: Is avoiding deadlock enough for good concurrency design?**

- No. Avoiding deadlock is necessary, but I also need to minimize lock contention, reduce waiting time, and keep throughput healthy under load.

**Q: How would you connect virtual memory to real production incidents?**

- I would connect it to latency spikes, page faults, swap usage, and thrashing. If a service exceeds healthy memory limits, its response time can become unstable very quickly.

### Scenario-Based / STAR

**Scenario: Memory Pressure During Peak Campaign**

- **Situation:** During a major campaign, service instances begin showing high latency and occasional restarts.
- **Task:** Determine whether OS-level resource pressure is involved.
- **Action:** I would inspect memory consumption, page fault behavior, and process footprint, then reduce memory pressure through scaling, memory optimization, or better workload isolation.
- **Result:** The service regains stable performance and becomes less vulnerable to peak-time degradation.

### Critical Keywords

- `lock contention`
- `durability`
- `safe restart`
- `page fault`
- `swap usage`
- `throughput under load`

## 10. Final Revision Checklist

- Can I explain `process vs thread` including memory sharing?
- Can I define `race condition`, `critical section`, `mutex`, and `semaphore` clearly?
- Can I list all `four deadlock conditions` in order?
- Can I compare `Round Robin` and `SJF` with fairness and efficiency trade-offs?
- Can I explain `virtual memory`, `paging`, and `page fault` in plain language?
- Can I connect OS concepts to financial system correctness and performance?
