# Data Structures And Basic Programming

This file focuses on the kind of verbal computer science explanation expected in a technical viva. The goal is not to write code, but to explain why a structure or approach is appropriate.

## 1. Time And Space Complexity

### Core Theoretical Concepts

**Big-O Notation**

- Big-O describes the upper-bound growth rate of time or space as input size increases.
- It tells us how an algorithm scales, not the exact runtime in seconds.
- In interviews, the important habit is to describe both `time complexity` and `space complexity`.

**Common Complexities**

- `O(1)` means constant time, such as average hash map lookup.
- `O(log n)` means logarithmic time, such as binary search on sorted data.
- `O(n)` means linear time, such as scanning an array once.
- `O(n log n)` is common in efficient sorting.
- `O(n^2)` often appears in nested loops over the same dataset.

**Why Complexity Matters In A Financial Platform**

- At payment scale, a small inefficiency can become costly because the same operation may run millions of times.
- Efficient algorithms reduce latency, infrastructure cost, and operational bottlenecks.

**Average Case vs Worst Case**

- Average-case complexity describes expected performance under typical conditions.
- Worst-case complexity describes the slowest possible behavior.
- In production systems, worst-case behavior matters because spikes and adversarial inputs can happen.

### Direct Viva Questions & Answers

**Q: What is Big-O notation?**

- Big-O notation expresses how the runtime or memory usage of an algorithm grows as the input size increases. It is a scalability measure, not an exact execution time.

**Q: Why do we care about complexity in real systems?**

- We care because systems must scale. In a high-volume financial platform, inefficient operations increase latency, cost, and failure risk under peak traffic.

**Q: What is the difference between time complexity and space complexity?**

- Time complexity measures how execution steps grow with input size, while space complexity measures how memory usage grows with input size.

### Scenario-Based / STAR

**Scenario: Slow Fraud Rules Aggregation**

- **Situation:** A transaction risk service becomes slow during peak load because it repeatedly scans large historical arrays to compute per-user risk indicators.
- **Task:** Reduce latency without losing correctness.
- **Action:** I would profile the hot path, replace repeated linear scans with indexed structures such as hash maps or pre-aggregated counters, and analyze the trade-off between faster lookup time and additional memory usage.
- **Result:** The service should move from repeated `O(n)` scans toward near `O(1)` average lookups, reducing response time and improving throughput during traffic spikes.

### Critical Keywords

- `Big-O`
- `time complexity`
- `space complexity`
- `scalability`
- `average case`
- `worst case`
- `latency`
- `throughput`

## 2. Arrays vs Linked Lists

### Core Theoretical Concepts

**Array**

- An array stores elements in contiguous memory locations.
- It supports fast random access by index, usually `O(1)`.
- Insertions or deletions in the middle are expensive because elements may need to shift, usually `O(n)`.
- Arrays generally provide better cache locality and practical performance.

**Linked List**

- A linked list stores elements as nodes connected by pointers.
- Access by position is `O(n)` because traversal is needed.
- Insertions or deletions can be efficient once the correct node is found.
- Linked lists use extra memory for pointers and usually have worse cache locality.

**Trade-off**

- Arrays are better when fast indexed access matters.
- Linked lists are better when frequent insertions and deletions at known positions matter more than indexed access.

### Direct Viva Questions & Answers

**Q: When would you choose an array over a linked list?**

- I would choose an array when I need fast random access, compact memory usage, and good cache performance. In most production systems, arrays or dynamic arrays are more common because access patterns matter.

**Q: When is a linked list useful?**

- A linked list is useful when I need frequent insertions or deletions and I already have a reference to the relevant node, but it is less efficient for indexed lookup.

**Q: Why are arrays often faster in practice even if both structures can support similar operations?**

- Arrays are often faster because of contiguous memory and better CPU cache locality, which improves real execution performance beyond asymptotic notation.

### Scenario-Based / STAR

**Scenario: Transaction History Buffer Choice**

- **Situation:** An internal service maintains recent transaction events for monitoring and alerting.
- **Task:** Choose a data structure for fast sequential processing and predictable memory behavior.
- **Action:** I would prefer an array-based or circular-buffer approach because the system mostly appends events and scans them sequentially. That gives better cache locality and simpler memory behavior than a linked list.
- **Result:** The system gains lower overhead, faster sequential reads, and better practical performance under continuous event ingestion.

### Critical Keywords

- `contiguous memory`
- `random access`
- `cache locality`
- `node`
- `pointer`
- `insertion`
- `deletion`
- `traversal`

## 3. Stacks vs Queues

### Core Theoretical Concepts

**Stack**

- A stack follows `Last In, First Out`, or `LIFO`.
- The main operations are `push`, `pop`, and `peek`.
- Common use cases include function call management, undo operations, and expression evaluation.

**Queue**

- A queue follows `First In, First Out`, or `FIFO`.
- The main operations are `enqueue`, `dequeue`, and `front`.
- Common use cases include task scheduling, request buffering, and breadth-first processing.

**Deque**

- A deque allows insertion and removal from both ends.
- It is useful when the problem needs flexible front and back operations.

### Direct Viva Questions & Answers

**Q: What is the difference between a stack and a queue?**

- A stack is LIFO, so the most recently added item is removed first. A queue is FIFO, so the earliest added item is removed first.

**Q: Give a real engineering use case of a queue.**

- A queue is used in job scheduling or request buffering, where tasks should be processed in arrival order or through controlled worker consumption.

**Q: Why is a queue useful in distributed systems?**

- A queue smooths burst traffic, decouples producers from consumers, improves resilience, and supports asynchronous processing.

### Scenario-Based / STAR

**Scenario: Burst In Merchant Notifications**

- **Situation:** Merchant notification requests arrive in bursts after settlement events, causing direct synchronous processing to overload downstream services.
- **Task:** Stabilize the system during traffic spikes.
- **Action:** I would introduce a queue to buffer requests, let worker services consume at a controlled rate, and add retry and dead-letter handling for failures.
- **Result:** The system becomes more resilient, peak load is smoothed, and downstream failures no longer immediately cascade.

### Critical Keywords

- `LIFO`
- `FIFO`
- `push`
- `pop`
- `enqueue`
- `dequeue`
- `buffering`
- `asynchronous processing`

## 4. Hash Maps / Dictionaries

### Core Theoretical Concepts

**Hash Map**

- A hash map stores key-value pairs and uses a hash function to map a key to an internal bucket or index.
- Average-case lookup, insertion, and deletion are often `O(1)`.
- Worst-case time can degrade if many keys collide.

**Hash Function**

- A hash function converts a key into a numeric representation used for indexing.
- A good hash function distributes keys uniformly to reduce collisions.

**Collision**

- A collision happens when two different keys map to the same bucket.
- Common collision handling strategies are `chaining` and `open addressing`.

**Chaining**

- Chaining stores multiple entries in the same bucket, often using a list or another structure.

**Open Addressing**

- Open addressing stores colliding entries in alternative positions using a probing strategy such as linear probing.

**Rehashing / Resizing**

- As the table fills up, performance degrades.
- Rehashing grows the table and redistributes entries to maintain efficient average lookup.

### Direct Viva Questions & Answers

**Q: Why is hash map lookup usually O(1)?**

- It is usually `O(1)` on average because the hash function directly maps the key to a bucket, avoiding full traversal. However, this depends on good distribution and controlled load factor.

**Q: What is a hash collision?**

- A hash collision happens when different keys produce the same bucket index. It is handled using techniques like chaining or open addressing.

**Q: What is the worst-case complexity of a hash map lookup?**

- The worst case can degrade to `O(n)` if many keys collide into the same bucket or distribution becomes poor.

### Scenario-Based / STAR

**Scenario: Fast User Session Lookup**

- **Situation:** A payment service needs low-latency lookup of session metadata by session ID for each incoming request.
- **Task:** Choose a data structure that supports fast repeated retrieval.
- **Action:** I would use a hash map because key-based lookup is central to the workload. I would also ensure good hashing, capacity planning, and concurrency-safe access if multiple threads are involved.
- **Result:** The service achieves near constant-time average lookup, reducing request overhead and helping maintain low latency.

### Critical Keywords

- `hash map`
- `dictionary`
- `hash function`
- `collision`
- `chaining`
- `open addressing`
- `load factor`
- `rehashing`

## 5. Trees, Heaps, And Graphs

### Core Theoretical Concepts

**Tree**

- A tree is a hierarchical data structure with parent-child relationships and no cycles.
- Common examples include binary trees, binary search trees, heaps, and tries.

**Binary Search Tree**

- In a binary search tree, values in the left subtree are smaller and values in the right subtree are larger.
- Average-case operations can be `O(log n)` if the tree remains balanced.
- In the worst case, an unbalanced tree can degrade to `O(n)`.

**Heap**

- A heap is a specialized tree structure often used for priority queues.
- A `min-heap` gives quick access to the smallest element, and a `max-heap` to the largest.
- Typical insertion and removal are `O(log n)`, while peek is `O(1)`.

**Graph**

- A graph models entities and relationships using nodes and edges.
- Graphs are useful for social connections, network routing, fraud rings, and dependency systems.

### Direct Viva Questions & Answers

**Q: What is a heap used for?**

- A heap is used to implement a priority queue efficiently, where I repeatedly need the highest- or lowest-priority element.

**Q: Why are graphs important in fraud detection?**

- Graphs reveal relational patterns such as shared devices, shared merchants, account linkages, or coordinated attack behavior that may not be visible in isolated transaction records.

**Q: What is the downside of a plain binary search tree?**

- If it becomes unbalanced, lookup and insertion can degrade from `O(log n)` to `O(n)`.

### Scenario-Based / STAR

**Scenario: Detecting Fraud Rings**

- **Situation:** Fraudulent accounts appear unrelated at the transaction level but share devices, IP ranges, and merchant interactions.
- **Task:** Identify coordinated suspicious behavior.
- **Action:** I would model the ecosystem as a graph where nodes represent accounts, devices, or merchants, and edges represent relationships. Then I would analyze connected components, degree anomalies, and suspicious subgraphs.
- **Result:** This reveals fraud rings and coordinated attacks that a simple per-transaction model may miss.

### Critical Keywords

- `tree`
- `binary search tree`
- `balanced`
- `heap`
- `priority queue`
- `graph`
- `node`
- `edge`
- `connected component`

## 6. OOP Pillars

### Core Theoretical Concepts

**Encapsulation**

- Encapsulation means bundling data and the methods that operate on that data inside a class, while restricting direct access to internal state.
- The goal is to protect invariants and reduce unintended misuse.
- Example: a wallet class may expose `credit()` and `debit()` methods instead of allowing arbitrary direct balance mutation.

**Abstraction**

- Abstraction means exposing only essential behavior while hiding implementation details.
- The goal is to reduce complexity for users of the class or interface.
- Example: a payment gateway interface may expose `processPayment()` without revealing network retries, encryption steps, or ledger updates internally.

**Inheritance**

- Inheritance allows one class to derive from another and reuse or extend behavior.
- It models an `is-a` relationship.
- Example: a base `NotificationChannel` class may have derived classes like `SmsChannel` or `EmailChannel`.

**Polymorphism**

- Polymorphism means the same interface can trigger different behavior depending on the concrete implementation.
- Example: calling `send()` on different notification channel objects may route through SMS, email, or push notification logic.

**Composition vs Inheritance**

- In modern design, composition is often preferred when reuse is needed without tight coupling.
- Composition models a `has-a` relationship and is usually more flexible than deep inheritance trees.

### Direct Viva Questions & Answers

**Q: What is encapsulation?**

- Encapsulation is the practice of keeping data and related behavior together and protecting internal state through controlled access. It improves safety, maintainability, and invariants.

**Q: What is abstraction?**

- Abstraction means exposing a clear interface while hiding internal implementation details, so users focus on what a component does rather than how it does it.

**Q: What is polymorphism with a real example?**

- Polymorphism means one interface can have multiple implementations. For example, a `PaymentProcessor` interface can be implemented differently for wallet transfer, bank transfer, or card payment, while the caller uses the same high-level method.

**Q: When is inheritance risky?**

- Inheritance becomes risky when class hierarchies become deep and tightly coupled, making the system harder to change. In many cases, composition is cleaner and safer.

### Scenario-Based / STAR

**Scenario: Unified Payment Processing Interface**

- **Situation:** A platform supports wallet transfers, merchant payments, and bill pay, but each flow has different validation and settlement rules.
- **Task:** Design the service so it is extensible without creating duplicated logic.
- **Action:** I would define a shared abstraction such as `PaymentProcessor`, encapsulate shared validation and audit behavior where appropriate, and use polymorphism so each payment type implements its specific processing logic. I would prefer composition for cross-cutting concerns like logging, fraud checks, and notification handling.
- **Result:** The system becomes easier to extend for new payment channels while keeping business rules organized and maintainable.

### Critical Keywords

- `encapsulation`
- `abstraction`
- `inheritance`
- `polymorphism`
- `interface`
- `implementation`
- `composition`
- `maintainability`

## 7. Additional Programming Topics Worth Revising

### Core Theoretical Concepts

**Recursion**

- Recursion means a function solves a problem by calling itself on smaller subproblems.
- It needs a clear `base case` and a `recursive case`.
- It is elegant for tree traversal and divide-and-conquer problems but can consume stack space.

**Iteration vs Recursion**

- Iteration often uses less overhead.
- Recursion can be more expressive for hierarchical structures.

**Sorting**

- You should verbally know that merge sort and heap sort are `O(n log n)`.
- Quick sort is average `O(n log n)` but worst-case `O(n^2)`.
- Stable sorting preserves the relative order of equal elements.

**Searching**

- Linear search is `O(n)`.
- Binary search is `O(log n)` but requires sorted data.

**Immutability**

- Immutable data reduces accidental side effects and can simplify reasoning in concurrent systems.

### Direct Viva Questions & Answers

**Q: When can you use binary search?**

- Binary search can be used when the data is sorted and random access is available, usually in an array-like structure.

**Q: What is recursion?**

- Recursion is a technique where a function calls itself on a smaller subproblem until a base case stops the process.

**Q: Why does immutability help?**

- Immutability helps because it reduces side effects, makes behavior easier to reason about, and lowers certain concurrency risks.

### Scenario-Based / STAR

**Scenario: Efficient Search In Sorted Merchant Bands**

- **Situation:** A service frequently checks threshold bands against sorted policy ranges.
- **Task:** Make lookups efficient and predictable.
- **Action:** If the data is static and sorted, I would use binary search rather than linear scanning. I would also document the sorted invariant so future updates do not silently break correctness.
- **Result:** The lookup time improves from linear to logarithmic, which helps performance at scale.

### Critical Keywords

- `recursion`
- `base case`
- `binary search`
- `sorted data`
- `stable sort`
- `immutability`
- `divide and conquer`

## 8. High-Scoring Answer Templates

### Template: Data Structure Choice

- `I would choose this structure based on access pattern, update frequency, memory overhead, and concurrency requirements.`
- `The main trade-off is...`
- `At scale, this matters because...`

### Template: Complexity Answer

- `The time complexity is ... because ...`
- `The space complexity is ... because ...`
- `In practice, cache locality or constant factors may also matter.`

### Template: OOP Answer

- `The pillar means...`
- `A simple engineering example is...`
- `Its value is better maintainability, extensibility, or safety.`

## 8. Bangladesh-Specific Engineering Angles

### Core Theoretical Concepts

**Why Local Scale Changes Data Structure Choice**

- In Bangladesh-focused financial systems, engineers often deal with extremely frequent small-value transactions, large user populations, and burst-heavy event periods.
- That means data structures should be chosen for `predictable latency`, `memory efficiency`, and `safe concurrency`, not only theoretical elegance.

**Relevant Local Use Cases**

- `Agent lookup` by ID, region, or risk tier often benefits from hash-based indexing.
- `Recent transaction buffers` for fraud checks or velocity rules often benefit from queues, circular buffers, or sliding window structures.
- `Top-N suspicious accounts or agents` can be maintained efficiently with heaps or priority queues.
- `Merchant and account relationship analysis` can benefit from graphs when searching for suspicious clusters.

**Low-Latency Verbal Framing**

- In a viva, it sounds strong to say that a data structure choice should reflect `read-heavy vs write-heavy workload`, `hot-path latency`, and `peak-time operational behavior`.

### Direct Viva Questions & Answers

**Q: Why do data structure choices matter more at mobile financial service scale?**

- They matter more because even small inefficiencies multiply across millions of requests. At that scale, the wrong structure can increase latency, memory cost, and failure risk during traffic spikes.

**Q: Give a Bangladesh-relevant example where a heap is useful.**

- A heap is useful when ranking the highest-risk accounts, agents, or transactions for prioritized review because it supports efficient access to the top-priority items.

**Q: Where would you use a graph in an MFS platform?**

- I would use a graph for detecting suspicious relationships among accounts, agents, devices, merchants, or phone numbers, especially when coordinated abuse is suspected.

### Scenario-Based / STAR

**Scenario: Eid Traffic Spike And Hot Data Paths**

- **Situation:** During a major festival period, transaction requests increase sharply and a risk service starts showing higher latency.
- **Task:** Improve the hot path without weakening fraud checks.
- **Action:** I would inspect the access pattern, replace repeated scans with indexed lookups, keep the most recent behavioral signals in bounded in-memory structures, and move heavy offline analysis out of the synchronous path.
- **Result:** The service keeps decision latency under control during peak load while preserving essential risk screening.

### Critical Keywords

- `hot path`
- `read-heavy workload`
- `write-heavy workload`
- `sliding window`
- `priority queue`
- `festival traffic spike`
- `predictable latency`

## 9. Bangladesh Interview Add-Ons For Programming

### Core Theoretical Concepts

**OOP In Large Product Teams**

- In companies like bKash, clean abstraction matters because multiple teams may work on payments, onboarding, fraud, notifications, and support systems at the same time.
- Good abstraction reduces coupling between domains and makes controlled change easier.

**Defensive Programming**

- In financial systems, edge cases matter: duplicate requests, missing fields, partial failures, stale caches, and invalid states.
- A strong interview answer can mention validation, idempotency, and explicit failure handling as part of programming maturity.

**Memory-Aware Design**

- On high-volume backends, engineers should think about whether a structure grows unbounded, how eviction works, and whether the design is safe during bursts.

### Direct Viva Questions & Answers

**Q: How would you verbally justify abstraction in a company like bKash?**

- I would say abstraction is important because many services evolve independently. A clear interface lets teams change internal implementation without breaking every dependent service, which improves maintainability and delivery speed.

**Q: What programming mindset is important in financial backends?**

- Defensive programming is important because the system must handle duplicates, invalid input, concurrency issues, and partial failure safely, not just the happy path.

### Scenario-Based / STAR

**Scenario: Duplicate Payment Request Handling**

- **Situation:** A client retries the same payment request because of a timeout, and the backend risks processing it twice.
- **Task:** Design the logic so the system stays safe.
- **Action:** I would treat idempotency as part of the programming design, use fast key-based lookup for request identity, validate state transitions carefully, and isolate payment side effects behind clear abstractions.
- **Result:** The service becomes safer under real network conditions and reduces the chance of duplicate financial impact.

### Critical Keywords

- `defensive programming`
- `idempotency`
- `bounded memory`
- `state transition`
- `service abstraction`
- `duplicate request protection`

## 10. Final Revision Checklist

- Can I explain `O(1)`, `O(log n)`, `O(n)`, and `O(n log n)` quickly?
- Can I compare `array vs linked list` using access and insertion trade-offs?
- Can I explain `stack vs queue` using LIFO and FIFO naturally?
- Can I explain how `hash collisions` are handled?
- Can I define all four `OOP pillars` with a real software example?
- Can I connect data structure choices to performance in a high-volume payments platform?
