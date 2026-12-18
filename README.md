# Data: The Heart of Technology

> **A quick pocket guide to 26 connected technology domains, with 260 interview questions and concise answers.**

Data moves through every modern product: it is generated, captured, processed, stored, transferred, secured, analyzed, and used to improve services. This guide connects those stages to **Amazon and e-commerce, YouTube, GitHub, Google Maps, Netflix, and wearable technology**. Examples are illustrative; they do not claim to describe the companies' proprietary systems.

## At a glance

- [Data lifecycle and architecture](#data-lifecycle)
- [How to use this guide](#how-to-use-this-guide)
- [26-topic index](#topic-index)
- [Interview questions and answers](#interview-questions-and-answers)
- [Cross-product design exercise](#cross-product-design-exercise)
- [Code pocket: validate an event](#code-pocket-validate-an-event)
- [References](#references)

## Data lifecycle

```mermaid
flowchart LR
    S[Sources: apps, devices, wearables] --> C[Capture: APIs, events, sensors]
    C --> E[Edge processing and validation]
    E --> I[Ingestion: streams or batches]
    I --> P[Processing and enrichment]
    P --> D[(Operational stores)]
    P --> L[(Lake / warehouse)]
    D --> A[Product APIs and applications]
    L --> BI[Analytics and ML]
    A --> U[Users and business actions]
    BI --> U
    C -. identity, consent, encryption .-> SEC[Security and governance]
    I -. quality, lineage, retention .-> SEC
    D -. access, backup, recovery .-> SEC
    L -. access, backup, recovery .-> SEC
```

### A practical data checklist

For any design, ask: **What is the source? Who owns it? What is the schema? How fresh must it be? How is it validated? Who may access it? How long is it retained? What happens when it is late, duplicated, incorrect, or unavailable?**

## How to use this guide

1. Pick a domain from the [topic index](#topic-index).
2. Practice answering its 10 questions aloud, then add a concrete example and trade-off.
3. Use the product examples to connect concepts across the lifecycle.
4. For system-design interviews, explain requirements, data flow, failure handling, privacy, and measurable outcomes.

## Topic index

1. [Devices and Hardware](#1-devices-and-hardware)
2. [Operating Systems](#2-operating-systems)
3. [Application Ecosystem](#3-application-ecosystem)
4. [Frontend Engineering](#4-frontend-engineering)
5. [Backend Engineering](#5-backend-engineering)
6. [Databases and Storage](#6-databases-and-storage)
7. [Infrastructure](#7-infrastructure)
8. [Cloud Computing](#8-cloud-computing)
9. [AI and Machine Learning](#9-ai-and-machine-learning)
10. [Quantum Computing](#10-quantum-computing)
11. [DevOps and Platform Engineering](#11-devops-and-platform-engineering)
12. [Cybersecurity and Privacy](#12-cybersecurity-and-privacy)
13. [Networking and Communication](#13-networking-and-communication)
14. [Data Engineering](#14-data-engineering)
15. [Analytics and Business Intelligence](#15-analytics-and-business-intelligence)
16. [Multimedia and Digital Content](#16-multimedia-and-digital-content)
17. [Software Testing and Quality](#17-software-testing-and-quality)
18. [Observability and Monitoring](#18-observability-and-monitoring)
19. [Distributed Systems](#19-distributed-systems)
20. [Software Architecture](#20-software-architecture)
21. [Automation and Robotics](#21-automation-and-robotics)
22. [Blockchain and Web3](#22-blockchain-and-web3)
23. [Digital Business and E-commerce](#23-digital-business-and-e-commerce)
24. [Research and Engineering Technology](#24-research-and-engineering-technology)
25. [Healthcare](#25-healthcare)
26. [Banking and Finance](#26-banking-and-finance)

## Interview questions and answers

### 1. Devices and Hardware

1. **Q: What is the role of hardware in a data system?** **A:** Hardware senses, computes, stores, and transmits data; its capacity and reliability constrain the whole system.
2. **Q: What is an IoT sensor?** **A:** A device that measures a physical condition and produces digital readings, often with timestamps and device identifiers.
3. **Q: Why process data at the edge?** **A:** Edge processing reduces latency and bandwidth use and can keep useful functions running during network outages.
4. **Q: What affects sensor-data quality?** **A:** Calibration, placement, sampling frequency, environmental noise, clock accuracy, and device faults all matter.
5. **Q: How do wearables conserve power?** **A:** They duty-cycle sensors, batch transmissions, use low-power radios, and perform only necessary local computation.
6. **Q: What is device telemetry?** **A:** Operational measurements such as battery level, temperature, firmware version, and connection status.
7. **Q: Why give each device a unique identity?** **A:** Identity supports authentication, per-device configuration, audit trails, revocation, and separation of one device's data from another's.
8. **Q: What is an over-the-air update?** **A:** A remotely delivered firmware update; it should be signed, verified, staged, and recoverable if installation fails.
9. **Q: How might hardware shape a Maps-like service?** **A:** Phones and vehicle sensors can produce location observations, while GPS quality, battery, and connectivity affect freshness.
10. **Q: What should be considered before collecting wearable data?** **A:** Collect only needed signals, explain purpose, obtain consent, protect identifiers, and provide deletion or retention controls.

### 2. Operating Systems

1. **Q: What does an operating system do?** **A:** It manages processes, memory, files, devices, networking, and access to hardware resources.
2. **Q: What is the kernel?** **A:** The privileged core that mediates hardware access and provides fundamental services to applications.
3. **Q: How does a process differ from a thread?** **A:** A process has its own execution and resource boundary; threads share a process's memory and resources.
4. **Q: What is a real-time operating system?** **A:** An OS designed to meet timing deadlines predictably, important for control systems and some medical or wearable devices.
5. **Q: Why do mobile OS permissions matter?** **A:** They restrict access to sensitive capabilities such as location, camera, microphone, and health sensors.
6. **Q: What is a file system?** **A:** A method for organizing, naming, storing, and retrieving files on a storage device.
7. **Q: What is virtualization at the OS level?** **A:** Containers isolate applications using shared-kernel mechanisms such as namespaces and resource controls.
8. **Q: How should applications handle OS versions?** **A:** Define supported versions, test critical flows across them, and use capability checks rather than assuming features exist.
9. **Q: What is an OS permission boundary?** **A:** A security rule that limits which processes or users can access resources and data.
10. **Q: Why does clock handling matter for sensor data?** **A:** Correct timestamps enable event ordering and correlation; systems should account for clock drift, time zones, and offline capture.

### 3. Application Ecosystem

1. **Q: What is an application ecosystem?** **A:** The applications, platforms, APIs, integrations, users, and services that work together to deliver capabilities.
2. **Q: How does SaaS differ from desktop software?** **A:** SaaS is centrally hosted and commonly accessed over a network; desktop software is installed and often runs locally.
3. **Q: What is a platform API?** **A:** A documented interface that lets other software use a platform's data or functionality under defined permissions.
4. **Q: Why use a modular application design?** **A:** Modules isolate responsibilities, making features easier to develop, test, scale, and change.
5. **Q: What is interoperability?** **A:** The ability of different systems to exchange data and use it correctly through agreed formats and contracts.
6. **Q: How might an e-commerce app use data?** **A:** It can coordinate catalog, inventory, checkout, payment, fulfillment, and customer-support records.
7. **Q: What is an application lifecycle?** **A:** Planning, development, release, operation, maintenance, and eventual retirement of an application.
8. **Q: Why version APIs?** **A:** Versioning gives clients a controlled migration path when an interface or its behavior changes.
9. **Q: What does a GitHub-like developer platform need to integrate?** **A:** Repositories, identity, webhooks, CI systems, issue tracking, and permission-aware APIs.
10. **Q: What is a product feedback loop?** **A:** Usage signals and user feedback are analyzed, then inform product changes whose outcomes are measured.

### 4. Frontend Engineering

1. **Q: What is frontend engineering?** **A:** Building the user-facing interface and client-side behavior that communicates with services and presents data.
2. **Q: What are HTML, CSS, and JavaScript used for?** **A:** HTML structures content, CSS styles it, and JavaScript adds behavior and interaction.
3. **Q: What is a single-page application?** **A:** An app that updates much of its interface in the browser without full-page navigation for every action.
4. **Q: Why is accessibility important?** **A:** It makes products usable by people with different abilities and often improves clarity and navigation for everyone.
5. **Q: What is responsive design?** **A:** Layout and interaction patterns adapt to screen sizes, input methods, and device capabilities.
6. **Q: How should a frontend handle API errors?** **A:** Show a clear, actionable state, preserve user input where possible, and offer safe retry behavior.
7. **Q: What is client-side validation?** **A:** Immediate input feedback in the interface; the server must still validate because clients are not trusted.
8. **Q: How can a streaming interface reduce perceived latency?** **A:** Render useful content quickly, use placeholders appropriately, and load images or recommendations progressively.
9. **Q: What frontend concerns apply to a Maps-like interface?** **A:** Keep map interactions responsive, communicate location permission clearly, and provide accessible alternatives to visual-only directions.
10. **Q: How should a wearable companion app present health data?** **A:** Use understandable units, timestamps, trends, accessible contrast, and clear limits on what the measurements mean.

### 5. Backend Engineering

1. **Q: What is backend engineering?** **A:** Implementing server-side business rules, APIs, data access, integrations, and operational behavior.
2. **Q: What is an API?** **A:** A defined contract through which software components request data or actions from one another.
3. **Q: What is a stateless service?** **A:** A service that does not rely on local memory to remember a client's prior request, easing horizontal scaling.
4. **Q: When might a monolith be appropriate?** **A:** For a small or cohesive product where simpler deployment and transactions outweigh the need for independent service scaling.
5. **Q: What is a microservice?** **A:** A separately deployable service organized around a bounded capability, with explicit communication and ownership.
6. **Q: Why validate input on the server?** **A:** Server validation protects data integrity and security because clients can be modified or bypassed.
7. **Q: What is idempotency?** **A:** Repeating the same request has the same intended effect, helping safe retries for actions such as payments.
8. **Q: How should an API protect sensitive data?** **A:** Authenticate callers, authorize each resource action, minimize returned fields, and log access appropriately.
9. **Q: What backend pattern can support video processing?** **A:** Accept metadata, store media separately, enqueue transcoding work, and expose processing status through an API.
10. **Q: How can a service support location search?** **A:** Validate coordinates and filters, query a geospatial index, apply access rules, and return bounded results.

### 6. Databases and Storage

1. **Q: How does a relational database organize data?** **A:** It stores structured records in related tables and supports queries and constraints, commonly using SQL.
2. **Q: How does a document database differ?** **A:** It stores flexible, often nested documents, useful when records vary or are retrieved as aggregates.
3. **Q: What is a primary key?** **A:** A field or field set that uniquely identifies a row or record.
4. **Q: What is an index?** **A:** An auxiliary data structure that speeds selected queries at the cost of storage and write overhead.
5. **Q: What does ACID mean?** **A:** Atomicity, consistency, isolation, and durability: properties that help transactions preserve correctness.
6. **Q: What is a data lake?** **A:** A repository for large volumes of data in varied formats, often retained for later processing and exploration.
7. **Q: What is a data warehouse?** **A:** A structured analytical store optimized for consistent reporting and queries across curated datasets.
8. **Q: When is caching useful?** **A:** For frequently requested data where lower latency is valuable and staleness can be bounded or tolerated.
9. **Q: How do you choose storage for video?** **A:** Keep large media objects in durable object storage and store searchable metadata in an appropriate database.
10. **Q: What storage design fits wearable time series?** **A:** Partition by time and device or user, define retention, and support efficient time-window queries with access controls.

### 7. Infrastructure

1. **Q: What is infrastructure in software systems?** **A:** Compute, networks, storage, power, and facilities required to run applications and manage their data.
2. **Q: What is the difference between CPU and RAM?** **A:** CPU executes instructions; RAM provides fast temporary working space for active programs and data.
3. **Q: What is a load balancer?** **A:** A component that distributes requests across healthy targets to improve availability and resource use.
4. **Q: What is a container?** **A:** A packaged application process with its dependencies and isolated resource usage, sharing the host OS kernel.
5. **Q: Why use infrastructure as code?** **A:** It makes infrastructure changes reviewable, repeatable, and easier to reproduce across environments.
6. **Q: What is a data center?** **A:** A facility containing computing, storage, networking, power, cooling, and physical security systems.
7. **Q: What is redundancy?** **A:** Duplicate capacity or components that reduce dependence on a single point of failure.
8. **Q: What is capacity planning?** **A:** Estimating future resource needs from demand, growth, performance goals, and failure scenarios.
9. **Q: How can infrastructure support a video platform?** **A:** Separate media delivery from application APIs and use distributed caching to serve large files efficiently.
10. **Q: What matters for wearable ingestion infrastructure?** **A:** It must absorb bursty reconnections, validate device identity, handle delayed uploads, and protect personal data.

### 8. Cloud Computing

1. **Q: What is cloud computing?** **A:** On-demand access to computing, storage, networking, and managed services over a provider's infrastructure.
2. **Q: What is the shared-responsibility model?** **A:** The provider secures parts of the cloud platform; customers remain responsible for their data, identities, configuration, and workloads.
3. **Q: How do IaaS, PaaS, and SaaS differ?** **A:** They offer increasing levels of managed capability, from virtual infrastructure to application platforms to complete software.
4. **Q: What is serverless computing?** **A:** A model where the provider manages server capacity and execution infrastructure, often scaling in response to events.
5. **Q: What is autoscaling?** **A:** Automatically adjusting capacity based on demand or system signals within configured limits.
6. **Q: What is a cloud region?** **A:** A geographic area containing provider infrastructure; region choice affects latency, resilience, and data residency.
7. **Q: What is a hybrid cloud?** **A:** An architecture that uses both private or on-premises environments and public cloud services.
8. **Q: How should cloud costs be controlled?** **A:** Tag resources, monitor usage, set budgets, right-size capacity, and review data transfer and retention costs.
9. **Q: How might cloud services support an Amazon-like store?** **A:** Managed compute, databases, queues, and object storage can support catalog, order, and fulfillment workloads.
10. **Q: What should be considered before moving health data to cloud?** **A:** Applicable regulations, residency, encryption, access boundaries, auditability, vendor contracts, and recovery requirements.

### 9. AI and Machine Learning

1. **Q: How does machine learning differ from rule-based programming?** **A:** ML learns patterns from examples to make predictions; explicit rules encode behavior directly.
2. **Q: What are supervised and unsupervised learning?** **A:** Supervised learning uses labeled examples; unsupervised learning finds structure in data without target labels.
3. **Q: What is a feature?** **A:** An input variable used by a model, such as a user's recent viewing count or a sensor statistic.
4. **Q: What is overfitting?** **A:** A model fits training examples too closely and performs poorly on unseen data.
5. **Q: What is model drift?** **A:** Model performance changes as real-world data or relationships shift over time.
6. **Q: What is a recommendation system?** **A:** A system that ranks items for a user or context using signals such as preferences and item properties.
7. **Q: How could a video service use ML?** **A:** It could rank candidate videos, detect content characteristics, or forecast demand, with evaluation for quality and fairness.
8. **Q: How could ML support Maps-like routing?** **A:** It can estimate travel times from historical and current signals; routing must handle uncertainty and changing conditions.
9. **Q: What is generative AI?** **A:** Models that generate new content such as text, images, audio, or code based on learned patterns and prompts.
10. **Q: What safeguards are important for wearable-data models?** **A:** Validate data quality, protect consent and privacy, assess bias across groups, and avoid presenting predictions as diagnoses.

### 10. Quantum Computing

1. **Q: What is a qubit?** **A:** A quantum information unit that can be represented as a combination of basis states until measured.
2. **Q: How does a qubit differ from a classical bit?** **A:** A classical bit is 0 or 1; a qubit can encode a quantum state with amplitudes for both basis outcomes.
3. **Q: What is superposition?** **A:** A quantum state can combine multiple basis states, with measurement yielding a probabilistic outcome.
4. **Q: What is entanglement?** **A:** A quantum correlation between systems that cannot be described as independent states.
5. **Q: What is a quantum algorithm?** **A:** A procedure using quantum operations to solve a problem, potentially with advantages for particular workloads.
6. **Q: Is quantum computing a replacement for classical computing?** **A:** No; it is specialized and often depends on classical systems for control, preprocessing, and result analysis.
7. **Q: What is quantum annealing?** **A:** An approach that uses quantum-system behavior to search for low-energy solutions to certain optimization formulations.
8. **Q: Why are quantum computers error-prone?** **A:** Qubits are sensitive to noise and environmental interaction, causing errors in operations and measurements.
9. **Q: Could quantum computing improve every recommendation system?** **A:** No; any claimed benefit must be benchmarked against classical methods on a well-defined task.
10. **Q: What should an engineer know about quantum technology today?** **A:** Understand its limits, use cases, and experimental status; protect data with practical, standards-based security meanwhile.

### 11. DevOps and Platform Engineering

1. **Q: What is DevOps?** **A:** A set of practices that joins development and operations to deliver changes reliably through automation and feedback.
2. **Q: What is CI/CD?** **A:** Continuous integration frequently validates changes; continuous delivery or deployment automates release readiness or production rollout.
3. **Q: What is version control?** **A:** Tracking source and configuration changes so teams can collaborate, review, and reproduce earlier states.
4. **Q: What is a deployment pipeline?** **A:** Automated stages that build, test, scan, package, and release software.
5. **Q: What is a canary release?** **A:** A gradual rollout to a small share of users or infrastructure before broader release.
6. **Q: How does rollback help?** **A:** It restores a known-good version when a release causes unacceptable behavior, while preserving evidence for diagnosis.
7. **Q: What is platform engineering?** **A:** Building supported internal tools and workflows that help product teams ship and operate software consistently.
8. **Q: How does Git support collaboration?** **A:** It records changes and enables branching, merging, review, and traceability across a project.
9. **Q: What should a data pipeline release test?** **A:** Schema compatibility, transformation correctness, data-quality rules, access policy, and safe handling of replayed events.
10. **Q: How can deployment risk be reduced for a wearable service?** **A:** Use staged rollouts, backward-compatible APIs, device-version coverage, and monitored rollback criteria.

### 12. Cybersecurity and Privacy

1. **Q: What is the difference between authentication and authorization?** **A:** Authentication verifies identity; authorization decides what an authenticated identity may do.
2. **Q: What is encryption at rest and in transit?** **A:** It protects stored data and data moving over a network, respectively, against unauthorized disclosure.
3. **Q: What is least privilege?** **A:** Giving identities only the minimum access needed, for only as long as needed.
4. **Q: What is multi-factor authentication?** **A:** Requiring evidence from multiple categories, such as something known and something possessed, to verify a user.
5. **Q: What is threat modeling?** **A:** Systematically identifying assets, trust boundaries, likely threats, and mitigations before or during design.
6. **Q: What is data minimization?** **A:** Collecting and retaining only information needed for a defined purpose.
7. **Q: Why use secret management?** **A:** It avoids embedding credentials in code and supports controlled access, rotation, and auditing.
8. **Q: What is a security incident response plan?** **A:** Defined roles and steps to detect, contain, investigate, recover from, and learn from security events.
9. **Q: What privacy controls matter for location history?** **A:** Clear purpose and consent, limited retention, access controls, deletion options, and protection from overly broad sharing.
10. **Q: How should health data be protected?** **A:** Apply strong identity controls, encryption, audit trails, limited access, retention rules, and relevant legal requirements.

### 13. Networking and Communication

1. **Q: What is DNS?** **A:** The naming system that resolves domain names to network records such as IP addresses.
2. **Q: How do TCP and UDP differ?** **A:** TCP provides ordered, reliable byte delivery; UDP is connectionless and leaves reliability choices to the application.
3. **Q: What is HTTP?** **A:** An application-layer protocol used to exchange requests and responses between clients and servers.
4. **Q: What does HTTPS add?** **A:** TLS encryption and server authentication to HTTP, with optional client authentication.
5. **Q: What is latency?** **A:** The time taken for data or a request to travel between endpoints and be processed.
6. **Q: What is bandwidth?** **A:** The maximum data-transfer capacity of a network connection over time.
7. **Q: What is a CDN?** **A:** A geographically distributed system that caches and delivers content closer to users.
8. **Q: When might WebSockets be useful?** **A:** When an application needs an ongoing, bidirectional connection for timely updates.
9. **Q: How can a wearable send data when offline?** **A:** Buffer locally, attach timestamps and sequence identifiers, then synchronize securely when connectivity returns.
10. **Q: What networking concerns affect video streaming?** **A:** Throughput variation, startup delay, buffering, packet loss, and adaptive quality selection.

### 14. Data Engineering

1. **Q: What is data engineering?** **A:** Designing and operating systems that collect, transform, validate, and deliver data for products and analysis.
2. **Q: How do ETL and ELT differ?** **A:** ETL transforms before loading to a destination; ELT loads raw data first and transforms within the destination.
3. **Q: What is a data pipeline?** **A:** A sequence of ingestion, transformation, validation, and delivery steps with defined dependencies and failure handling.
4. **Q: What is batch processing?** **A:** Processing accumulated records on a schedule or in bounded groups.
5. **Q: What is stream processing?** **A:** Processing events continuously or in small time windows as they arrive.
6. **Q: What is a schema registry used for?** **A:** Tracking event schemas and compatibility rules so producers and consumers can evolve safely.
7. **Q: What is idempotent data processing?** **A:** Reprocessing the same input does not create unintended duplicate effects or inconsistent output.
8. **Q: How should late-arriving events be handled?** **A:** Use event timestamps and a defined lateness policy, such as watermarks, correction windows, or backfills.
9. **Q: What data pipeline might support video recommendations?** **A:** Validate viewing events, enrich them with catalog metadata, aggregate behavioral signals, and publish features for ranking.
10. **Q: What checks suit wearable ingestion?** **A:** Validate device identity, units, ranges, timestamps, duplicates, consent, and missing-data patterns before downstream use.

### 15. Analytics and Business Intelligence

1. **Q: What is business intelligence?** **A:** Using curated data, analysis, and reporting to understand performance and support decisions.
2. **Q: What is a KPI?** **A:** A defined metric tied to an important objective, with an owner, calculation, and review cadence.
3. **Q: How does a dashboard differ from a report?** **A:** A dashboard emphasizes ongoing monitoring; a report often gives a structured view for a period or question.
4. **Q: What is a data dimension?** **A:** A descriptive way to group and filter measures, such as time, product, or region.
5. **Q: What is a measure?** **A:** A numeric value calculated or aggregated, such as orders, viewing minutes, or revenue.
6. **Q: Why define metrics consistently?** **A:** Shared definitions prevent teams from making decisions based on conflicting calculations.
7. **Q: What is cohort analysis?** **A:** Comparing groups that share a starting event or characteristic over time.
8. **Q: How should an experiment be evaluated?** **A:** Define a hypothesis and primary metric, randomize appropriately, assess uncertainty, and monitor guardrail metrics.
9. **Q: What might an Amazon-like retailer measure?** **A:** Conversion, fulfillment time, cancellations, returns, and customer experience, balanced against cost and fairness.
10. **Q: What can wearable analytics show responsibly?** **A:** Trends and data completeness with clear context; avoid implying that a population metric diagnoses an individual.

### 16. Multimedia and Digital Content

1. **Q: What is a codec?** **A:** Software or a method that encodes and decodes media, often balancing quality, file size, and compute.
2. **Q: What is transcoding?** **A:** Converting media into another format, bitrate, resolution, or codec for a device or network.
3. **Q: What is adaptive bitrate streaming?** **A:** Selecting among media quality levels as network conditions and device capability change.
4. **Q: Why store media metadata separately?** **A:** Metadata supports search, permissions, playback, moderation, and lifecycle management without scanning media objects.
5. **Q: What is a thumbnail or preview?** **A:** A smaller visual representation that helps users recognize content before loading the full asset.
6. **Q: How can content be made accessible?** **A:** Provide captions, transcripts, audio description where appropriate, and accessible controls.
7. **Q: What is content delivery caching?** **A:** Temporarily storing popular content near users to reduce origin load and playback delay.
8. **Q: How can content integrity be checked?** **A:** Use checksums or cryptographic hashes to detect accidental changes or verify transferred objects.
9. **Q: What multimedia data supports a YouTube-like product?** **A:** Media files plus titles, creators, captions, permissions, playback events, and moderation decisions.
10. **Q: What special issue arises when wearable devices capture audio or images?** **A:** Users and bystanders need clear indicators, consent-aware controls, and secure handling of recordings.

### 17. Software Testing and Quality

1. **Q: What is a unit test?** **A:** A focused check of a small unit of behavior, commonly isolated from external systems.
2. **Q: What is an integration test?** **A:** A test that checks whether multiple components work together through their real interfaces.
3. **Q: What is an end-to-end test?** **A:** A test that exercises a user-visible workflow across much of the system.
4. **Q: What is regression testing?** **A:** Rechecking existing behavior after changes to detect unintended breakage.
5. **Q: What is load testing?** **A:** Measuring behavior under expected or elevated traffic to assess capacity and performance.
6. **Q: What is a contract test?** **A:** A check that a producer and consumer agree on an interface's requests, responses, and compatibility.
7. **Q: How do test data and production data differ?** **A:** Test data should be controlled and non-sensitive; production data may require strict privacy and access protections.
8. **Q: What is property-based testing?** **A:** Testing general properties over many generated inputs rather than checking only hand-picked examples.
9. **Q: What tests matter for a payment flow?** **A:** Idempotency, authorization, failure recovery, reconciliation, and boundary cases such as duplicate callbacks.
10. **Q: How can sensor pipelines be tested?** **A:** Simulate missing, duplicated, delayed, out-of-range, and out-of-order readings and verify expected handling.

### 18. Observability and Monitoring

1. **Q: What is observability?** **A:** The ability to infer a system's internal state from its outputs, signals, and diagnostic context.
2. **Q: What are logs?** **A:** Timestamped records of events or state changes, ideally structured and useful for investigation.
3. **Q: What are metrics?** **A:** Numeric measurements tracked over time, such as request rate, error rate, or queue depth.
4. **Q: What are distributed traces?** **A:** Linked records of a request's path across services, showing timing and relationships between operations.
5. **Q: What is an SLI?** **A:** A measurable indicator of service behavior, such as successful request proportion or latency.
6. **Q: What is an SLO?** **A:** A target for an SLI over a defined period, used to guide reliability decisions.
7. **Q: What makes an alert useful?** **A:** It signals actionable user or system impact, identifies ownership, and avoids excessive noise.
8. **Q: Why use correlation IDs?** **A:** They connect related logs and traces across services for one transaction or workflow.
9. **Q: What should a video service monitor?** **A:** Playback start time, rebuffering, delivery errors, processing backlogs, and user-facing availability.
10. **Q: What wearable-data signals help detect pipeline issues?** **A:** Ingestion lag, device disconnects, invalid readings, duplicate rates, and synchronization failures.

### 19. Distributed Systems

1. **Q: What is a distributed system?** **A:** Independent networked components that cooperate to provide a service or process data.
2. **Q: What is replication?** **A:** Maintaining copies of data or services to improve availability, read capacity, or recovery.
3. **Q: What is partitioning (sharding)?** **A:** Splitting data across nodes according to a key so work and storage can be distributed.
4. **Q: What is eventual consistency?** **A:** Replicas may temporarily differ but are expected to converge if updates stop and communication recovers.
5. **Q: What is a message queue?** **A:** A buffer that decouples producers from consumers and supports asynchronous work.
6. **Q: Why are retries dangerous without safeguards?** **A:** A timed-out operation may already have succeeded, so retries can duplicate effects unless requests are idempotent.
7. **Q: What is a circuit breaker?** **A:** A pattern that temporarily stops calls to a failing dependency to limit cascading failures.
8. **Q: What is a quorum?** **A:** A threshold of participating replicas or nodes required to accept or confirm an operation.
9. **Q: How might a global map service handle regional failures?** **A:** Use replicated data and routing to healthy regions, while defining consistency and freshness expectations.
10. **Q: How do streaming systems handle duplicate events?** **A:** Use stable event identifiers, deduplication windows, idempotent consumers, or transactional processing where appropriate.

### 20. Software Architecture

1. **Q: What is software architecture?** **A:** The major components, boundaries, interactions, and quality decisions that shape a system.
2. **Q: What is a design pattern?** **A:** A reusable approach to a recurring design problem, not a rule that must always be applied.
3. **Q: What is domain-driven design?** **A:** A method of aligning software boundaries and language with the business domain.
4. **Q: What is separation of concerns?** **A:** Keeping distinct responsibilities apart so changes are easier to understand, test, and contain.
5. **Q: What is an event-driven architecture?** **A:** Components communicate through events that record meaningful facts, often enabling asynchronous reactions.
6. **Q: How do synchronous and asynchronous calls differ?** **A:** Synchronous callers wait for a response; asynchronous work is completed later through messages or callbacks.
7. **Q: What is an architecture trade-off?** **A:** A decision that improves one quality, such as latency, while affecting another, such as cost or consistency.
8. **Q: What is a system's trust boundary?** **A:** A point where data or control crosses between components with different security assumptions.
9. **Q: How would you outline a Netflix-like streaming architecture?** **A:** Separate catalog and identity APIs from media processing and delivery; define caching, resilience, rights, and telemetry.
10. **Q: What should a wearable platform architecture prioritize?** **A:** Secure device onboarding, intermittent connectivity, consent, reliable ingestion, data provenance, and safe user-facing interpretation.

### 21. Automation and Robotics

1. **Q: What is automation?** **A:** Using software or machines to perform repeatable tasks with reduced manual intervention.
2. **Q: What is a robot control loop?** **A:** A cycle that senses the environment, computes a response, acts, and measures the result.
3. **Q: What is RPA?** **A:** Robotic process automation uses software bots to interact with applications and automate routine workflows.
4. **Q: Why is sensor fusion used in robotics?** **A:** Combining sensor inputs can improve estimates when individual sensors are noisy or incomplete.
5. **Q: What is predictive maintenance?** **A:** Using equipment data to estimate failure risk and schedule maintenance before breakdown.
6. **Q: What is a digital twin?** **A:** A digital representation of a physical asset or process that can use operational data for monitoring or simulation.
7. **Q: Why require a human override?** **A:** It supports safe intervention when automation behaves unexpectedly or a situation needs human judgment.
8. **Q: How is robotic performance measured?** **A:** Track task success, cycle time, safety events, downtime, and recovery from exceptions.
9. **Q: How could logistics automation support an online retailer?** **A:** Sensor and inventory data can coordinate routing, picking, sorting, and exception handling.
10. **Q: What makes wearable robotics challenging?** **A:** It must balance sensor accuracy, comfort, power, response time, and safe operation around the wearer.

### 22. Blockchain and Web3

1. **Q: What is a blockchain?** **A:** A replicated ledger where participants agree on an ordered history of records using a consensus protocol.
2. **Q: What is a smart contract?** **A:** Code executed by a blockchain platform that enforces predefined state transitions or rules.
3. **Q: What is a digital signature?** **A:** A cryptographic proof that a message was signed using a corresponding private key.
4. **Q: What is consensus?** **A:** A protocol that lets distributed participants agree on valid updates despite delays or failures.
5. **Q: Why are blockchains not ideal for all data?** **A:** Replication, public visibility, cost, and immutability can conflict with privacy, deletion, and high-throughput needs.
6. **Q: What is a public versus private blockchain?** **A:** Public networks are broadly open to participation; private or permissioned networks restrict who may participate.
7. **Q: What is a wallet?** **A:** Software or hardware that manages keys used to authorize blockchain transactions.
8. **Q: What is an oracle?** **A:** A mechanism that supplies external information to a smart contract, introducing trust and integrity considerations.
9. **Q: How might a ledger help supply-chain traceability?** **A:** It can record signed handoffs, but trustworthy input, access governance, and correction processes remain essential.
10. **Q: Should wearable health records be stored directly on a public chain?** **A:** Generally avoid exposing personal records; keep sensitive data off-chain and carefully assess any privacy-preserving references.

### 23. Digital Business and E-commerce

1. **Q: What is e-commerce?** **A:** Buying and selling products or services through digital systems that coordinate discovery, payment, and fulfillment.
2. **Q: What data belongs in a product catalog?** **A:** Product identifiers, descriptions, attributes, prices, availability, media, and change history.
3. **Q: What is inventory accuracy?** **A:** Agreement between recorded stock and sellable physical or digital inventory.
4. **Q: What is a payment authorization?** **A:** A payment provider's approval to reserve or charge funds under specified conditions.
5. **Q: What is order fulfillment?** **A:** Picking, packing, shipping, delivery, and exception handling after an order is accepted.
6. **Q: How can recommendations help commerce?** **A:** They surface relevant products, but should be evaluated for usefulness, fairness, and unwanted manipulation.
7. **Q: What is customer relationship management (CRM)?** **A:** Processes and software for managing customer interactions, service, and relevant business records.
8. **Q: Why separate order and payment states?** **A:** They change independently and need reconciliation when authorization, capture, refund, or fulfillment fails.
9. **Q: What data could improve delivery estimates?** **A:** Order location, inventory, carrier scans, route conditions, and historical delivery times, with uncertainty communicated.
10. **Q: What is a key Amazon-like marketplace challenge?** **A:** Coordinating many sellers, products, prices, inventory sources, payments, and delivery promises with consistent data.

### 24. Research and Engineering Technology

1. **Q: What is edge computing?** **A:** Processing data near where it is produced to reduce response time, network use, or dependence on centralized services.
2. **Q: What is a digital twin used for?** **A:** Monitoring or simulating an asset using a model connected to operational observations.
3. **Q: What is bioinformatics?** **A:** Applying computation and data analysis to biological information such as sequences or clinical research data.
4. **Q: What is a scientific workflow?** **A:** A reproducible sequence of data preparation, computation, validation, and result capture.
5. **Q: Why is data provenance important in research?** **A:** It records where data came from and how it was transformed, supporting reproducibility and audit.
6. **Q: What is a simulation?** **A:** A computational model that explores system behavior under defined assumptions and inputs.
7. **Q: What is an experimental control?** **A:** A reference condition that helps distinguish an intervention's effect from other influences.
8. **Q: How does high-performance computing help?** **A:** Parallel compute and specialized hardware can accelerate workloads that are too large for ordinary systems.
9. **Q: What research data issue appears in wearable studies?** **A:** Missingness, sensor changes, participant consent, demographic bias, and reproducibility must be handled explicitly.
10. **Q: How should a model result be reported?** **A:** Include method, data limitations, uncertainty, assumptions, and enough detail for independent interpretation.

### 25. Healthcare

1. **Q: Why is healthcare data sensitive?** **A:** It can reveal highly personal conditions and treatment, so inappropriate access may cause serious harm.
2. **Q: What is an electronic health record (EHR)?** **A:** A digital system for managing clinical information such as encounters, medications, and care plans.
3. **Q: What is interoperability in healthcare?** **A:** Exchanging clinical information between systems while preserving meaning, identity, and appropriate permissions.
4. **Q: What is FHIR?** **A:** A healthcare data-exchange standard that defines resources and interfaces for interoperable health information.
5. **Q: Why is patient matching difficult?** **A:** Names and identifiers may be incomplete, duplicated, or inconsistent across organizations.
6. **Q: What is clinical data provenance?** **A:** Recording who or what produced a clinical fact, when, and through which process or device.
7. **Q: How should medical images be stored?** **A:** Preserve diagnostic quality and metadata, control access, and use healthcare imaging standards where applicable.
8. **Q: What is the role of consent?** **A:** Consent communicates and governs permitted uses or sharing, alongside applicable laws and care obligations.
9. **Q: What risks arise from wearable health readings?** **A:** Readings may be noisy or incomplete and should not be treated as clinical diagnoses without validated context.
10. **Q: What safeguards belong in a healthcare analytics pipeline?** **A:** Minimize identifiers, restrict access, audit use, validate transformations, and assess re-identification and bias risks.

### 26. Banking and Finance

1. **Q: What is a financial transaction?** **A:** A recorded movement or commitment of value between accounts or parties with defined status and audit history.
2. **Q: What is a ledger?** **A:** An ordered record of financial entries used to track balances and support reconciliation.
3. **Q: What is reconciliation?** **A:** Comparing records from different systems to identify and resolve mismatches.
4. **Q: What is fraud detection?** **A:** Identifying suspicious activity using rules, analytics, or models while controlling false positives and customer impact.
5. **Q: What is a credit score?** **A:** A model-based estimate of credit risk based on permitted inputs; its use should be explainable and governed.
6. **Q: Why are immutable audit logs valuable?** **A:** They help establish who performed an action and when, supporting investigation and compliance.
7. **Q: What is payment idempotency?** **A:** A repeated payment instruction should not create multiple unintended charges.
8. **Q: What is know-your-customer (KYC)?** **A:** Processes to verify customer identity and assess required risk information under applicable rules.
9. **Q: What data controls should protect account records?** **A:** Strong authentication, least privilege, encryption, monitoring, retention controls, and tested recovery.
10. **Q: How should a financial risk model be monitored?** **A:** Track predictive performance, drift, bias, explainability, data quality, and downstream customer outcomes.

## Cross-product design exercise

**Prompt:** Design a data flow for a service that collects wearable activity, displays a user's history, and optionally generates aggregate insights.

1. **Capture:** The device records timestamped measurements with units, device identity, and consent context.
2. **Buffer and sync:** Keep bounded local data while offline; retry safely with stable event IDs.
3. **Validate:** Check identity, schema, units, ranges, duplicates, and event time at ingestion.
4. **Store:** Separate operational history from de-identified or aggregated analytical data; define retention and deletion paths.
5. **Serve:** Authenticate each request and authorize access to only the relevant user's records.
6. **Analyze:** Document feature definitions, missing-data behavior, bias checks, and uncertainty.
7. **Operate:** Monitor sync lag, data quality, access events, service latency, and deletion completion.
8. **Explain:** Show what was collected, why it is used, and how the user can control or remove it.

The same design questions transfer to other domains: a YouTube-like service handles media and playback events; a GitHub-like platform handles code and collaboration events; a Maps-like product handles location and traffic signals; a Netflix-like service handles catalog, playback, and recommendations; an Amazon-like store handles catalog, orders, and fulfillment.

## Code pocket: validate an event

This small Python example checks required fields and rejects obviously invalid sensor readings before further processing. Production systems should also validate schemas, units, identity, consent, replay behavior, and access policy.

```python
from datetime import datetime


def validate_reading(event: dict) -> bool:
    required = {"device_id", "captured_at", "metric", "value", "unit"}
    if not required.issubset(event):
        return False

    try:
        datetime.fromisoformat(event["captured_at"].replace("Z", "+00:00"))
        value = float(event["value"])
    except (TypeError, ValueError):
        return False

    return bool(event["device_id"]) and value >= 0


reading = {
    "device_id": "wearable-42",
    "captured_at": "2026-01-15T08:30:00Z",
    "metric": "steps",
    "value": 120,
    "unit": "count",
}

if validate_reading(reading):
    print("Ready for downstream processing")
```

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — cloud architecture trade-offs and operational guidance.
- [Google SRE Books](https://sre.google/books/) — reliability engineering, monitoring, and service operations.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — cybersecurity risk-management guidance.
- [YouTube Data API](https://developers.google.com/youtube/v3) — public API concepts and resources for YouTube.
- [GitHub REST API](https://docs.github.com/en/rest) — public API documentation for GitHub.
- [Google Maps Platform documentation](https://developers.google.com/maps/documentation) — Maps Platform products and APIs.
- [Netflix Technology Blog](https://netflixtechblog.com/) — engineering articles published by Netflix.
- [HL7 FHIR](https://hl7.org/fhir/) — healthcare interoperability standard.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — common web application security risks.

---

**Remember:** technology connects through data. Reliable data is not merely collected; it is understood, validated, protected, and used responsibly.
