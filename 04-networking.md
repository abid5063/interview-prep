# Networking Concepts

This file is optimized for explaining networking clearly in a verbal interview, especially for a secure, high-volume financial system.

## 1. HTTP vs HTTPS

### Core Theoretical Concepts

**HTTP**

- HTTP is the Hypertext Transfer Protocol used for communication between clients and servers at the application layer.
- By itself, HTTP does not provide encryption, integrity protection, or strong identity verification.

**HTTPS**

- HTTPS is HTTP over `TLS`, formerly associated with `SSL`.
- It protects confidentiality, integrity, and server authenticity.
- In a financial platform, HTTPS is mandatory because account data, credentials, and transaction details must not travel in plaintext.

**Why Encryption Matters**

- Without encryption, attackers on the network can read or alter sensitive data.
- Financial systems must protect credentials, personal information, session tokens, and transaction content.

### TLS Handshake Intuition

- The client connects to the server and proposes supported TLS versions and cipher suites.
- The server responds with its certificate and selected cryptographic parameters.
- The client validates the certificate using a trusted certificate authority chain.
- The client and server derive shared session keys.
- After the handshake, application data is encrypted and integrity-protected.

**Important Outcomes Of TLS**

- `Confidentiality`: outsiders cannot easily read the data.
- `Integrity`: tampering can be detected.
- `Authentication`: the client can verify it is talking to the intended server, assuming certificate validation is correct.

### Direct Viva Questions & Answers

**Q: What is the difference between HTTP and HTTPS?**

- HTTP sends application data without transport encryption, while HTTPS uses TLS to provide confidentiality, integrity, and server authentication. For financial systems, HTTPS is essential because sensitive data must never travel in plaintext.

**Q: What happens during the TLS handshake?**

- During the TLS handshake, the client and server negotiate security parameters, the server presents its certificate, the client validates identity, and both sides derive shared session keys for encrypted communication.

**Q: Why is HTTPS mandatory for financial systems?**

- It protects credentials, session tokens, customer data, and transaction information from interception and tampering, and it helps establish trust in the server identity.

### Scenario-Based / STAR

**Scenario: API Security Review**

- **Situation:** A mobile payments API handles authentication, wallet balance requests, and payment initiation.
- **Task:** Explain why transport security cannot be optional.
- **Action:** I would enforce HTTPS with strong TLS configuration, validate certificates correctly, disable weak protocols and ciphers, and ensure sensitive headers and tokens are never exposed over insecure channels.
- **Result:** The API gains confidentiality, integrity, and server authentication, which is fundamental for secure financial communication.

### Critical Keywords

- `HTTP`
- `HTTPS`
- `TLS`
- `certificate`
- `certificate authority`
- `encryption`
- `integrity`
- `authentication`
- `session key`
- `plaintext`

## 2. TCP vs UDP

### Core Theoretical Concepts

**TCP**

- TCP is a connection-oriented transport protocol.
- It provides reliable, ordered, error-checked delivery of bytes.
- It includes retransmission, flow control, and congestion control.

**UDP**

- UDP is a connectionless transport protocol.
- It sends datagrams with minimal overhead.
- It does not guarantee delivery, ordering, or retransmission.

**Trade-off**

- TCP favors reliability and correctness.
- UDP favors low overhead and low latency where occasional loss is acceptable or handled at the application layer.

**Why Financial Transactions Prefer TCP**

- Transaction systems require correctness, ordering where relevant, and reliable delivery.
- A lost or corrupted transaction message is unacceptable.
- TCP reduces transport-level uncertainty and is the default choice for most core transactional communication.

**Why Some Use Cases Prefer UDP**

- Live media, telemetry streams, and real-time metrics may prefer UDP when low latency matters more than perfect delivery and the application can tolerate or handle loss.

### Direct Viva Questions & Answers

**Q: What is the main difference between TCP and UDP?**

- TCP is connection-oriented and provides reliable ordered delivery, while UDP is connectionless and sends datagrams with lower overhead but no delivery guarantees.

**Q: Why would a transaction system use TCP instead of UDP?**

- A transaction system needs reliability, ordering, and retransmission support because lost or out-of-order critical messages can cause incorrect state or financial loss.

**Q: When is UDP appropriate?**

- UDP is appropriate when low latency is more important than guaranteed delivery, such as live audio, video, or certain telemetry use cases.

### Scenario-Based / STAR

**Scenario: Choosing Transport For Core Payment Messages**

- **Situation:** An architecture review compares protocol options for transmitting payment authorization requests between services.
- **Task:** Recommend the transport protocol.
- **Action:** I would recommend TCP-based communication because payment messages require reliable delivery, connection management, and predictable correctness guarantees. I would also combine it with TLS for confidentiality and integrity.
- **Result:** The communication path supports the consistency and security requirements expected in financial systems.

### Critical Keywords

- `TCP`
- `UDP`
- `connection-oriented`
- `connectionless`
- `reliable delivery`
- `ordered delivery`
- `retransmission`
- `flow control`
- `congestion control`
- `datagram`

## 3. OSI Model With Focus On Layers 3, 4, And 7

### Core Theoretical Concepts

**OSI Model Overview**

- The OSI model is a conceptual framework that organizes network communication into layers.
- In interviews, you do not need to recite every detail of all seven layers unless asked, but you should be comfortable with key responsibilities.

**Layer 3: Network Layer**

- The network layer handles logical addressing and routing across networks.
- The key protocol is `IP`.
- Routers operate primarily at this layer.
- Key concern: how packets move from source network to destination network.

**Layer 4: Transport Layer**

- The transport layer provides end-to-end communication between processes.
- Key protocols are `TCP` and `UDP`.
- It handles ports, segmentation, reliability behavior, and flow control depending on protocol.

**Layer 7: Application Layer**

- The application layer is where application protocols such as `HTTP`, `HTTPS`, `DNS`, and `SMTP` operate.
- This is the layer most visible to software engineers building APIs and client-server systems.

**Why These Layers Matter**

- Layer 3 decides where traffic goes.
- Layer 4 decides how data is transported between endpoints.
- Layer 7 defines what the application-level message means.

### Direct Viva Questions & Answers

**Q: What happens at OSI Layer 3?**

- Layer 3 is the network layer. It handles logical addressing and routing, mainly through IP, so packets can travel across interconnected networks.

**Q: What happens at OSI Layer 4?**

- Layer 4 is the transport layer. It provides end-to-end delivery between processes using protocols like TCP and UDP, and it handles ports, segmentation, and reliability behavior.

**Q: What happens at OSI Layer 7?**

- Layer 7 is the application layer, where protocols like HTTP and DNS define the meaning of application-level communication.

### Scenario-Based / STAR

**Scenario: Debugging Service Connectivity**

- **Situation:** A backend API call is failing, and the team needs a structured troubleshooting approach.
- **Task:** Explain how to reason through the stack.
- **Action:** I would separate the problem by layers. At Layer 3, I would check routing and reachability. At Layer 4, I would verify port connectivity and TCP handshake behavior. At Layer 7, I would inspect the actual HTTP request, headers, authentication, and response codes.
- **Result:** This layered approach speeds diagnosis and avoids mixing infrastructure and application issues.

### Critical Keywords

- `OSI model`
- `Layer 3`
- `network layer`
- `IP`
- `routing`
- `Layer 4`
- `transport layer`
- `port`
- `Layer 7`
- `application layer`

## 4. DNS Resolution

### Core Theoretical Concepts

**DNS**

- DNS, or Domain Name System, translates human-readable domain names into IP addresses.
- It acts like the internet's distributed naming system.

**Resolution Flow**

- The client first checks local caches.
- If not found, it asks a recursive resolver, often provided by the operating system, ISP, or enterprise network.
- The resolver may query root servers, then top-level domain servers, then authoritative name servers.
- The final answer returns the IP address, and the result is often cached for future use based on TTL.

**Why DNS Matters**

- Without DNS, users and services would have to remember raw IP addresses.
- DNS failures can make healthy services appear down because names cannot be resolved.

**DNS Caching**

- Caching improves speed and reduces load.
- However, stale cache or TTL behavior can delay propagation of updates.

### Direct Viva Questions & Answers

**Q: What is DNS?**

- DNS is the distributed naming system that resolves domain names into IP addresses so clients can locate servers.

**Q: How does DNS resolution work?**

- The client checks local cache first, then queries a recursive resolver, which may contact root, top-level domain, and authoritative name servers before returning the IP address and caching the result.

**Q: Why is DNS important in production systems?**

- DNS is critical because application connectivity depends on correct name resolution. A DNS issue can break service access even if the servers themselves are healthy.

### Scenario-Based / STAR

**Scenario: Service Appears Down After Infrastructure Change**

- **Situation:** A service migration completes, but some clients still reach the old endpoint while others fail.
- **Task:** Explain a likely networking cause.
- **Action:** I would investigate DNS propagation and caching behavior, verify authoritative records, check TTL values, and confirm whether clients or resolvers are still using stale entries.
- **Result:** The issue can often be traced to DNS cache persistence rather than total service failure, allowing a focused remediation plan.

### Critical Keywords

- `DNS`
- `resolver`
- `cache`
- `TTL`
- `root server`
- `TLD server`
- `authoritative name server`
- `IP address`

## 5. Additional Networking Topics Worth Revising

### Core Theoretical Concepts

**IP Address**

- An IP address identifies a network interface in an IP network.
- IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses.

**Port**

- A port identifies the application endpoint on a host.
- The combination of IP address and port helps direct traffic to the correct service.

**Load Balancer**

- A load balancer distributes traffic across multiple backend instances.
- It improves availability, scalability, and fault tolerance.

**Latency vs Bandwidth**

- Latency is the delay before data transfer begins or completes.
- Bandwidth is the amount of data that can be transferred per unit time.
- A system can have high bandwidth but still suffer from poor latency.

**Timeout And Retry**

- Timeouts prevent indefinite waiting.
- Retries improve resilience but must be used carefully to avoid duplicate operations or retry storms.
- In financial systems, retries should often be combined with idempotency.

### Direct Viva Questions & Answers

**Q: What is the difference between latency and bandwidth?**

- Latency is the delay in communication, while bandwidth is the amount of data that can be transferred over time. Low latency is especially important for interactive and transactional systems.

**Q: Why do retries need caution in payment systems?**

- Retries can duplicate side effects if the operation is not idempotent, so they must be paired with idempotency keys, safe retry policies, and timeout control.

**Q: What does a load balancer do?**

- A load balancer distributes incoming traffic across multiple backend servers to improve scalability and availability.

### Scenario-Based / STAR

**Scenario: Safe Retries For Payment API**

- **Situation:** A client does not receive a response for a payment request because of a transient network issue.
- **Task:** Ensure the client can retry safely without causing double charge behavior.
- **Action:** I would design the API with idempotency keys, enforce request deduplication on the server, use clear timeout policies, and log correlation identifiers for tracing.
- **Result:** Retries become safe, user experience improves, and the system avoids duplicate financial side effects.

### Critical Keywords

- `IP address`
- `port`
- `load balancer`
- `latency`
- `bandwidth`
- `timeout`
- `retry`
- `idempotency`
- `high availability`

## 6. High-Scoring Answer Templates

### Template: Security Protocol Answer

- `HTTP is plaintext at the application level, while HTTPS uses TLS.`
- `TLS gives confidentiality, integrity, and authentication.`
- `That is non-negotiable for financial traffic.`

### Template: Transport Answer

- `TCP prioritizes reliable ordered delivery.`
- `UDP prioritizes lower overhead and lower latency.`
- `For transaction correctness, I would choose TCP.`

### Template: Layered Debugging Answer

- `First I separate the issue by layer.`
- `At Layer 3 I check routing and reachability.`
- `At Layer 4 I check ports and connection behavior.`
- `At Layer 7 I inspect the application protocol and payload.`

## 7. Bangladesh-Specific Networking Angles

### Core Theoretical Concepts

**Why Networking Has A Strong Bangladesh Context**

- A mobile financial service in Bangladesh must work across environments with different signal quality, device capability, and carrier conditions.
- That means networking answers should mention not only protocol theory, but also `resilience under unstable connectivity`, `safe retries`, and `low-latency secure communication`.

**Local Realities Worth Mentioning**

- `Intermittent mobile data` can cause timeout and retry behavior.
- `Shared or low-end devices` increase sensitivity to session handling and API efficiency.
- `Peak event traffic` during festivals, bill deadlines, or salary windows can stress both network edges and backend APIs.
- `Agent-assisted transactions` may happen in environments where connection quality is inconsistent, so graceful retry logic matters.

**What Sounds Strong In A Viva**

- Mention `idempotency`, `timeout strategy`, `backoff`, `connection reliability`, and `user trust`.
- Tie transport and security decisions to `financial correctness`, not only to textbook protocol differences.

### Direct Viva Questions & Answers

**Q: Why are retries dangerous in mobile financial systems?**

- Retries are dangerous because poor connectivity can cause clients to resend the same request, and without idempotency the system may create duplicate side effects such as repeated payment attempts or inconsistent transaction state.

**Q: Why is latency important even when correctness is the top priority?**

- Latency is important because users expect fast confirmation for sensitive financial actions. High delay can reduce trust, trigger repeated taps or retries, and increase operational confusion even if the backend is technically correct.

**Q: What networking issue is especially relevant in a country with variable mobile connectivity?**

- Timeout behavior and safe retry handling are especially relevant because network interruptions can be common, so API design must be resilient without creating duplicate financial actions.

### Scenario-Based / STAR

**Scenario: Intermittent Connectivity During Cash-Out Request**

- **Situation:** A user initiates a transaction in a weak-network area, receives no immediate confirmation, and retries the request.
- **Task:** Prevent duplicate financial processing while maintaining a good customer experience.
- **Action:** I would enforce idempotency keys, correlation IDs, well-defined timeout policies, and server-side request deduplication. I would also ensure the client can query final transaction status rather than blindly resubmitting.
- **Result:** The system remains safe under unstable connectivity and user trust improves because ambiguity is reduced.

### Critical Keywords

- `intermittent connectivity`
- `timeout policy`
- `exponential backoff`
- `idempotency key`
- `request deduplication`
- `transaction status query`

## 8. Bangladesh-Focused Security And Availability Add-Ons

### Core Theoretical Concepts

**API Gateway And Edge Protection**

- In high-scale financial platforms, traffic should often be managed through controlled entry points for authentication, throttling, monitoring, and abuse prevention.
- This becomes more important during public campaigns or fraud bursts.

**Rate Limiting**

- Rate limiting protects the system from abuse, accidental flooding, and bot-driven attacks.
- In a financial context, it also helps preserve availability during unusual spikes.

**Session And Token Safety**

- Since customers often use mobile apps on variable networks, token handling must be secure but also robust against interrupted sessions and re-authentication edge cases.

### Direct Viva Questions & Answers

**Q: Why is rate limiting important for a payments platform?**

- Rate limiting is important because it protects backend capacity, reduces abuse risk, and helps preserve service availability during attack traffic or sudden usage spikes.

**Q: Why should transaction status be queryable after a timeout?**

- Because the user may not know whether the original request succeeded. A status query endpoint reduces blind retries and supports safer recovery from network ambiguity.

### Scenario-Based / STAR

**Scenario: Festival Campaign Traffic Surge**

- **Situation:** A large campaign causes both legitimate traffic spikes and attempted abuse against public APIs.
- **Task:** Keep the platform available and safe.
- **Action:** I would combine load balancing, rate limiting, strong monitoring, caching where appropriate, and clear fallback behavior for non-critical endpoints while preserving secure transaction processing paths.
- **Result:** The platform remains more stable during the surge and is better protected against overload and abuse.

### Critical Keywords

- `API gateway`
- `rate limiting`
- `throttling`
- `availability`
- `abuse prevention`
- `fallback behavior`

## 9. Final Revision Checklist

- Can I explain the `TLS handshake` clearly without going too deep into cryptography math?
- Can I justify `TCP` for payment systems and `UDP` for real-time low-overhead traffic?
- Can I explain `Layer 3`, `Layer 4`, and `Layer 7` in one minute?
- Can I describe the `DNS resolution flow` step by step?
- Can I connect network reliability and security to user trust in a financial platform?
