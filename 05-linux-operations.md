# Basic Linux Commands And Operations

This file prepares you for verbal Linux and production-operations questions. The goal is to describe what a command is used for and when an engineer would reach for it.

## 1. Live Log Monitoring And File Inspection

### Core Theoretical Concepts

**tail**

- `tail` shows the end of a file.
- It is commonly used for recent log lines.
- `tail -f` follows a file in real time, which is useful for live log monitoring during incident response.

**head**

- `head` shows the beginning of a file.
- It is useful when checking headers, config files, or sample content quickly.

**cat**

- `cat` prints file contents to standard output.
- It is simple and fast for small files, but not ideal for very large files.

**less**

- `less` is a pager that allows controlled navigation through large files.
- It is better than dumping huge output directly because it supports scrolling and search.

**grep**

- `grep` searches text using patterns.
- It is one of the most important commands for filtering logs, configs, and diagnostic output.

**find**

- `find` searches for files and directories based on name, type, size, time, or permission conditions.

### Direct Viva Questions & Answers

**Q: How do you monitor logs in real time on Linux?**

- I use `tail -f` on the relevant log file so I can watch new lines as they are appended during runtime.

**Q: When would you use `less` instead of `cat`?**

- I use `less` for large files because it allows scrolling and searching without flooding the terminal, while `cat` is better for smaller files.

**Q: What is `grep` used for?**

- `grep` is used to search for matching text patterns in files or command output, which is essential for log analysis and troubleshooting.

### Scenario-Based / STAR

**Scenario: Investigating Failed Transaction Requests**

- **Situation:** A payments API starts returning intermittent failures, and the operations team needs fast diagnosis.
- **Task:** Inspect recent logs and isolate the failure pattern.
- **Action:** I would start with `tail -f` on the service log, then use `grep` to filter request IDs, error codes, or exception terms. If needed, I would use `less` to inspect surrounding context and `find` to locate rotated or related logs across directories.
- **Result:** This narrows the issue quickly, reduces noise, and helps identify whether the problem is application, network, or dependency related.

### Critical Keywords

- `tail -f`
- `head`
- `cat`
- `less`
- `grep`
- `find`
- `log monitoring`
- `pattern filtering`

## 2. File Permissions And Ownership

### Core Theoretical Concepts

**Permissions Model**

- Linux file permissions are typically described for `user`, `group`, and `others`.
- The common permission types are `read`, `write`, and `execute`.

**chmod**

- `chmod` changes file or directory permissions.
- It can use symbolic notation such as `u+x` or numeric notation such as `755`.

**chown**

- `chown` changes file ownership.
- It can change the user owner, the group owner, or both.

**Why Permissions Matter**

- Permissions enforce least privilege.
- In production systems, weak permissions can expose secrets, scripts, or configuration files to unintended users or processes.

### Direct Viva Questions & Answers

**Q: What does `chmod` do?**

- `chmod` changes file or directory permissions, such as read, write, and execute rights for user, group, and others.

**Q: What does `chown` do?**

- `chown` changes the ownership of a file or directory, including user and optionally group ownership.

**Q: Why are file permissions important in production?**

- They are important because they enforce access control, reduce accidental misuse, and protect sensitive data like keys, certificates, and configuration secrets.

### Scenario-Based / STAR

**Scenario: Secret File Exposed Too Broadly**

- **Situation:** An engineer discovers that a configuration file containing credentials has overly permissive access rights.
- **Task:** Secure the file without disrupting service operation.
- **Action:** I would restrict file permissions using `chmod`, correct ownership with `chown`, verify which service account needs access, and audit similar files to ensure the issue is not repeated elsewhere.
- **Result:** Sensitive data exposure is reduced, operational access remains correct, and the system aligns better with least-privilege principles.

### Critical Keywords

- `permissions`
- `ownership`
- `read`
- `write`
- `execute`
- `chmod`
- `chown`
- `least privilege`

## 3. Process Tracking And System Health

### Core Theoretical Concepts

**ps**

- `ps` shows information about running processes.
- It is useful for checking process IDs, command names, and process state.

**top**

- `top` provides a live view of system activity including CPU usage, memory usage, and active processes.
- It is useful during performance troubleshooting.

**kill**

- `kill` sends a signal to a process.
- It is commonly used to terminate or control misbehaving processes.
- In interviews, it is good to mention that different signals exist and forceful termination should not be the first choice unless necessary.

**df**

- `df` reports disk space usage for file systems.
- It helps identify storage pressure that could break logging, data writes, or deployments.

**free**

- `free` reports memory usage, including available memory and swap behavior.
- It helps diagnose memory pressure.

### Direct Viva Questions & Answers

**Q: How do you check running processes on Linux?**

- I use `ps` for a process snapshot and `top` for a live view of CPU and memory activity.

**Q: What is `kill` used for?**

- `kill` sends a signal to a process, commonly to terminate or control it. I use it carefully because abrupt termination can interrupt important work.

**Q: How do you check disk and memory health quickly?**

- I use `df` for disk space and `free` for memory usage and swap indicators.

### Scenario-Based / STAR

**Scenario: Service Slowdown On Production Host**

- **Situation:** A critical backend service becomes slow, and the host may be under resource pressure.
- **Task:** Perform a quick operating-system-level health check.
- **Action:** I would inspect live process activity with `top`, review targeted process information with `ps`, check memory pressure with `free`, and verify disk capacity with `df`. If a runaway process is identified, I would assess safe termination or escalation.
- **Result:** The team gains rapid visibility into whether the issue is CPU, memory, disk, or process related, enabling faster incident response.

### Critical Keywords

- `ps`
- `top`
- `kill`
- `signal`
- `df`
- `free`
- `CPU utilization`
- `memory pressure`
- `disk usage`

## 4. Additional Linux Topics Worth Revising

### Core Theoretical Concepts

**pwd**

- `pwd` shows the present working directory.

**ls**

- `ls` lists directory contents.
- With options, it can show file details like permissions and ownership.

**cd**

- `cd` changes the current directory.

**cp / mv / rm**

- `cp` copies files.
- `mv` moves or renames files.
- `rm` deletes files.
- In production, deletion should be done carefully because it may be irreversible.

**mkdir**

- `mkdir` creates directories.

**wc**

- `wc` counts lines, words, or bytes, which is useful for quick sanity checks.

**pipe**

- A pipe passes the output of one command as the input to another.
- This is a key Linux productivity pattern.

**redirection**

- Redirection sends output to a file or reads input from a file.

### Direct Viva Questions & Answers

**Q: Why are pipes useful in Linux?**

- Pipes let me combine simple commands into a focused workflow, for example producing output with one command and filtering it with another.

**Q: What is the risk of using `rm` carelessly in production?**

- Careless deletion can remove critical files or logs, so destructive operations should be deliberate and ideally protected by process controls or backups.

**Q: What does `pwd` do?**

- `pwd` prints the current working directory so I know exactly where I am operating.

### Scenario-Based / STAR

**Scenario: Fast Command-Line Triage**

- **Situation:** During an incident, I need to inspect a log directory, count matching errors, and identify the most relevant file quickly.
- **Task:** Use simple Linux commands efficiently.
- **Action:** I would navigate with `cd`, confirm the path with `pwd`, list files with `ls`, locate relevant logs with `find`, and combine outputs with pipes and `grep` for focused filtering.
- **Result:** The terminal workflow stays fast, precise, and reproducible under pressure.

### Critical Keywords

- `pwd`
- `ls`
- `cd`
- `cp`
- `mv`
- `rm`
- `mkdir`
- `pipe`
- `redirection`

## 5. Linux In Production Thinking

### Core Theoretical Concepts

**Observability Mindset**

- Linux commands are often the first layer of operational visibility.
- Engineers use them to validate whether a problem is at the file, process, memory, disk, or log level.

**Least Privilege**

- Production access should be limited to what is necessary.
- Operational convenience should never override security in a financial environment.

**Safe Operations**

- Engineers should prefer inspection before modification.
- Terminating processes, changing permissions, or deleting files should be done with clear intent and impact awareness.

### Direct Viva Questions & Answers

**Q: Why are Linux basics important for software engineers?**

- Linux basics are important because they help engineers inspect logs, understand system health, troubleshoot production issues, and work effectively with servers and containers.

**Q: What is the right mindset during a production incident?**

- The right mindset is to observe first, narrow the hypothesis with evidence, avoid reckless actions, and make changes that are controlled and reversible where possible.

### Scenario-Based / STAR

**Scenario: Incident Response Discipline**

- **Situation:** A payment service shows elevated errors during a release window.
- **Task:** Investigate quickly without causing additional damage.
- **Action:** I would gather evidence from logs and host metrics first, verify whether the issue is resource-related or application-related, and avoid destructive actions until the root cause is clearer.
- **Result:** The response remains disciplined, the blast radius stays small, and remediation becomes evidence-driven rather than reactive.

### Critical Keywords

- `observability`
- `incident response`
- `least privilege`
- `evidence-driven debugging`
- `reversible change`

## 6. High-Scoring Answer Templates

### Template: Command Explanation

- `This command is used to...`
- `I would use it when...`
- `In production, I would combine it with...`

### Template: Troubleshooting Answer

- `First I check logs.`
- `Then I inspect process and resource health.`
- `Then I narrow the issue with filtering and context.`
- `I avoid destructive actions until I have evidence.`

## 6. Bangladesh-Specific Operations Angles

### Core Theoretical Concepts

**Why Linux Basics Matter In A Local MFS Context**

- In Bangladesh, a large mobile financial service must often operate under strong uptime expectations, cost discipline, and burst-heavy real usage patterns.
- Linux knowledge helps engineers diagnose whether an issue comes from logs, process growth, disk pressure, or memory pressure before the user impact spreads further.

**Common Production Situations To Mention**

- `Festival or salary-day traffic` causing sudden log growth and CPU spikes.
- `Background jobs` such as reconciliation or reporting increasing host load.
- `Disk pressure` breaking log writes or alert pipelines.
- `Memory pressure` causing instability in model-serving or API nodes.

**Good Interview Framing**

- Rather than only naming commands, explain the command in an incident-response flow: `observe`, `filter`, `validate`, `act carefully`.

### Direct Viva Questions & Answers

**Q: Why are Linux commands important for an engineer in a company like bKash?**

- They are important because they let me inspect logs, processes, memory, and disk quickly during incidents. That speeds up diagnosis and helps protect transaction reliability in production.

**Q: What is a practical difference between knowing commands and using them well?**

- Knowing commands means memorizing syntax, but using them well means applying them in the right order, filtering noise, and avoiding risky actions before understanding the issue.

**Q: Why is log filtering especially important in high-volume systems?**

- It is important because large systems generate huge amounts of log data, so targeted filtering by request ID, error type, or time window is necessary to find the real signal quickly.

### Scenario-Based / STAR

**Scenario: Agent Transaction Complaints Increase**

- **Situation:** Support reports increased complaints from agent-assisted transactions, but the root cause is unclear.
- **Task:** Perform quick server-side triage.
- **Action:** I would inspect recent service logs with `tail -f`, filter by error markers or correlation IDs with `grep`, review process and resource usage with `top` and `ps`, and check whether disk or memory pressure is contributing using `df` and `free`.
- **Result:** The team can quickly determine whether the issue is application-related, resource-related, or upstream dependency-related.

### Critical Keywords

- `incident triage`
- `correlation ID`
- `time window filtering`
- `resource pressure`
- `production observability`
- `safe operational response`

## 7. Bangladesh-Focused Operational Discipline

### Core Theoretical Concepts

**Host-Level Hygiene**

- In financial environments, engineers should think carefully before changing permissions, killing processes, or deleting files.
- Operational discipline is part of system safety.

**Runbook Thinking**

- Strong teams use repeatable response patterns for common incidents.
- Even when answering verbally, it is impressive to speak in runbook form: `check logs`, `check health`, `check dependencies`, `apply minimal safe action`.

**Evidence Before Action**

- A high-quality answer should show that you do not jump directly to restarting services or killing processes without evidence.

### Direct Viva Questions & Answers

**Q: What is a safe mindset when using Linux in production?**

- The safe mindset is to inspect first, narrow the issue with evidence, avoid destructive actions unless necessary, and keep changes controlled and reversible where possible.

**Q: Why should engineers avoid aggressive process killing during incidents?**

- Because abrupt termination can hide evidence, interrupt in-flight work, and worsen the blast radius if the root cause is not yet understood.

### Scenario-Based / STAR

**Scenario: Log Partition Near Full**

- **Situation:** A host starts failing to write logs reliably because disk utilization is almost full.
- **Task:** Stabilize the host without making the incident worse.
- **Action:** I would confirm disk pressure with `df`, identify large or fast-growing files, preserve necessary evidence, coordinate safe cleanup or rotation actions, and verify that critical services recover properly.
- **Result:** The host regains healthy disk headroom and observability resumes without reckless deletion.

### Critical Keywords

- `runbook`
- `blast radius`
- `safe cleanup`
- `log rotation`
- `reversible action`
- `host hygiene`

## 8. Final Revision Checklist

- Can I explain what `tail -f`, `grep`, and `find` are used for?
- Can I describe `chmod` and `chown` without hesitation?
- Can I explain how to inspect process, CPU, memory, and disk health using `ps`, `top`, `free`, and `df`?
- Can I answer Linux questions in an operational, production-aware way rather than just reciting commands?
