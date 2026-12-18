# Data: The Heart of Technology

## A practical interview pocket guide

Data moves through a connected lifecycle: it is **created, captured, processed, stored, transferred, secured, analyzed, and used**. This guide expands the 26 technology areas in this repository into interview-ready questions, short answers, practical examples, and quick references.

> **How to use it:** Select a topic from the contents, practice answering each question aloud, then use the product examples to explain how the concept appears in a real system. Answers are concise starting points; expand them with trade-offs and a concrete example in an interview.

## Contents

1. [Devices and hardware](#devices)
2. [Operating systems](#operating-systems)
3. [Application ecosystem](#application-ecosystem)
4. [Frontend engineering](#frontend-engineering)
5. [Backend engineering](#backend-engineering)
6. [Databases and storage](#databases-and-storage)
7. [Infrastructure](#infrastructure)
8. [Cloud computing](#cloud-computing)
9. [AI and machine learning](#ai-and-machine-learning)
10. [Quantum computing](#quantum-computing)
11. [DevOps and platform engineering](#devops)
12. [Cybersecurity and privacy](#cybersecurity)
13. [Networks and communication](#networks)
14. [Data engineering](#data-engineering)
15. [Analytics and business intelligence](#analytics)
16. [Multimedia and digital content](#multimedia)
17. [Software testing and quality](#testing)
18. [Observability and monitoring](#observability)
19. [Distributed systems](#distributed-systems)
20. [Software architecture](#software-architecture)
21. [Automation and robotics](#automation)
22. [Blockchain and Web3](#blockchain)
23. [Digital business and e-commerce](#digital-business)
24. [Research and emerging technology](#emerging-technology)
25. [Healthcare technology](#healthcare)
26. [Banking and finance](#banking)

## Product examples used in this guide

| Product or domain | Interview connection |
|---|---|
| Amazon | E-commerce journeys, product catalogs, inventory, payments, recommendations, and delivery data |
| GitHub | Web applications, APIs, source control, collaboration workflows, CI/CD, and developer platforms |
| Netflix | Streaming media, content delivery, recommendations, observability, and resilient distributed services |
| YouTube | Video upload and processing, encoding, storage, search, recommendations, and streaming |
| Google Maps | Location data, routing, geospatial queries, traffic signals, and mobile connectivity |
| Wearables | Sensors, constrained devices, Bluetooth/mobile sync, health signals, privacy, and edge processing |

These are illustrative system-design examples, not claims about the companies' proprietary implementations. The recurring data path is:

```mermaid
flowchart LR
    A[Device or user] --> B[Application / API]
    B --> C[Validate and process]
    C --> D[Database / object storage]
    D --> E[Analytics / ML]
    E --> F[Product decision or user experience]
    B -. telemetry .-> G[Logs, metrics, traces]
    C -. security .-> H[Identity, encryption, privacy]
```

## 1. Devices and hardware
<a id="devices"></a>

**Q1. What is the role of hardware in a data system?**<br>
A. Hardware senses, computes, stores, or transmits data; its capacity and power limits shape the software design.

**Q2. What is the difference between a sensor and an actuator?**<br>
A. A sensor measures the environment; an actuator changes it, such as a motor responding to a controller.

**Q3. Why do wearables process some data on-device?**<br>
A. Local processing can reduce latency, network use, and exposure of sensitive raw sensor readings.

**Q4. What is edge computing?**<br>
A. It performs computation near the data source, useful for low-latency robotics, cameras, and wearable alerts.

**Q5. How do CPU and GPU workloads differ?**<br>
A. CPUs handle varied sequential tasks well; GPUs run many similar operations in parallel, such as image processing.

**Q6. What factors matter when choosing a device?**<br>
A. Workload, memory, connectivity, energy use, reliability, cost, environment, and maintainability.

**Q7. How can a device identify itself securely?**<br>
A. Give it a unique credential, protect keys in hardware where possible, and support rotation and revocation.

**Q8. What is firmware?**<br>
A. Low-level software that controls device hardware; updates need integrity checks and a recovery path.

**Q9. How might a wearable send measurements to an application?**<br>
A. Collect bounded sensor samples, pair with a phone over Bluetooth Low Energy, then sync through an authenticated API.

**Q10. What is an important hardware failure mode?**<br>
A. Sensor drift or battery depletion; detect implausible readings, calibrate, and report device health.

[Back to contents](#contents)

## 2. Operating systems
<a id="operating-systems"></a>

**Q1. What does an operating system do?**<br>
A. It manages hardware resources and provides standard services for processes, memory, files, devices, and networking.

**Q2. What is a process?**<br>
A. A running program with its own execution state and protected address space.

**Q3. How does a thread differ from a process?**<br>
A. Threads share a process's memory and resources, while separate processes have stronger isolation.

**Q4. What is virtual memory?**<br>
A. An abstraction that gives processes address spaces and lets the OS map them to physical memory or disk.

**Q5. Why use a real-time operating system?**<br>
A. When predictable response deadlines matter, such as industrial control or some medical devices.

**Q6. What is a system call?**<br>
A. A controlled request from an application to the OS for a privileged service, such as opening a file.

**Q7. What is the purpose of permissions?**<br>
A. They restrict which users or processes can access files, devices, and system capabilities.

**Q8. How do mobile OS permissions affect wearable applications?**<br>
A. They gate access to sensors, location, and Bluetooth; request only needed permissions and explain their use.

**Q9. What is container isolation compared with a virtual machine?**<br>
A. Containers share the host kernel; virtual machines run guest operating systems on virtualized hardware.

**Q10. How should an application handle OS differences?**<br>
A. Use platform APIs behind clear interfaces, test supported versions, and handle unavailable capabilities explicitly.

[Back to contents](#contents)

## 3. Application ecosystem
<a id="application-ecosystem"></a>

**Q1. What is an application ecosystem?**<br>
A. The applications, services, users, devices, integrations, and policies that work together to deliver capabilities.

**Q2. How do web, mobile, and desktop applications differ?**<br>
A. They differ in deployment, device access, offline behavior, update model, and user interaction patterns.

**Q3. What is SaaS?**<br>
A. Software delivered as a managed service, commonly accessed over a network with subscription or usage-based pricing.

**Q4. What is an API integration?**<br>
A. A defined contract that lets applications exchange requests and responses or publish events.

**Q5. How does GitHub illustrate an application ecosystem?**<br>
A. Repositories, pull requests, APIs, apps, and automation connect developers and their tools.

**Q6. Why separate application components?**<br>
A. Clear boundaries enable independent changes, testing, scaling, and ownership, provided communication complexity stays manageable.

**Q7. What is a user journey?**<br>
A. The sequence of steps a user takes to achieve a goal, including errors and recovery paths.

**Q8. How does an e-commerce application use data?**<br>
A. It connects catalog, search, cart, payment, inventory, and fulfillment events to complete an order.

**Q9. What is an application lifecycle?**<br>
A. Planning, development, testing, release, operation, maintenance, and eventual retirement.

**Q10. What makes an application accessible?**<br>
A. It works for people with different abilities through perceivable content, keyboard operation, clear semantics, and assistive-technology support.

[Back to contents](#contents)

## 4. Frontend engineering
<a id="frontend-engineering"></a>

**Q1. What does frontend engineering cover?**<br>
A. The user-facing application: rendering, interaction, accessibility, state, performance, and communication with services.

**Q2. What roles do HTML, CSS, and JavaScript play?**<br>
A. HTML defines structure, CSS presentation, and JavaScript behavior.

**Q3. What is client-side state?**<br>
A. Data currently needed to render or interact with the interface; keep it minimal and define how it is refreshed.

**Q4. How should a frontend handle API errors?**<br>
A. Show a useful, accessible message, preserve recoverable input, and offer retry only when safe.

**Q5. What is responsive design?**<br>
A. Designing layouts and interactions to adapt to different screen sizes and input methods.

**Q6. How do you improve frontend performance?**<br>
A. Measure first, then reduce unnecessary work, optimize assets, defer noncritical code, and cache appropriately.

**Q7. What is semantic HTML?**<br>
A. Using elements according to their meaning, which improves accessibility, maintainability, and browser behavior.

**Q8. How might a maps interface protect location privacy?**<br>
A. Request location only when needed, explain the purpose, minimize retention, and provide clear controls.

**Q9. What is a component?**<br>
A. A reusable UI unit with a defined interface, behavior, and responsibility.

**Q10. What is an example of a frontend usability check?**<br>
A. Verify a search or checkout flow with keyboard-only navigation, screen-reader labels, loading states, and mobile layouts.

Example: accessible button markup:

```html
<button type="button" aria-label="Pause video">Pause</button>
```

[Back to contents](#contents)

## 5. Backend engineering
<a id="backend-engineering"></a>

**Q1. What is backend engineering?**<br>
A. Building server-side business logic, APIs, data access, integrations, and operational behavior.

**Q2. What makes a good API contract?**<br>
A. Clear resource semantics, validation, stable schemas, authentication, documented errors, and compatibility expectations.

**Q3. What is idempotency?**<br>
A. Repeating an operation with the same key or input has the same intended effect, crucial for payment retries.

**Q4. What is a stateless service?**<br>
A. A service that does not rely on local memory to preserve a user's session between requests.

**Q5. Why validate input on the server?**<br>
A. Clients are untrusted; server validation protects data integrity and enforces business rules consistently.

**Q6. What is a message queue used for?**<br>
A. Decoupling asynchronous work, buffering bursts, and allowing workers to process tasks independently.

**Q7. How do you prevent duplicate order processing?**<br>
A. Use idempotency keys, durable state transitions, and uniqueness constraints around the operation.

**Q8. How would a video application process uploads?**<br>
A. Accept a validated upload, store the original, enqueue transcoding jobs, track status, and publish renditions when ready.

**Q9. What is a timeout?**<br>
A. A bound on waiting for an operation; pair it with cancellation and safe retry behavior.

**Q10. What is graceful degradation?**<br>
A. Keeping core functionality available when a nonessential dependency, such as recommendations, is unavailable.

Example API shape:

```http
POST /v1/orders
Idempotency-Key: 8f4c...
Content-Type: application/json

{"items":[{"sku":"book-42","quantity":1}]}
```

[Back to contents](#contents)

## 6. Databases and storage
<a id="databases-and-storage"></a>

**Q1. When would you choose a relational database?**<br>
A. When structured relationships, transactions, constraints, and expressive queries are important.

**Q2. When might a document store fit?**<br>
A. When records have flexible, aggregate-shaped structures and access patterns suit document retrieval.

**Q3. What is normalization?**<br>
A. Organizing relational data to reduce duplication and update anomalies.

**Q4. What is an index?**<br>
A. An auxiliary structure that speeds selected queries at the cost of storage and write overhead.

**Q5. What does ACID mean?**<br>
A. Atomicity, consistency, isolation, and durability: properties used to reason about reliable transactions.

**Q6. What is object storage suited for?**<br>
A. Durable, scalable storage of files and blobs such as images, video, and backups.

**Q7. What is a data warehouse?**<br>
A. A system optimized for analytical queries over curated, often historical data.

**Q8. What is a data lake?**<br>
A. Storage for large volumes of raw and processed data, with governance needed to keep it discoverable and trustworthy.

**Q9. How would you store video metadata and video bytes?**<br>
A. Store searchable metadata in a database and large media objects in object storage; link them by stable identifiers.

**Q10. What is a backup strategy?**<br>
A. Defined copies, retention, access controls, and regularly tested restoration objectives.

Example schema:

```sql
CREATE TABLE orders (
  order_id TEXT PRIMARY KEY,
  customer_id TEXT NOT NULL,
  status TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL
);
CREATE INDEX orders_customer_created ON orders (customer_id, created_at);
```

[Back to contents](#contents)

## 7. Infrastructure
<a id="infrastructure"></a>

**Q1. What is infrastructure in software systems?**<br>
A. The compute, network, storage, identity, and runtime resources required to build and operate software.

**Q2. What is virtualization?**<br>
A. Abstracting physical resources into isolated logical machines or environments.

**Q3. What is a container?**<br>
A. A packaged application process with its dependencies, isolated using operating-system mechanisms.

**Q4. What is infrastructure as code?**<br>
A. Declarative or programmatic definitions that make infrastructure repeatable, reviewable, and version controlled.

**Q5. What is horizontal scaling?**<br>
A. Adding more instances to handle demand, usually requiring load distribution and shared or externalized state.

**Q6. What is vertical scaling?**<br>
A. Increasing the resources of a single machine; it is simple initially but has capacity limits.

**Q7. What is a load balancer?**<br>
A. A component that distributes requests across healthy service instances.

**Q8. What is capacity planning?**<br>
A. Estimating resource needs from demand, growth, performance targets, and failure scenarios.

**Q9. What infrastructure might a streaming service need?**<br>
A. Ingest, processing, storage, delivery, metadata services, monitoring, and capacity for peak demand.

**Q10. How do you reduce infrastructure risk?**<br>
A. Use least privilege, backups, redundancy, patching, monitoring, and tested recovery procedures.

[Back to contents](#contents)

## 8. Cloud computing
<a id="cloud-computing"></a>

**Q1. What is cloud computing?**<br>
A. On-demand access to managed compute, storage, networking, and platform services over a network.

**Q2. Compare IaaS, PaaS, and SaaS.**<br>
A. They provide progressively more managed layers: infrastructure, application platform, and complete software service.

**Q3. What is serverless computing?**<br>
A. A cloud execution model where the provider manages server provisioning and scaling; applications still have limits and costs.

**Q4. What is autoscaling?**<br>
A. Adjusting capacity based on signals such as workload, while accounting for startup time and cost.

**Q5. What is a cloud region?**<br>
A. A geographic area containing cloud resources; region selection affects latency, resilience, and data residency.

**Q6. What is a managed database?**<br>
A. A database service where the provider handles some operational tasks, while customers retain configuration and data responsibilities.

**Q7. What is a hybrid cloud?**<br>
A. A design that uses both on-premises environments and cloud services.

**Q8. How can cloud costs be controlled?**<br>
A. Tag resources, set budgets, right-size capacity, remove unused resources, and review cost by workload.

**Q9. Why use a content delivery network for video?**<br>
A. It serves cached content closer to viewers, reducing origin load and often improving delivery latency.

**Q10. What is the shared-responsibility model?**<br>
A. The provider secures parts of the cloud platform; the customer remains responsible for configured services, identities, and data.

[Back to contents](#contents)

## 9. AI and machine learning
<a id="ai-and-machine-learning"></a>

**Q1. How does machine learning differ from rule-based software?**<br>
A. ML learns patterns from examples; rule-based software follows explicitly written decision logic.

**Q2. What is supervised learning?**<br>
A. Learning a mapping from labeled examples, such as classifying a review as positive or negative.

**Q3. What is overfitting?**<br>
A. When a model fits training examples but generalizes poorly to new data.

**Q4. Why split training and test data?**<br>
A. To estimate performance on unseen examples and reduce misleading evaluation.

**Q5. What is a feature?**<br>
A. An input representation used by a model to make a prediction.

**Q6. What is a recommendation system?**<br>
A. A system that ranks likely relevant items using signals such as content, context, and interaction history.

**Q7. How could a wearable use ML?**<br>
A. It could classify sensor patterns, but should communicate uncertainty and avoid substituting for clinical diagnosis.

**Q8. What is model drift?**<br>
A. A change in input patterns or relationships that makes model behavior less reliable over time.

**Q9. What is generative AI?**<br>
A. Models that generate new content, such as text, images, audio, or code based on learned patterns and prompts.

**Q10. What should be monitored after model deployment?**<br>
A. Data quality, latency, cost, performance, fairness indicators, safety, and feedback or drift signals.

[Back to contents](#contents)

## 10. Quantum computing
<a id="quantum-computing"></a>

**Q1. What is a qubit?**<br>
A. A quantum system used as a computational unit, represented by a state that can combine basis states.

**Q2. What is superposition?**<br>
A. A quantum state can represent a combination of possible basis outcomes until measurement.

**Q3. What is entanglement?**<br>
A. A quantum correlation between systems that cannot be described as independent states.

**Q4. What is a quantum gate?**<br>
A. An operation that transforms quantum states, analogous in role—but not behavior—to a classical logic operation.

**Q5. What is measurement?**<br>
A. Reading a quantum system produces a classical outcome with probabilities determined by its state.

**Q6. Why are quantum computers not replacements for ordinary computers?**<br>
A. They are specialized, noisy, and useful only for some problem classes; classical systems remain broadly effective.

**Q7. What is quantum error correction?**<br>
A. Encoding information across physical qubits to detect and correct errors in logical computation.

**Q8. What is a quantum algorithm?**<br>
A. A sequence of quantum and classical operations designed for a particular computational problem.

**Q9. What is quantum simulation?**<br>
A. Using a quantum system to model another quantum process, a promising research application.

**Q10. What should an engineer say about quantum ML?**<br>
A. It is an active research area; evaluate concrete benchmarks rather than assuming quantum methods outperform classical ones.

[Back to contents](#contents)

## 11. DevOps and platform engineering
<a id="devops"></a>

**Q1. What is DevOps?**<br>
A. Practices that improve collaboration and automate delivery and operation across software development and operations.

**Q2. What is CI/CD?**<br>
A. Continuous integration validates frequent changes; continuous delivery or deployment automates getting validated changes to users.

**Q3. What is a build pipeline?**<br>
A. Repeatable steps to compile, test, scan, package, and publish software.

**Q4. What is Git used for?**<br>
A. Tracking source changes and enabling collaboration through branches, commits, and merges.

**Q5. What is a deployment rollback?**<br>
A. Returning to a known safe release when a newer deployment causes unacceptable impact.

**Q6. What is a platform team?**<br>
A. A team that provides reusable tools and workflows so product teams can deliver safely with less operational friction.

**Q7. Why use automated tests in a pipeline?**<br>
A. To catch regressions consistently before changes reach users.

**Q8. How does GitHub Actions fit a workflow?**<br>
A. It can run repository workflows such as tests and builds when configured events occur.

**Q9. What is a canary release?**<br>
A. A staged rollout to a small portion of traffic before wider exposure, with health checks and a stop condition.

**Q10. How do you protect CI secrets?**<br>
A. Store secrets in an approved secret manager, scope access, avoid logging them, and rotate them.

[Back to contents](#contents)

## 12. Cybersecurity and privacy
<a id="cybersecurity"></a>

**Q1. What is the CIA triad?**<br>
A. Confidentiality, integrity, and availability: three core goals for protecting information and systems.

**Q2. What is authentication versus authorization?**<br>
A. Authentication verifies identity; authorization determines what that identity may do.

**Q3. What is least privilege?**<br>
A. Granting only the access needed for a role or task, for only as long as needed.

**Q4. What is encryption at rest and in transit?**<br>
A. Protecting stored data and data moving across networks, with keys managed separately and securely.

**Q5. Why hash passwords instead of encrypting them?**<br>
A. Passwords should be stored using a salted, purpose-built password-hashing function, not recoverable encryption.

**Q6. What is multi-factor authentication?**<br>
A. Requiring independent proof types, reducing reliance on a single compromised credential.

**Q7. What is data minimization?**<br>
A. Collecting and retaining only the data necessary for a defined purpose.

**Q8. How should a wearable application handle health data?**<br>
A. Obtain informed consent, minimize collection, restrict access, protect transmission and storage, and honor deletion or export requirements.

**Q9. What is threat modeling?**<br>
A. A structured way to identify assets, trust boundaries, threats, and mitigations before or during design.

**Q10. How do you respond to a security incident?**<br>
A. Follow the response plan: contain, preserve evidence, assess impact, recover safely, notify as required, and learn.

[Back to contents](#contents)

## 13. Networks and communication
<a id="networks"></a>

**Q1. What is DNS?**<br>
A. A naming system that maps domain names to records such as IP addresses.

**Q2. What is the difference between TCP and UDP?**<br>
A. TCP provides ordered, reliable byte-stream delivery; UDP offers datagrams without those guarantees.

**Q3. What is HTTP?**<br>
A. An application protocol for exchanging requests and responses, commonly used by web APIs.

**Q4. What does TLS provide?**<br>
A. Encryption in transit, integrity protection, and server authentication when correctly configured.

**Q5. What is latency?**<br>
A. The time taken for a request or data transfer; measure it across the full path, not only one service.

**Q6. What is bandwidth?**<br>
A. The amount of data a connection can transfer over time.

**Q7. How does Bluetooth Low Energy help wearables?**<br>
A. It enables nearby devices to exchange small amounts of data with low energy use.

**Q8. Why might a maps application cache data?**<br>
A. To improve responsiveness and limited-connectivity behavior, while managing freshness and location sensitivity.

**Q9. What is a network timeout?**<br>
A. A bound that prevents waiting indefinitely when a peer or network path does not respond.

**Q10. How do you debug a connectivity problem?**<br>
A. Check DNS, routing, TLS, endpoint health, client configuration, and measured request/response behavior in order.

[Back to contents](#contents)

## 14. Data engineering
<a id="data-engineering"></a>

**Q1. What is data engineering?**<br>
A. Designing reliable systems that ingest, transform, validate, and deliver data for applications and analysis.

**Q2. What is ETL versus ELT?**<br>
A. ETL transforms before loading; ELT loads first and transforms in the destination platform.

**Q3. What is a data pipeline?**<br>
A. A sequence of repeatable steps that moves and transforms data from producers to consumers.

**Q4. What is streaming data?**<br>
A. Continuously arriving events processed with low delay, often alongside replay and late-event handling.

**Q5. What is batch processing?**<br>
A. Processing a bounded collection of data on a schedule or trigger.

**Q6. What is data quality?**<br>
A. Whether data is accurate, complete, timely, consistent, and fit for its intended use.

**Q7. What is schema evolution?**<br>
A. Changing a data structure over time while managing compatibility between producers and consumers.

**Q8. What is a data lineage?**<br>
A. A trace of where data came from and how it was transformed or used.

**Q9. How might YouTube process uploaded video data?**<br>
A. Validate upload metadata, store source media, queue encoding jobs, verify outputs, and publish searchable metadata.

**Q10. How do you make a pipeline recoverable?**<br>
A. Use checkpoints, idempotent writes, retry limits, dead-letter handling, monitoring, and replayable source data.

Example: validate records before loading:

```python
def valid_event(event: dict) -> bool:
    return (
        isinstance(event.get("event_id"), str)
        and bool(event["event_id"])
        and isinstance(event.get("occurred_at"), str)
        and isinstance(event.get("event_type"), str)
    )
```

[Back to contents](#contents)

## 15. Analytics and business intelligence
<a id="analytics"></a>

**Q1. What is business intelligence?**<br>
A. Practices and tools that turn trusted data into reports and insights for business decisions.

**Q2. What is a KPI?**<br>
A. A measurable indicator tied to an objective, with a defined calculation and accountable owner.

**Q3. What is a dashboard?**<br>
A. A visual summary of selected measures designed to answer recurring questions.

**Q4. What is a dimensional model?**<br>
A. An analytical structure that organizes measurable facts around descriptive dimensions such as time or product.

**Q5. What is cohort analysis?**<br>
A. Comparing groups that share a starting event or characteristic over time.

**Q6. What is the difference between correlation and causation?**<br>
A. Correlation is association; causation requires evidence that a change in one factor produces a change in another.

**Q7. Why define metrics centrally?**<br>
A. Shared definitions prevent teams from making decisions based on inconsistent calculations.

**Q8. How can an e-commerce team measure checkout health?**<br>
A. Track funnel conversion, payment failures, latency, abandonment, and segment differences with consistent definitions.

**Q9. What is an experiment's control group?**<br>
A. A comparison group used to estimate what would have happened without the treatment.

**Q10. How can analytics mislead?**<br>
A. Biased samples, missing data, changed definitions, poor visual scales, or confusing leading indicators with outcomes.

[Back to contents](#contents)

## 16. Multimedia and digital content
<a id="multimedia"></a>

**Q1. What is a codec?**<br>
A. A method for encoding and decoding media, often balancing quality, file size, and compute cost.

**Q2. What is a container format?**<br>
A. A file structure that can hold encoded streams and metadata, such as audio and video tracks.

**Q3. Why transcode video?**<br>
A. To create renditions for different resolutions, bitrates, devices, and network conditions.

**Q4. What is adaptive bitrate streaming?**<br>
A. The player selects among media quality levels as bandwidth and device conditions change.

**Q5. What is a content delivery network?**<br>
A. A distributed network that caches and delivers content closer to users.

**Q6. What is a thumbnail?**<br>
A. A small preview image used to help identify or navigate a larger media asset.

**Q7. How should media metadata be managed?**<br>
A. Store ownership, format, duration, rights, processing status, and stable references with validation and access rules.

**Q8. How does YouTube illustrate media processing?**<br>
A. A video product must coordinate upload, encoding, storage, metadata, playback, and moderation workflows.

**Q9. What is accessibility for video?**<br>
A. Features such as captions, transcripts, audio description where applicable, keyboard controls, and accessible players.

**Q10. What is a common media pipeline bottleneck?**<br>
A. Encoding capacity or storage I/O; measure queue wait, processing time, and delivery performance separately.

[Back to contents](#contents)

## 17. Software testing and quality
<a id="testing"></a>

**Q1. What is unit testing?**<br>
A. Testing a small unit in isolation, usually quickly and with controlled dependencies.

**Q2. What is integration testing?**<br>
A. Checking that components or services work together across a defined boundary.

**Q3. What is end-to-end testing?**<br>
A. Exercising a user workflow through the application stack, typically with higher cost and broader coverage.

**Q4. What is a regression test?**<br>
A. A test that guards against reintroducing a previously fixed defect or breaking existing behavior.

**Q5. What is test-driven development?**<br>
A. A cycle of writing a failing test, implementing the behavior, and refactoring while keeping tests passing.

**Q6. What is a flaky test?**<br>
A. A test that passes and fails inconsistently without relevant code changes, often due to timing or shared state.

**Q7. What is performance testing?**<br>
A. Measuring behavior under expected or stressed workloads, including latency, throughput, and resource use.

**Q8. How would you test a payment retry?**<br>
A. Verify repeated requests with the same idempotency key do not create duplicate charges or orders.

**Q9. How should test data be handled?**<br>
A. Use synthetic or approved masked data, isolate environments, and clean up records after tests.

**Q10. What does quality mean beyond passing tests?**<br>
A. Correctness, usability, accessibility, security, reliability, maintainability, and fitness for user needs.

[Back to contents](#contents)

## 18. Observability and monitoring
<a id="observability"></a>

**Q1. What is observability?**<br>
A. The ability to infer system behavior from emitted signals, especially logs, metrics, and traces.

**Q2. What is a log?**<br>
A. A timestamped record of an event, ideally structured and tied to useful context.

**Q3. What is a metric?**<br>
A. A numerical measurement aggregated over time, such as request latency or error count.

**Q4. What is a distributed trace?**<br>
A. A linked view of work across services for one request or operation.

**Q5. What is an alert?**<br>
A. A notification triggered by a condition that warrants action, ideally tied to user impact and a runbook.

**Q6. What is an SLI?**<br>
A. A service-level indicator: a measured aspect of service behavior, such as successful request rate.

**Q7. What is an SLO?**<br>
A. A target for an SLI over a defined period; it helps balance reliability and delivery speed.

**Q8. How would you monitor a video-processing pipeline?**<br>
A. Track upload failures, queue depth, processing duration, output errors, and playback readiness.

**Q9. What is cardinality in metrics?**<br>
A. The number of distinct label combinations; uncontrolled values can make metrics expensive or unusable.

**Q10. What should not be logged?**<br>
A. Passwords, access tokens, payment secrets, or unnecessary personal and health information.

[Back to contents](#contents)

## 19. Distributed systems
<a id="distributed-systems"></a>

**Q1. What is a distributed system?**<br>
A. Multiple independent computers that communicate to provide a coordinated capability.

**Q2. Why are distributed systems difficult?**<br>
A. Networks fail, messages are delayed or duplicated, clocks differ, and partial failures are normal.

**Q3. What is eventual consistency?**<br>
A. Replicas may temporarily differ but converge if updates stop and synchronization succeeds.

**Q4. What is replication?**<br>
A. Maintaining copies of data or services to improve availability, read capacity, or resilience.

**Q5. What is partitioning?**<br>
A. Dividing data or work among nodes, often to scale, while making key selection and rebalancing important.

**Q6. What is a quorum?**<br>
A. A minimum number of nodes whose agreement or response is required for an operation.

**Q7. Why are retries dangerous?**<br>
A. A timed-out operation may have succeeded; retries can duplicate effects unless operations are idempotent.

**Q8. What is a circuit breaker?**<br>
A. A mechanism that temporarily stops calls to a failing dependency to limit cascading failures.

**Q9. How can a streaming service scale globally?**<br>
A. Combine regional services, replicated metadata where appropriate, and edge delivery for media, with clear consistency choices.

**Q10. What is a saga?**<br>
A. A sequence of local transactions coordinated with compensating actions instead of one long global transaction.

[Back to contents](#contents)

## 20. Software architecture
<a id="software-architecture"></a>

**Q1. What is software architecture?**<br>
A. The important structures, boundaries, and decisions that shape a system's behavior and evolution.

**Q2. What is a monolith?**<br>
A. An application deployed as one unit; it can be modular and is often simpler to operate initially.

**Q3. What is a microservice?**<br>
A. A service organized around a capability and independently deployable, with network and operational costs.

**Q4. When should a team choose microservices?**<br>
A. When independent scaling, ownership, or deployment needs justify the added distributed-systems complexity.

**Q5. What is domain-driven design?**<br>
A. An approach that aligns software models and boundaries with domain concepts and shared language.

**Q6. What is a design pattern?**<br>
A. A reusable solution shape for a recurring design problem, not a rule to apply without context.

**Q7. What is an architectural trade-off?**<br>
A. A choice that improves one quality, such as latency, while affecting another, such as cost or consistency.

**Q8. How would you sketch an Amazon-like order system?**<br>
A. Show client, catalog, cart, order, inventory, payment, and fulfillment boundaries, then trace data and failure paths.

**Q9. What is a bounded context?**<br>
A. A boundary within which a domain model and its language have a specific, consistent meaning.

**Q10. How should architecture decisions be documented?**<br>
A. Record context, options, decision, consequences, and revisit triggers in a concise decision record.

Example: simplified order flow:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Order API
    participant I as Inventory
    participant P as Payment
    participant Q as Event queue
    U->>A: Place order (idempotency key)
    A->>I: Reserve items
    A->>P: Authorize payment
    A->>Q: Publish OrderPlaced
    A-->>U: Order status
```

[Back to contents](#contents)

## 21. Automation and robotics
<a id="automation"></a>

**Q1. What is automation?**<br>
A. Using software or machines to perform repeatable tasks with reduced manual intervention.

**Q2. What is a robot?**<br>
A. A programmable machine that senses, computes, and acts in a physical environment.

**Q3. What is a control loop?**<br>
A. A process that measures system state, compares it with a target, and applies corrective action.

**Q4. What is a programmable logic controller?**<br>
A. An industrial controller designed to operate machinery with reliable, predictable control behavior.

**Q5. What is robotic process automation?**<br>
A. Software that automates repetitive interactions with digital systems, often through user-interface workflows.

**Q6. Why is latency important in robotics?**<br>
A. Delayed sensor or control signals can reduce accuracy or safety in time-sensitive tasks.

**Q7. What is a digital twin?**<br>
A. A digital representation of a physical asset or process that can use operational data for monitoring or simulation.

**Q8. How can data improve manufacturing automation?**<br>
A. Sensor trends can expose defects, downtime patterns, and maintenance needs before failures occur.

**Q9. What is a fail-safe state?**<br>
A. A predefined condition that reduces risk when a fault occurs, such as stopping a machine safely.

**Q10. How should robot behavior be tested?**<br>
A. Validate in simulation and controlled environments, then stage deployment with safety limits and human oversight.

[Back to contents](#contents)

## 22. Blockchain and Web3
<a id="blockchain"></a>

**Q1. What is a blockchain?**<br>
A. A replicated, append-oriented ledger where participants validate ordered records under a consensus protocol.

**Q2. What is a smart contract?**<br>
A. Program logic executed by a blockchain platform, often with public and difficult-to-reverse effects.

**Q3. What is a consensus mechanism?**<br>
A. A protocol that lets participating nodes agree on ledger state and transaction ordering.

**Q4. What is a public key used for?**<br>
A. It can identify an address or verify signatures; the private key must remain protected.

**Q5. What is a token?**<br>
A. A digital record or unit governed by a platform's rules; its meaning and rights depend on the specific system.

**Q6. What are blockchain trade-offs?**<br>
A. Transparency and shared verification may come with throughput, cost, privacy, governance, and energy trade-offs.

**Q7. Why are smart contracts risky?**<br>
A. Bugs can be hard to reverse and may expose assets; use reviews, tests, and limited privileges.

**Q8. Does a blockchain guarantee truthful input data?**<br>
A. No. It can preserve submitted records, but external data still depends on trustworthy sources and processes.

**Q9. What is a decentralized application?**<br>
A. An application that relies on decentralized protocols or contracts for some functionality, often with conventional components too.

**Q10. When is a blockchain unnecessary?**<br>
A. When a trusted database owner and conventional audit controls meet the requirements more simply.

[Back to contents](#contents)

## 23. Digital business and e-commerce
<a id="digital-business"></a>

**Q1. What is e-commerce?**<br>
A. Buying and selling goods or services through digital systems, including catalog, checkout, payment, and fulfillment.

**Q2. What is a conversion funnel?**<br>
A. A sequence of user steps measured to understand where people complete or abandon a goal.

**Q3. What is inventory synchronization?**<br>
A. Keeping available-stock information aligned across sales channels and fulfillment systems.

**Q4. What is a payment gateway?**<br>
A. A service that securely connects a merchant's checkout to payment processing networks.

**Q5. What is ERP?**<br>
A. Enterprise resource planning software that coordinates business processes such as finance, procurement, and inventory.

**Q6. What is CRM?**<br>
A. Customer relationship management software for organizing customer interactions, service, and sales information.

**Q7. How can Amazon illustrate e-commerce system design?**<br>
A. Discuss product discovery, catalog scale, checkout reliability, stock accuracy, recommendations, and delivery tracking.

**Q8. How should an application handle payment failure?**<br>
A. Preserve order context, show a clear status, avoid duplicate charges, and support safe retry or alternate payment.

**Q9. What is supply-chain visibility?**<br>
A. The ability to track goods, events, and constraints across suppliers, warehouses, and delivery.

**Q10. What is a key e-commerce privacy concern?**<br>
A. Collecting and using purchase or behavioral data beyond user expectations or legitimate operational needs.

[Back to contents](#contents)

## 24. Research and emerging technology
<a id="emerging-technology"></a>

**Q1. What is emerging technology?**<br>
A. A technology whose capabilities, adoption, standards, or business impact are still developing.

**Q2. How should a team evaluate a new technology?**<br>
A. Define a real problem, compare alternatives, run a bounded pilot, measure outcomes, and assess risk and operating cost.

**Q3. What is a proof of concept?**<br>
A. A small experiment that tests a specific feasibility assumption, not a production-ready solution.

**Q4. What is a digital twin useful for?**<br>
A. Exploring system state or scenarios using a digital model linked to relevant real-world data.

**Q5. What is spatial computing?**<br>
A. Computing that understands or presents digital content in relation to physical space.

**Q6. What is bioinformatics?**<br>
A. Applying computational and statistical methods to biological data.

**Q7. How do you avoid hype in technology research?**<br>
A. Use reproducible evidence, realistic baselines, independent validation, and explicit limitations.

**Q8. What is a pilot's success criterion?**<br>
A. A measurable outcome and threshold agreed before the experiment, including safety and adoption criteria.

**Q9. Why consider interoperability?**<br>
A. Open interfaces and data formats reduce lock-in and help emerging systems connect with existing workflows.

**Q10. How might wearable technology evolve?**<br>
A. More on-device inference and richer sensors are possible, but battery, privacy, accuracy, and consent remain constraints.

[Back to contents](#contents)

## 25. Healthcare technology
<a id="healthcare"></a>

**Q1. What kinds of data are used in healthcare systems?**<br>
A. Clinical records, observations, prescriptions, medical images, laboratory results, and patient-reported data.

**Q2. Why is healthcare data sensitive?**<br>
A. It can reveal intimate information and may create harm if exposed, misused, or interpreted incorrectly.

**Q3. What is interoperability in healthcare?**<br>
A. Systems exchanging and interpreting health information consistently under agreed technical and semantic standards.

**Q4. What is an electronic health record?**<br>
A. A digital record supporting care workflows and longitudinal patient information.

**Q5. How can wearable data support care?**<br>
A. It may provide trends or patient context, but clinical use needs validation, consent, and appropriate professional interpretation.

**Q6. What is de-identification?**<br>
A. Reducing the link between data and an individual; residual re-identification risk must still be considered.

**Q7. Why maintain audit logs for health records?**<br>
A. To help determine who accessed or changed information and support accountability.

**Q8. How should medical images be stored?**<br>
A. Preserve diagnostic quality and metadata, use controlled access, and support reliable retrieval and retention policies.

**Q9. What is a clinical decision support system?**<br>
A. Software that presents relevant information or recommendations to assist, not automatically replace, clinical judgment.

**Q10. What should guide healthcare software design?**<br>
A. Patient safety, privacy, accessibility, validated workflows, regulatory obligations, and clear responsibility.

[Back to contents](#contents)

## 26. Banking and finance
<a id="banking"></a>

**Q1. What is a financial transaction?**<br>
A. A recorded movement or change in financial value between accounts or parties.

**Q2. What is a ledger?**<br>
A. An ordered record of financial entries used to track balances and support reconciliation.

**Q3. What is reconciliation?**<br>
A. Comparing independent records to identify and resolve mismatches.

**Q4. What is fraud detection?**<br>
A. Identifying suspicious patterns using rules, analytics, or models, with review and false-positive controls.

**Q5. Why is idempotency important in banking APIs?**<br>
A. Network retries must not accidentally create duplicate transfers or charges.

**Q6. What is encryption's role in financial systems?**<br>
A. It helps protect sensitive data in transit and at rest; access control and key management remain essential.

**Q7. What is credit scoring?**<br>
A. Estimating credit risk from permitted information under applicable governance and fairness requirements.

**Q8. What is settlement?**<br>
A. Completing the transfer of funds or assets between parties after a transaction is authorized.

**Q9. How should a banking service handle a partial failure?**<br>
A. Track durable transaction state, reconcile outcomes, avoid blind retries, and provide an auditable recovery process.

**Q10. What are important financial-system quality attributes?**<br>
A. Correctness, security, availability, auditability, recoverability, privacy, and regulatory compliance.

[Back to contents](#contents)

## Quick system-design prompt

**Design a wearable-to-mobile health trend application.** Start by clarifying users, measurements, latency, consent, retention, and safety requirements. Then sketch:

```mermaid
flowchart LR
    S[Wearable sensors] --> E[On-device filtering]
    E -->|Bluetooth LE| M[Mobile application]
    M -->|TLS, authenticated API| I[Ingestion and validation]
    I --> D[(Encrypted data store)]
    D --> A[Trend analysis]
    A --> N[User notification]
    I --> O[Audit and operational telemetry]
```

Discuss missing connectivity, clock differences, duplicate events, battery limits, permissions, deletion, data quality, secure identity, and what the app must **not** claim medically. This example connects hardware, operating systems, applications, networking, data engineering, databases, AI, security, healthcare, testing, and observability.

## Quick coding checklist

- Validate inputs at system boundaries and return actionable errors.
- Make retries safe with idempotency where operations have side effects.
- Keep secrets and personal data out of source code, logs, and test fixtures.
- Test normal, boundary, failure, and recovery paths.
- Measure before optimizing; name the user or business outcome being improved.

## References

Use the official documentation for current product behavior and standards; this guide is a conceptual study aid.

1. [AWS Architecture Center](https://aws.amazon.com/architecture/)
2. [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
3. [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
4. [GitHub Docs](https://docs.github.com/)
5. [GitHub Actions documentation](https://docs.github.com/actions)
6. [Netflix Technology Blog](https://netflixtechblog.com/)
7. [YouTube Data API documentation](https://developers.google.com/youtube/v3)
8. [Google Maps Platform documentation](https://developers.google.com/maps/documentation)
9. [Android sensors overview](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview)
10. [Bluetooth SIG: Bluetooth LE](https://www.bluetooth.com/learn-about-bluetooth/tech-overview/)
11. [MDN Web Docs](https://developer.mozilla.org/)
12. [OWASP Top 10](https://owasp.org/www-project-top-ten/)
13. [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
14. [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
15. [HL7 FHIR](https://www.hl7.org/fhir/)
16. [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)

---

**Core idea:** Data connects devices, software, organizations, and people. The best systems move it with clear purpose, sound engineering, strong protection, and measurable value.
