# Data: The Heart of Technology

## Interview Pocket Guide

A quick, practical guide to 26 technology domains and the role data plays in
each. Use it to review how data is **created, captured, processed, stored,
transferred, secured, analysed, and turned into value**.

> **Scenario note:** Amazon, YouTube, Google Maps, Netflix, GitHub, and wearable
> devices are interview examples. They illustrate common design problems; they
> do not describe the companies' proprietary systems.

## How to use this guide

1. Choose a subject from the [index](#index).
2. Practise each question aloud; use the answer as a concise starting point.
3. Explain trade-offs and assumptions, not only definitions.
4. Apply the [data lifecycle](#data-lifecycle) and [application scenarios](#application-scenarios) to design questions.
5. Follow the [references](#references) for deeper study.

## Index

| # | Domain | # | Domain |
|---:|---|---:|---|
| 1 | [Devices and hardware](#1-devices-and-hardware) | 14 | [Data engineering](#14-data-engineering) |
| 2 | [Operating systems](#2-operating-systems) | 15 | [Analytics and business intelligence](#15-analytics-and-business-intelligence) |
| 3 | [Application ecosystem](#3-application-ecosystem) | 16 | [Multimedia and digital content](#16-multimedia-and-digital-content) |
| 4 | [Frontend engineering](#4-frontend-engineering) | 17 | [Software testing and quality](#17-software-testing-and-quality) |
| 5 | [Backend engineering](#5-backend-engineering) | 18 | [Observability and monitoring](#18-observability-and-monitoring) |
| 6 | [Database and storage](#6-database-and-storage) | 19 | [Distributed systems](#19-distributed-systems) |
| 7 | [Infrastructure](#7-infrastructure) | 20 | [Software architecture](#20-software-architecture) |
| 8 | [Cloud computing](#8-cloud-computing) | 21 | [Automation and robotics](#21-automation-and-robotics) |
| 9 | [AI and machine learning](#9-ai-and-machine-learning) | 22 | [Blockchain and Web3](#22-blockchain-and-web3) |
| 10 | [Quantum computing](#10-quantum-computing) | 23 | [Business and e-commerce](#23-business-and-e-commerce) |
| 11 | [DevOps and platform engineering](#11-devops-and-platform-engineering) | 24 | [Research and emerging technology](#24-research-and-emerging-technology) |
| 12 | [Cybersecurity and privacy](#12-cybersecurity-and-privacy) | 25 | [Healthcare](#25-healthcare) |
| 13 | [Networking and communication](#13-networking-and-communication) | 26 | [Banking and finance](#26-banking-and-finance) |

## Data lifecycle

```mermaid
flowchart LR
    S[People, apps, devices, sensors] --> C[Capture: UI, API, events]
    C --> V[Validate, classify, check consent]
    V --> P[Process: stream or batch]
    P --> O[(Operational data)]
    P --> A[(Analytics data)]
    O --> R[Product response]
    A --> M[Insights and models]
    M --> R
    C -. telemetry .-> T[Logs, metrics, traces]
    V -. protect .-> G[Identity, access, encryption, retention]
    P -. protect .-> G
    O -. protect .-> G
    A -. protect .-> G
```

In system-design interviews, clarify users and requirements first. Estimate
traffic, data size, latency, consistency, retention, privacy, failure handling,
and cost before choosing technologies.

## Application scenarios

| Application | Data and engineering themes |
|---|---|
| **Amazon** | Product catalogue, inventory, orders, payments, recommendations, fulfilment, and reliable commerce workflows. |
| **YouTube** | Video upload and processing, metadata, delivery, playback quality, search, recommendations, and creator analytics. |
| **Google Maps** | Geospatial data, routing, location updates, map tiles, traffic freshness, and location privacy. |
| **Netflix** | Content metadata, streaming quality, playback events, recommendations, and multi-device experiences. |
| **GitHub** | Repositories, commits, issues, access control, webhooks, CI workflows, audit events, and collaboration. |
| **Wearables** | Sensor readings, timestamps, battery and connectivity limits, offline buffering, consent, and health-data protection. |

### Small data-quality example

Normalize incoming sensor events before they enter downstream services. An
event identifier also gives consumers a key for deduplication; production code
should additionally enforce authentication, consent, schema versioning,
retention, and access controls.

```python
from datetime import datetime, timezone


def normalize_reading(event: dict) -> dict:
    required = ("event_id", "device_id", "metric", "value", "recorded_at")
    missing = [key for key in required if key not in event]
    if missing:
        raise ValueError(f"Missing required fields: {', '.join(missing)}")

    value = float(event["value"])
    if value < 0:
        raise ValueError("Reading must not be negative")

    recorded_at = datetime.fromisoformat(
        event["recorded_at"].replace("Z", "+00:00")
    ).astimezone(timezone.utc)

    return {
        "event_id": str(event["event_id"]),
        "device_id": str(event["device_id"]),
        "metric": str(event["metric"]).lower(),
        "value": value,
        "recorded_at": recorded_at.isoformat(),
    }
```

## Interview questions and answers

### 1. Devices and hardware

1. **How do CPU, memory, storage, and network constraints shape an application?**<br>
   **Answer:** They limit compute throughput, working-set size, persistence, and transfer rate; profile the bottleneck and optimize for the target device.
2. **What happens to sensor data between capture and an app displaying it?**<br>
   **Answer:** A sensor samples a signal, firmware encodes it, a local or wireless link transports it, and software validates and renders it.
3. **How would you select sensors for a wearable that measures activity?**<br>
   **Answer:** Match sensor range, accuracy, sampling rate, power use, cost, and environment to validated product requirements.
4. **How do sampling rate and sensor accuracy affect battery life and data quality?**<br>
   **Answer:** Higher sampling can capture more detail but consumes energy and creates more data; select a rate that meets the use case.
5. **How would you buffer readings when a device temporarily loses connectivity?**<br>
   **Answer:** Store timestamped, sequenced events locally, bound storage, retry with backoff, and deduplicate on ingestion.
6. **What is the difference between volatile memory and persistent storage?**<br>
   **Answer:** Volatile memory is fast working space that typically clears on power loss; persistent storage retains data across restarts.
7. **How do thermal limits affect sustained processing on a phone or edge device?**<br>
   **Answer:** Heat may trigger throttling, reducing performance; monitor temperature and shift or defer non-urgent work.
8. **How would you securely pair a phone with an IoT or wearable device?**<br>
   **Answer:** Authenticate both endpoints, use a protected pairing flow, establish encrypted keys, and allow revocation.
9. **What hardware signals would you monitor to diagnose an unreliable device?**<br>
   **Answer:** Track temperature, battery, memory pressure, storage health, radio strength, resets, and sensor error rates.
10. **How would you design a hardware-independent interface for multiple device models?**<br>
   **Answer:** Define a stable capability-based interface and isolate model-specific drivers behind adapters.

### 2. Operating systems

1. **How does an operating system schedule processes and threads?**<br>
   **Answer:** The scheduler allocates CPU time according to policy, priority, and available cores, switching execution as needed.
2. **What is the difference between a process and a thread?**<br>
   **Answer:** A process has an isolated address space; threads within it share memory and resources while executing independently.
3. **How do permissions and isolation protect app data on mobile devices?**<br>
   **Answer:** Sandboxing, user-granted permissions, and per-app identities restrict access to files, sensors, and other apps.
4. **How would you investigate an app that is slow only under memory pressure?**<br>
   **Answer:** Profile allocations, garbage collection, paging, and process kills under realistic load, then reduce or bound memory use.
5. **What work should a mobile app defer when it moves to the background?**<br>
   **Answer:** Defer non-urgent CPU, network, and sensor work, persisting essential state and using platform-approved background tasks.
6. **How do files, sockets, and device drivers expose resources to applications?**<br>
   **Answer:** The OS provides abstractions and system calls that let apps use resources without directly controlling hardware.
7. **What are system calls, and why do applications use them?**<br>
   **Answer:** System calls are controlled entry points from user programs into kernel services such as files, networking, and process control.
8. **How do Linux containers use operating-system isolation primitives?**<br>
   **Answer:** Namespaces isolate views of resources and cgroups limit or account for resource use; containers share the host kernel.
9. **How would you handle differences between iOS, Android, Windows, and Linux?**<br>
   **Answer:** Keep platform-specific code behind well-defined interfaces and test behavior on supported OS versions and devices.
10. **What makes an operating system suitable for a real-time or embedded device?**<br>
   **Answer:** Predictable scheduling, small resource requirements, hardware support, and reliable timing behavior are key considerations.

### 3. Application ecosystem

1. **How do web, mobile, desktop, SaaS, and enterprise applications differ?**<br>
   **Answer:** They differ in delivery, device access, update model, connectivity, tenancy, and operational or compliance needs.
2. **How would you split responsibilities between a client app and backend services?**<br>
   **Answer:** Keep presentation and responsive interaction client-side; enforce authoritative business rules, shared data, and access checks server-side.
3. **What makes a public API different from an internal service interface?**<br>
   **Answer:** Public APIs need stable contracts, documentation, compatibility, abuse controls, and support for external consumers.
4. **How would you design an app that works offline and synchronizes later?**<br>
   **Answer:** Persist local changes, queue operations, define conflict resolution, retry safely, and clearly show synchronization state.
5. **How do app stores and browser delivery affect release and rollback strategies?**<br>
   **Answer:** Web releases can be rolled back centrally; installed apps may remain on older versions, so APIs must support compatibility.
6. **What does multi-tenancy mean, and how can tenant data be isolated?**<br>
   **Answer:** Multiple customers share a service; enforce tenant-scoped authorization and use suitable logical or physical data boundaries.
7. **How would an Amazon-style checkout coordinate catalogue, inventory, and payment?**<br>
   **Answer:** Validate price and stock, reserve inventory, authorize payment, persist an order, and compensate or release reservations on failure.
8. **How would a GitHub-style product expose integrations without granting excess access?**<br>
   **Answer:** Use scoped permissions, explicit installation consent, short-lived credentials where possible, and auditable revocation.
9. **How do accessibility and localization requirements change application design?**<br>
   **Answer:** Provide semantic controls, keyboard and assistive-technology support, translatable text, and layouts that adapt to language and locale.
10. **Which product and reliability metrics would you use to evaluate an application?**<br>
   **Answer:** Combine task completion and engagement measures with latency, availability, error rates, accessibility, and user feedback.

### 4. Frontend engineering

1. **How does a browser turn HTML, CSS, and JavaScript into a rendered page?**<br>
   **Answer:** It parses markup and styles, builds render structures, runs scripts, lays out elements, and paints pixels.
2. **How would you keep a product listing responsive while data is loading?**<br>
   **Answer:** Render a stable shell or skeleton, fetch asynchronously, paginate or virtualize large lists, and handle errors and empty states.
3. **When would you use client-side rendering, server-side rendering, or static generation?**<br>
   **Answer:** Choose based on interactivity, SEO, freshness, latency, hosting cost, and whether content can be generated ahead of time.
4. **How do you manage state shared by multiple UI components?**<br>
   **Answer:** Keep state near its consumers, derive values where possible, and use a shared store or context only for genuinely shared state.
5. **How do you make a search or video interface accessible to keyboard and screen-reader users?**<br>
   **Answer:** Use semantic controls, visible focus, labels, keyboard operation, captions, and announcements for meaningful dynamic updates.
6. **What are debouncing and throttling, and when would you use each?**<br>
   **Answer:** Debouncing waits for activity to pause; throttling limits execution frequency, useful for search input and scroll events respectively.
7. **How should a frontend handle API errors, retries, and stale data?**<br>
   **Answer:** Show clear state, retry only safe operations with limits, retain useful cached data, and indicate its freshness.
8. **How would you safely display user-generated content such as repository comments?**<br>
   **Answer:** Escape or sanitize untrusted content, avoid unsafe HTML execution, and apply server-side validation and content policies.
9. **What techniques help optimize large images or video previews?**<br>
   **Answer:** Resize and compress assets, choose modern formats, lazy-load offscreen content, and serve through a suitable CDN.
10. **How would you test a map or streaming interface across browsers and screen sizes?**<br>
   **Answer:** Combine component tests, browser automation, responsive viewports, accessibility checks, and representative network conditions.

### 5. Backend engineering

1. **What responsibilities belong in an API service versus a background worker?**<br>
   **Answer:** APIs handle bounded request-response work; workers process long-running or asynchronous tasks from durable queues.
2. **How would you design a versioned REST API for creating and retrieving orders?**<br>
   **Answer:** Define resource-oriented endpoints, schemas, status codes, authorization, validation, pagination, and a safe versioning policy.
3. **When would you choose REST, GraphQL, or gRPC?**<br>
   **Answer:** Choose REST for resource APIs, GraphQL for client-shaped queries, and gRPC for typed, efficient service-to-service communication.
4. **How do authentication and authorization differ in a backend?**<br>
   **Answer:** Authentication establishes who or what is calling; authorization checks what that identity may do.
5. **How would you make a payment or order endpoint safe to retry?**<br>
   **Answer:** Accept an idempotency key, persist its result with the operation, and return the same outcome for duplicate requests.
6. **How should a service validate input and return useful errors?**<br>
   **Answer:** Validate types, bounds, and business rules at the boundary, then return consistent errors without exposing sensitive internals.
7. **What are the trade-offs between a monolith and microservices?**<br>
   **Answer:** A monolith simplifies deployment and transactions; microservices enable independent ownership but add network and operational complexity.
8. **How would you process a YouTube-like video upload asynchronously?**<br>
   **Answer:** Accept and verify the upload, store the source safely, enqueue processing, track job status, and publish validated renditions.
9. **How do connection pools and timeouts affect service reliability?**<br>
   **Answer:** Pools bound concurrent connections; timeouts cap waiting and help prevent resource exhaustion and cascading delays.
10. **Which backend metrics would reveal slow or failing requests?**<br>
   **Answer:** Track request rate, latency percentiles, error rate, saturation, dependency health, and queue depth.

### 6. Database and storage

1. **When would you choose a relational database, document store, key-value store, or object storage?**<br>
   **Answer:** Match the store to query patterns, relationships, consistency needs, data shape, and whether values are large binary objects.
2. **What do atomicity, consistency, isolation, and durability mean?**<br>
   **Answer:** ACID describes all-or-nothing changes, valid state, concurrent transaction isolation, and persistence after commit.
3. **How do indexes improve reads, and what costs do they introduce?**<br>
   **Answer:** Indexes speed selected lookups but consume storage and add write, maintenance, and planning costs.
4. **How would you model products, inventory, and orders for e-commerce?**<br>
   **Answer:** Separate product descriptions, stock by fulfilment location, and immutable order-line snapshots linked by stable identifiers.
5. **What is the difference between a primary key and a secondary index?**<br>
   **Answer:** A primary key uniquely identifies a row or record; secondary indexes accelerate other access paths.
6. **How do replication and backups address different failure scenarios?**<br>
   **Answer:** Replication improves availability and read capacity; backups provide recoverable historical copies after deletion or corruption.
7. **What consistency guarantees matter when updating a user's settings?**<br>
   **Answer:** Users generally expect read-your-writes behavior; define conflict handling for concurrent updates and replicas.
8. **How would you store large video files and searchable metadata?**<br>
   **Answer:** Store media as durable objects and keep searchable metadata and object references in a database or index.
9. **What data would you partition, and how would you choose a partition key?**<br>
   **Answer:** Partition large or high-throughput datasets using a key that distributes load while supporting common queries.
10. **How do retention, deletion, and data residency affect storage design?**<br>
   **Answer:** They determine data location, lifecycle policies, backup expiry, deletion propagation, and auditable access controls.

### 7. Infrastructure

1. **How do compute, memory, storage, and network capacity affect performance?**<br>
   **Answer:** A shortage in any resource can become a bottleneck; measure utilization and saturation under representative traffic.
2. **What is the role of a load balancer?**<br>
   **Answer:** It distributes requests among healthy targets and can provide health checks, TLS termination, and routing.
3. **How would you estimate capacity for a service with predictable traffic peaks?**<br>
   **Answer:** Measure per-request resource use, forecast peak concurrency, include headroom, and validate estimates with load tests.
4. **What do containers provide compared with virtual machines?**<br>
   **Answer:** Containers package processes with dependencies while sharing a host kernel; VMs virtualize hardware and run separate kernels.
5. **How do DNS, firewalls, and subnets contribute to infrastructure?**<br>
   **Answer:** DNS maps names to endpoints, firewalls control traffic, and subnets organize address space and network boundaries.
6. **What is a content delivery network, and when does it help?**<br>
   **Answer:** A CDN caches content near users, reducing latency and origin load for cacheable assets such as video segments.
7. **How would you plan redundancy across availability zones?**<br>
   **Answer:** Deploy independent capacity across zones, avoid shared single points of failure, and test failover behavior.
8. **What is the difference between horizontal and vertical scaling?**<br>
   **Answer:** Vertical scaling increases one machine's capacity; horizontal scaling adds machines and requires distributing work.
9. **How do infrastructure changes affect backup and disaster-recovery plans?**<br>
   **Answer:** Reassess dependencies, recovery objectives, data protection, failover steps, and restore tests after each significant change.
10. **Which infrastructure costs would you track for a video-streaming service?**<br>
   **Answer:** Track compute, storage, CDN egress, transcoding, network transfer, observability, and idle capacity.

### 8. Cloud computing

1. **How do IaaS, PaaS, and SaaS differ?**<br>
   **Answer:** IaaS provides virtualized infrastructure, PaaS managed application platforms, and SaaS a complete hosted application.
2. **When might a managed database be preferable to operating one yourself?**<br>
   **Answer:** Prefer managed service when its availability, backup, patching, and scaling features outweigh its cost and control limits.
3. **What are the benefits and limitations of serverless computing?**<br>
   **Answer:** It reduces server operations and scales on demand, but introduces execution limits, cold starts, and platform-specific constraints.
4. **How would you design a cloud deployment for an API with uneven demand?**<br>
   **Answer:** Use stateless instances, autoscaling, queues for bursts, managed persistence, and scaling limits informed by load tests.
5. **What is the shared-responsibility model in cloud security?**<br>
   **Answer:** The provider secures the cloud infrastructure; the customer remains responsible for configured workloads, identities, and data.
6. **How do regions and availability zones affect latency and resilience?**<br>
   **Answer:** Regions influence geographic latency and data location; zones provide isolated deployment locations within a region.
7. **What controls help prevent accidental exposure of cloud object storage?**<br>
   **Answer:** Block public access by default, apply least privilege, encrypt data, audit policy changes, and alert on exposure.
8. **How would you monitor cloud costs without compromising reliability?**<br>
   **Answer:** Attribute spend with budgets and tags, identify waste, and evaluate savings against service objectives and redundancy requirements.
9. **When could hybrid or edge computing suit wearable devices?**<br>
   **Answer:** Local or edge processing helps when connectivity is intermittent, latency matters, or transmitting raw data is undesirable.
10. **How would you approach portability and avoid unnecessary cloud lock-in?**<br>
   **Answer:** Use portable interfaces where valuable, document service dependencies, and accept managed-service lock-in when its benefits justify it.

### 9. AI and machine learning

1. **How do supervised, unsupervised, and reinforcement learning differ?**<br>
   **Answer:** Supervised learning uses labeled examples, unsupervised learning finds structure without labels, and reinforcement learning optimizes rewards through actions.
2. **What data is needed to train and evaluate a recommendation model?**<br>
   **Answer:** Use consented interaction and item data with timestamps, contextual features, and a representative, leakage-free evaluation set.
3. **How would you measure relevance in a Netflix-style recommendation scenario?**<br>
   **Answer:** Combine offline ranking metrics with controlled online measures such as qualified engagement, satisfaction, and diversity.
4. **What are precision, recall, and their trade-off?**<br>
   **Answer:** Precision measures the fraction of predicted positives that are correct; recall measures the fraction of actual positives found.
5. **How can data leakage create misleading evaluation results?**<br>
   **Answer:** Leakage exposes training to information unavailable at prediction time, inflating scores that fail in real use.
6. **How would you detect model drift after deployment?**<br>
   **Answer:** Monitor input distributions, prediction behavior, delayed outcome metrics, and performance across relevant user groups.
7. **What is the difference between model training and inference?**<br>
   **Answer:** Training fits model parameters from data; inference uses a fitted model to produce predictions.
8. **How would you explain an AI-generated result to a user?**<br>
   **Answer:** Provide a useful rationale or source, communicate uncertainty, and offer correction or feedback where appropriate.
9. **What privacy and fairness risks can arise from location or wearable data?**<br>
   **Answer:** Sensitive traits may be inferred or groups treated unequally; minimize data, assess disparities, and apply consent and access controls.
10. **When is a rules-based approach preferable to machine learning?**<br>
   **Answer:** Use rules when requirements are stable, outcomes must be explicit, data is limited, or a transparent baseline is sufficient.

### 10. Quantum computing

1. **How does a qubit differ from a classical bit?**<br>
   **Answer:** A classical bit is 0 or 1; a qubit can be in a quantum state whose measurement yields probabilistic outcomes.
2. **What does superposition mean, and what does it not imply?**<br>
   **Answer:** A state combines basis-state amplitudes; it does not mean a quantum computer simply evaluates every answer and reveals them all.
3. **How does measurement affect a quantum state?**<br>
   **Answer:** Measurement produces an outcome according to probabilities and generally changes the state being measured.
4. **What is quantum entanglement?**<br>
   **Answer:** It is a joint quantum state with correlations that cannot be described as independent states of its parts.
5. **What kinds of problems are explored for quantum algorithms?**<br>
   **Answer:** Research includes simulation of quantum systems, factoring, search, and optimization, with practical advantage still problem-dependent.
6. **Why are quantum computers sensitive to noise and decoherence?**<br>
   **Answer:** Interactions with the environment disturb fragile quantum states, introducing errors before useful computation completes.
7. **How does a quantum gate differ from a classical logic gate?**<br>
   **Answer:** Quantum gates transform quantum states, typically reversibly; classical gates operate on classical bit values.
8. **How can classical computers simulate small quantum circuits?**<br>
   **Answer:** They represent and update the circuit's state mathematically, but required resources grow rapidly with qubit count.
9. **Why is quantum computing not a general replacement for classical computing?**<br>
   **Answer:** Only particular algorithms may gain an advantage, and quantum hardware remains specialized and error-prone.
10. **How would you assess a business quantum-computing use case?**<br>
   **Answer:** Define a measurable workload, compare against strong classical baselines, and account for hardware, error, and integration constraints.

### 11. DevOps and platform engineering

1. **What stages belong in a CI/CD pipeline?**<br>
   **Answer:** Build, test, scan, package, deploy to controlled environments, verify health, and promote or roll back.
2. **How do version control and code review reduce delivery risk?**<br>
   **Answer:** They record changes, enable collaboration, and provide review and automated checks before changes are released.
3. **What is infrastructure as code, and why review it like application code?**<br>
   **Answer:** It defines infrastructure declaratively in versioned files; review catches unsafe, inconsistent, or costly changes.
4. **How do containers and Kubernetes help deploy services?**<br>
   **Answer:** Containers package workloads; Kubernetes schedules and reconciles them across a cluster using declarative desired state.
5. **What are canary and blue-green releases?**<br>
   **Answer:** A canary exposes a small cohort to a change; blue-green switches traffic between two deployment environments.
6. **How would you roll back a release that introduced errors?**<br>
   **Answer:** Stop promotion, restore the last known-good version, verify health, and preserve evidence for root-cause analysis.
7. **What is a software supply chain, and how can dependency risks be managed?**<br>
   **Answer:** It includes code, dependencies, build systems, and artifacts; pin, scan, verify, and update components with provenance.
8. **How can platform engineering make secure deployment easier?**<br>
   **Answer:** Provide reusable, supported paths with secure defaults, automation, clear ownership, and self-service capabilities.
9. **What should a deployment pipeline check before production promotion?**<br>
   **Answer:** Require tests, security checks, artifact integrity, migration safety, approvals where needed, and health signals.
10. **How would you define deployment frequency, change failure rate, and recovery time?**<br>
   **Answer:** They measure delivery cadence, the share of changes causing production failure, and time to restore service.

### 12. Cybersecurity and privacy

1. **How do authentication, authorization, and accounting differ?**<br>
   **Answer:** Authentication verifies identity, authorization grants permitted actions, and accounting records activity for audit.
2. **What is the principle of least privilege?**<br>
   **Answer:** Give each identity only the minimum permissions and duration needed for its task.
3. **How do encryption in transit and at rest protect data?**<br>
   **Answer:** Transit encryption protects network communication; at-rest encryption protects stored data if media or files are exposed.
4. **How would you secure API credentials and rotate them?**<br>
   **Answer:** Keep secrets in a managed secret store, restrict access, audit usage, and rotate with overlap and revocation plans.
5. **What common web risks should be addressed when accepting user input?**<br>
   **Answer:** Validate inputs and prevent injection, cross-site scripting, request forgery, access-control failures, and unsafe file handling.
6. **How would you protect location history or wearable readings?**<br>
   **Answer:** Minimize collection, obtain clear consent, encrypt data, restrict access, set retention limits, and support deletion.
7. **What is the purpose of threat modelling?**<br>
   **Answer:** It systematically identifies assets, trust boundaries, threats, and mitigations before or during design.
8. **How do audit logs help investigate suspicious access?**<br>
   **Answer:** They provide attributable, time-stamped records of relevant actions, supporting detection and incident reconstruction.
9. **How would you respond to a suspected data breach?**<br>
   **Answer:** Contain access, preserve evidence, assess scope, notify responsible teams, meet legal duties, and remediate the cause.
10. **How do consent, minimization, retention, and deletion support privacy?**<br>
   **Answer:** They limit collection and use to justified purposes and prevent personal data from being kept longer than needed.

### 13. Networking and communication

1. **What happens after a user enters a URL into a browser?**<br>
   **Answer:** The browser resolves the host, establishes a connection, negotiates TLS when applicable, sends HTTP, and renders the response.
2. **How do TCP and UDP differ?**<br>
   **Answer:** TCP provides ordered, reliable byte delivery; UDP sends datagrams without those built-in guarantees.
3. **What do DNS and TLS do in a typical web request?**<br>
   **Answer:** DNS resolves names to network addresses; TLS encrypts communication and authenticates the server certificate.
4. **How do HTTP methods and status codes communicate API behavior?**<br>
   **Answer:** Methods express intended operations; status codes report outcomes such as success, client error, or server error.
5. **What is the purpose of a reverse proxy?**<br>
   **Answer:** It fronts backend services, routing requests and often providing TLS termination, caching, or traffic controls.
6. **How do latency, bandwidth, and packet loss affect video playback?**<br>
   **Answer:** Latency delays startup, limited bandwidth constrains quality, and packet loss can cause retransmission or playback disruption.
7. **How would you handle a mobile device switching between Wi-Fi and cellular?**<br>
   **Answer:** Detect connectivity changes, use resilient requests, resume transfers where possible, and avoid assuming the network is stable.
8. **How do WebSockets differ from ordinary request-response communication?**<br>
   **Answer:** WebSockets keep a bidirectional connection open; HTTP request-response typically completes each exchange independently.
9. **How can a map application reduce the impact of an unreliable network?**<br>
   **Answer:** Cache map data, queue updates, degrade gracefully, and clearly distinguish fresh from stale information.
10. **What network boundaries matter when designing a secure service?**<br>
   **Answer:** Identify public, private, service, and data boundaries; restrict traffic and authenticate across each trust boundary.

### 14. Data engineering

1. **How do ETL and ELT differ?**<br>
   **Answer:** ETL transforms data before loading it to a destination; ELT loads first and transforms within the destination platform.
2. **What is the difference between batch and streaming pipelines?**<br>
   **Answer:** Batch processes bounded collections on a schedule; streaming processes ongoing events with lower-latency results.
3. **How would you design an ingestion pipeline for playback events?**<br>
   **Answer:** Validate and identify events at ingestion, buffer durably, process idempotently, and route curated data to consumers.
4. **What are schema evolution and schema compatibility?**<br>
   **Answer:** Schema evolution changes event structure over time; compatibility rules determine whether old and new producers or consumers still work.
5. **How do you detect and handle duplicate or out-of-order events?**<br>
   **Answer:** Use stable event IDs, event-time windows, deduplication state, and explicit late-arrival handling.
6. **What is data lineage, and why is it useful?**<br>
   **Answer:** Lineage records where data came from and how it changed, helping audits, debugging, and impact analysis.
7. **How would you monitor freshness and completeness of a pipeline?**<br>
   **Answer:** Track event-time lag, expected volume, missing partitions, validation failures, and end-to-end delivery objectives.
8. **What is a data lake, and how does it differ from a data warehouse?**<br>
   **Answer:** A lake stores varied data, often in original formats; a warehouse organizes curated data for analytical queries.
9. **How would you make a pipeline safely re-runnable?**<br>
   **Answer:** Make transformations deterministic where possible, use idempotent writes, checkpoint progress, and define replay boundaries.
10. **How do data quality checks prevent downstream analytics errors?**<br>
   **Answer:** They catch invalid, missing, duplicated, or unexpected data before it distorts reports and models.

### 15. Analytics and business intelligence

1. **What is the difference between a metric, a dimension, and a KPI?**<br>
   **Answer:** A metric is a measured value, a dimension describes how to group it, and a KPI tracks a key objective.
2. **How would you define a reliable measure of successful video playback?**<br>
   **Answer:** Specify the qualifying playback event, denominator, time window, exclusions, and handling of missing or duplicate telemetry.
3. **How can dashboards mislead when definitions are inconsistent?**<br>
   **Answer:** Different filters, time windows, or formulas make results incomparable; publish shared definitions and ownership.
4. **What is cohort analysis, and when is it useful?**<br>
   **Answer:** It compares groups sharing a starting characteristic over time, helping reveal retention or behavior differences.
5. **How would you distinguish correlation from causation in product data?**<br>
   **Answer:** Correlation alone shows association; use randomized experiments or credible causal methods to test an intervention.
6. **What should be considered when designing an A/B test?**<br>
   **Answer:** Define the hypothesis, randomization unit, primary metric, sample size, duration, guardrails, and analysis plan.
7. **How do you handle missing, delayed, or duplicated events in a report?**<br>
   **Answer:** Define freshness and deduplication rules, expose data completeness, and avoid presenting partial results as final.
8. **What is the difference between operational and analytical reporting?**<br>
   **Answer:** Operational reports support current transactions and actions; analytical reports aggregate history to identify patterns and outcomes.
9. **How would you communicate uncertainty in a business forecast?**<br>
   **Answer:** State assumptions, provide ranges or intervals, identify key drivers, and update the forecast as evidence changes.
10. **How can analytics support inventory or fulfilment decisions?**<br>
   **Answer:** Combine demand history, current stock, lead times, and uncertainty to inform replenishment and allocation.

### 16. Multimedia and digital content

1. **What stages might be involved in processing an uploaded video?**<br>
   **Answer:** Validate and scan the upload, store the source, transcode renditions, extract metadata, and publish approved outputs.
2. **How do codecs, containers, and resolutions differ?**<br>
   **Answer:** A codec encodes media, a container packages streams and metadata, and resolution describes pixel dimensions.
3. **Why might a service create multiple renditions of one video?**<br>
   **Answer:** Renditions support different bandwidths, screens, codecs, and playback capabilities.
4. **What is adaptive bitrate streaming?**<br>
   **Answer:** The player switches among segmented quality levels based on network conditions and device capability.
5. **How do thumbnails, captions, and metadata improve content discovery and access?**<br>
   **Answer:** They aid preview, search, navigation, and accessibility for people who cannot or prefer not to use audio.
6. **How would you measure startup delay, buffering, and playback failures?**<br>
   **Answer:** Define client-side events and segment the measures by device, network, content, and application version.
7. **What are the trade-offs between image quality, file size, and delivery cost?**<br>
   **Answer:** Higher quality generally requires more bits, storage, processing, and bandwidth; optimize against user experience and cost.
8. **How should a content pipeline handle malformed or unsupported media?**<br>
   **Answer:** Validate early, isolate failed jobs, report actionable errors, and avoid publishing incomplete outputs.
9. **What accessibility needs should be considered for audio and video?**<br>
   **Answer:** Provide accurate captions, transcripts, audio description where appropriate, and accessible player controls.
10. **How do rights, moderation, and retention affect user-generated content systems?**<br>
   **Answer:** They require clear policies, review and reporting workflows, rights enforcement, appeals, and lifecycle controls.

### 17. Software testing and quality

1. **How do unit, integration, system, and acceptance tests differ?**<br>
   **Answer:** They progress from isolated components to collaborating parts, complete systems, and user or business requirements.
2. **What belongs in a test for an API that creates an order?**<br>
   **Answer:** Cover valid and invalid inputs, authorization, idempotency, persistence, response contract, and dependency failures.
3. **How would you test a pipeline that ingests sensor events?**<br>
   **Answer:** Test schema validation, duplicates, ordering, invalid readings, retries, and recovery with representative event fixtures.
4. **What is a test double, and when is it useful?**<br>
   **Answer:** It is a controlled substitute for a dependency, useful for isolating behavior or simulating failures.
5. **How do load and stress tests answer different questions?**<br>
   **Answer:** Load tests assess expected traffic; stress tests push beyond expected capacity to find limits and failure behavior.
6. **How would you test failure recovery when a database is unavailable?**<br>
   **Answer:** Simulate outages and recovery, then verify bounded retries, timeouts, safe queuing, and no lost or duplicated operations.
7. **What is the value and limitation of code coverage?**<br>
   **Answer:** Coverage reveals executed code but not whether assertions meaningfully verify correct behavior.
8. **How can end-to-end tests be made less flaky?**<br>
   **Answer:** Control test data and dependencies, wait on observable conditions, isolate state, and keep scenarios focused.
9. **How would you test a frontend with accessibility requirements?**<br>
   **Answer:** Combine automated checks with keyboard, screen-reader, contrast, semantic, and user-flow testing.
10. **What release checks would you require for a payment-related change?**<br>
   **Answer:** Require authorization and idempotency tests, security review, reconciliation checks, monitoring, and a rollback plan.

### 18. Observability and monitoring

1. **How do logs, metrics, and traces complement one another?**<br>
   **Answer:** Metrics show aggregate behavior, traces connect a request across components, and logs provide detailed event context.
2. **What is the difference between monitoring and observability?**<br>
   **Answer:** Monitoring checks known signals and conditions; observability supports investigating system behavior from its outputs.
3. **How would you trace a slow request across multiple services?**<br>
   **Answer:** Follow a correlated distributed trace, inspect slow spans and dependencies, then compare with service and infrastructure metrics.
4. **What is a service-level indicator, objective, and agreement?**<br>
   **Answer:** An SLI measures service behavior, an SLO sets a target, and an SLA is a formal commitment.
5. **How should an alert be designed to be actionable?**<br>
   **Answer:** Alert on user-impacting symptoms with clear thresholds, ownership, context, and a runbook.
6. **Which metrics would reveal worsening video playback quality?**<br>
   **Answer:** Monitor startup time, rebuffering, playback failures, bitrate, and successful session completion.
7. **How can correlation IDs help connect events across services?**<br>
   **Answer:** A shared request identifier links logs and traces across components, supporting end-to-end investigation.
8. **What risks arise from putting personal data into logs?**<br>
   **Answer:** Logs may expose sensitive information broadly and persist too long; minimize, redact, restrict, and expire them.
9. **How would you investigate a sudden increase in API error rates?**<br>
   **Answer:** Check scope and recent changes, segment errors, inspect traces and dependencies, mitigate impact, then identify root cause.
10. **How do dashboards and runbooks help during an incident?**<br>
   **Answer:** Dashboards reveal current health; runbooks guide responders through known diagnostics and safe recovery actions.

### 19. Distributed systems

1. **What challenges arise when a request spans multiple services?**<br>
   **Answer:** Partial failure, network latency, changing state, retries, and tracing become harder than within one process.
2. **What is eventual consistency, and when can it be acceptable?**<br>
   **Answer:** Replicas converge over time; it suits use cases where brief stale reads are acceptable and clearly handled.
3. **How do message queues decouple producers from consumers?**<br>
   **Answer:** Queues buffer work so producers and consumers can scale, recover, and operate at different rates.
4. **What are at-most-once, at-least-once, and exactly-once processing claims?**<br>
   **Answer:** They describe delivery guarantees; exactly-once effects usually require carefully coordinated state and idempotency.
5. **How do retries create duplicate work, and how can idempotency help?**<br>
   **Answer:** A timeout may hide a completed operation; idempotency keys make repeated requests produce one logical effect.
6. **What is backpressure, and why does it matter in streaming systems?**<br>
   **Answer:** Backpressure slows upstream producers when consumers lag, preventing unbounded queues and resource exhaustion.
7. **How would you handle a temporarily unavailable downstream service?**<br>
   **Answer:** Use deadlines, bounded retries with backoff, circuit breaking, and graceful degradation or durable queuing.
8. **What is a distributed transaction, and what alternatives are common?**<br>
   **Answer:** It coordinates updates across stores; sagas, outbox patterns, and compensating actions are common alternatives.
9. **How can clocks and event ordering complicate distributed processing?**<br>
   **Answer:** Clocks drift and events arrive out of order; use event time, sequence or version data, and lateness policies.
10. **How would you design a resilient event-driven notification workflow?**<br>
   **Answer:** Persist events, process with idempotent consumers, retry transient failures, dead-letter poison messages, and track delivery status.

### 20. Software architecture

1. **How do you translate functional and non-functional requirements into architecture?**<br>
   **Answer:** Identify use cases and quality attributes, quantify constraints, then map responsibilities and trade-offs to components.
2. **What trade-offs distinguish a modular monolith from microservices?**<br>
   **Answer:** A modular monolith keeps deployment simple with internal boundaries; microservices allow independent deployment but add distributed complexity.
3. **How do you choose service boundaries?**<br>
   **Answer:** Align boundaries with cohesive business capabilities, data ownership, change patterns, and team responsibility.
4. **What is domain-driven design, and how can bounded contexts help?**<br>
   **Answer:** DDD models software around a domain; bounded contexts define where a model and its language are consistent.
5. **How should APIs evolve without breaking existing clients?**<br>
   **Answer:** Prefer additive changes, explicit deprecation, compatibility tests, and versioning only when necessary.
6. **How do caching and consistency interact?**<br>
   **Answer:** Caching reduces latency and load but can serve stale data; define invalidation and freshness guarantees per use case.
7. **How would you sketch a high-level architecture for a Git hosting service?**<br>
   **Answer:** Separate identity and authorization, repository storage, metadata APIs, collaboration events, search, and asynchronous CI integrations.
8. **How do you identify and manage single points of failure?**<br>
   **Answer:** Map critical dependencies, add redundancy or graceful degradation, and test failover and recovery procedures.
9. **How should architecture balance scalability, security, cost, and simplicity?**<br>
   **Answer:** Meet measurable requirements with the least complexity, then revisit decisions as traffic, risk, and evidence change.
10. **How do architecture decision records support future maintenance?**<br>
   **Answer:** ADRs capture context, options, rationale, and consequences so future teams understand why a decision was made.

### 21. Automation and robotics

1. **How do industrial automation, RPA, and autonomous robotics differ?**<br>
   **Answer:** Industrial automation controls machinery, RPA automates software workflows, and robotics combines sensing with physical action.
2. **How does a robot use sensor data to make a control decision?**<br>
   **Answer:** It estimates the environment and state, applies a control or planning algorithm, then issues actuator commands.
3. **What is a feedback loop in a control system?**<br>
   **Answer:** The system measures output, compares it with a target, and adjusts control input to reduce error.
4. **How do latency and safety constraints affect edge processing?**<br>
   **Answer:** Time-critical safety decisions should remain local and deterministic, with remote systems used for suitable supervisory tasks.
5. **How would you handle noisy sensor readings in a robotic system?**<br>
   **Answer:** Calibrate sensors, validate ranges, filter noise, fuse sources, and monitor uncertainty and sensor health.
6. **What should happen when a robot loses communication with its controller?**<br>
   **Answer:** Enter a defined safe state, preserve local safety controls, and report or recover according to risk analysis.
7. **How can simulation reduce risk before deploying automation?**<br>
   **Answer:** Simulation tests scenarios and edge cases cheaply, but results must be validated against real-world behavior.
8. **What safety checks are needed before allowing an autonomous action?**<br>
   **Answer:** Check permissions, operating boundaries, sensor confidence, interlocks, and a safe-stop path.
9. **How could warehouse automation integrate with inventory and order systems?**<br>
   **Answer:** Exchange versioned, idempotent task and status events while reconciling physical scans with authoritative inventory records.
10. **Which operational metrics indicate an automation system needs maintenance?**<br>
   **Answer:** Track faults, cycle time, interventions, missed tasks, sensor anomalies, and equipment health trends.

### 22. Blockchain and Web3

1. **What problem does a distributed ledger attempt to solve?**<br>
   **Answer:** It provides a shared, append-oriented record among parties that may not rely on one central operator.
2. **How do public and permissioned blockchains differ?**<br>
   **Answer:** Public networks are broadly open to participation; permissioned networks restrict participation through an authority or membership rules.
3. **What is a smart contract, and why is testing it important?**<br>
   **Answer:** It is code executed by a blockchain platform; defects can have persistent, costly, or difficult-to-reverse effects.
4. **What are consensus mechanisms intended to provide?**<br>
   **Answer:** They help participants agree on valid transactions and ledger state under the network's trust assumptions.
5. **What trade-offs exist between decentralization, throughput, and latency?**<br>
   **Answer:** More distributed validation can improve shared control but often increases coordination cost and limits throughput.
6. **Why can blockchain transactions be difficult to reverse?**<br>
   **Answer:** Once accepted into the ledger, changing history may require protocol-level agreement rather than a normal database update.
7. **What information should generally not be placed directly on a public ledger?**<br>
   **Answer:** Avoid personal, confidential, or regulated data; public records can be replicated and difficult to erase.
8. **How do private keys relate to ownership and transaction authorization?**<br>
   **Answer:** A private key signs actions associated with an address; protecting and recovering keys is critical.
9. **How would you assess whether a conventional database is a better fit?**<br>
   **Answer:** Prefer a database if trusted operators, access control, correction, and performance matter more than shared decentralization.
10. **What security and governance risks should be evaluated before using a smart contract?**<br>
   **Answer:** Review code, key management, upgrade authority, economic incentives, dependencies, and incident response.

### 23. Business and e-commerce

1. **How do catalogue, pricing, inventory, checkout, payment, and fulfilment relate?**<br>
   **Answer:** They form a workflow that validates an offer, reserves stock, accepts payment, records an order, and delivers it.
2. **How would you prevent an item from being oversold during a traffic spike?**<br>
   **Answer:** Use atomic inventory reservation or controlled allocation, with expiry and reconciliation for abandoned checkouts.
3. **What does an idempotent checkout request protect against?**<br>
   **Answer:** It prevents retries after timeouts from creating duplicate orders or payment effects.
4. **How would you make order status visible while fulfilment events arrive asynchronously?**<br>
   **Answer:** Maintain a durable order state updated by validated events and expose timestamps and current status to the customer.
5. **What data is needed to recommend relevant products responsibly?**<br>
   **Answer:** Use appropriate catalogue and interaction signals with purpose limitation, consent, retention, and bias assessment.
6. **How do payment authorization, capture, refund, and reconciliation differ?**<br>
   **Answer:** Authorization reserves funds, capture collects them, refund returns funds, and reconciliation matches records across systems.
7. **What operational data helps a supply chain respond to delays?**<br>
   **Answer:** Track inventory, supplier lead times, shipment milestones, capacity, demand, and exception reasons.
8. **How would you design a resilient shopping experience during a flash sale?**<br>
   **Answer:** Protect inventory and checkout with admission control, queues, cached reads, rate limits, and clear customer feedback.
9. **Which conversion and reliability measures should be considered together?**<br>
   **Answer:** Pair conversion and checkout completion with latency, errors, payment success, inventory accuracy, and abandonment.
10. **How do privacy and fraud prevention affect commerce data?**<br>
   **Answer:** Collect only needed signals, restrict sensitive payment data, detect abuse proportionately, and retain audit evidence appropriately.

### 24. Research and emerging technology

1. **How do you evaluate whether an emerging technology is mature enough for production?**<br>
   **Answer:** Assess reproducible evidence, operational support, security, lifecycle, skills, standards, and a real business benefit.
2. **What is edge computing, and when can it reduce latency or data transfer?**<br>
   **Answer:** It processes data near its source, useful for low-latency decisions, intermittent links, or reducing raw-data transfer.
3. **What is a digital twin, and what data must keep it useful?**<br>
   **Answer:** It is a digital representation of a real asset or process, kept useful by timely, trustworthy state and model updates.
4. **How do spatial-computing applications combine sensor and visual data?**<br>
   **Answer:** They align camera, motion, depth, and location inputs into a shared spatial model for interaction.
5. **What is bioinformatics, and why are data quality and reproducibility important?**<br>
   **Answer:** It applies computation to biological data; quality and reproducibility are essential for valid, repeatable conclusions.
6. **How would you design a safe proof of concept for an unproven technology?**<br>
   **Answer:** Bound scope and data, define success and stop criteria, isolate the environment, and assess safety and privacy first.
7. **What is the difference between a prototype, pilot, and production system?**<br>
   **Answer:** A prototype tests feasibility, a pilot tests limited real use, and production requires supported operations and controls.
8. **How should teams assess technical, privacy, safety, and business risks?**<br>
   **Answer:** Identify hazards and affected parties, estimate likelihood and impact, assign mitigations, and review residual risk.
9. **How can a research result be reproduced by another team?**<br>
   **Answer:** Share methods, code, data provenance, environment details, and evaluation criteria within privacy and licensing constraints.
10. **What evidence would convince you to stop or continue an emerging-technology project?**<br>
   **Answer:** Compare measured outcomes and risks against pre-agreed thresholds, opportunity cost, and viable alternatives.

### 25. Healthcare

1. **What makes healthcare data particularly sensitive?**<br>
   **Answer:** It can reveal identity, diagnoses, treatment, and family or genetic information with serious consequences if misused.
2. **How should patient identity and access be handled across care systems?**<br>
   **Answer:** Use verified identity matching, role- and context-based access, strong authentication, and comprehensive audit trails.
3. **What is the difference between clinical data and consumer wellness data?**<br>
   **Answer:** Clinical data is used in care workflows under clinical governance; wellness data may be user-generated and less validated.
4. **How can interoperability standards help exchange health records?**<br>
   **Answer:** Shared formats and semantics let systems exchange structured information more consistently; implementation still requires governance.
5. **How would you preserve provenance for a wearable measurement?**<br>
   **Answer:** Record source device, timestamp, units, method, transformations, and validation status with the measurement.
6. **What validation is needed before software supports a clinical workflow?**<br>
   **Answer:** Validate intended use, safety, usability, data correctness, security, and applicable regulatory requirements with clinical stakeholders.
7. **How can stale or incomplete records be prevented from misleading clinicians?**<br>
   **Answer:** Display timestamps and provenance, flag missing or conflicting data, and avoid silently presenting uncertain records as current.
8. **What audit and consent capabilities should a patient-data platform provide?**<br>
   **Answer:** Record access and changes, enforce permitted purposes, capture consent where applicable, and support review or revocation.
9. **How would you design reliable access to medical images and reports?**<br>
   **Answer:** Use durable storage, indexed metadata, access controls, integrity checks, tested backups, and appropriate availability targets.
10. **How do availability, privacy, safety, and retention shape healthcare architecture?**<br>
   **Answer:** They require risk-based access, resilient workflows, minimal data exposure, validated recovery, and policy-driven retention.

### 26. Banking and finance

1. **How do accounts, transactions, balances, and statements relate?**<br>
   **Answer:** Transactions record financial movements, account balances reflect postings, and statements present activity over a defined period.
2. **Why should a financial ledger preserve an auditable transaction history?**<br>
   **Answer:** An append-oriented history supports reconciliation, traceability, correction through compensating entries, and regulatory audit.
3. **How do authorization, settlement, and reconciliation differ?**<br>
   **Answer:** Authorization approves a transaction, settlement transfers funds, and reconciliation compares records to identify discrepancies.
4. **How would you prevent a duplicate payment when a client retries?**<br>
   **Answer:** Require an idempotency key and enforce uniqueness in durable transaction state before initiating external effects.
5. **What controls help detect suspicious transaction patterns?**<br>
   **Answer:** Combine rules and risk models with identity checks, limits, monitoring, human review, and auditable decisions.
6. **How can data quality affect credit-risk analysis?**<br>
   **Answer:** Incorrect, stale, or biased inputs can distort risk estimates and decisions; validate provenance and monitor performance.
7. **Why is strong identity verification important for financial services?**<br>
   **Answer:** It helps reduce account takeover and fraud while supporting obligations to establish who is using a service.
8. **How would you handle a transaction that succeeds at one service but times out at another?**<br>
   **Answer:** Persist workflow state, query authoritative outcomes, retry idempotently, and reconcile or compensate unresolved operations.
9. **What privacy, retention, and audit requirements influence financial data storage?**<br>
   **Answer:** Apply least privilege, encryption, purpose limits, jurisdiction-specific retention, deletion controls, and tamper-evident audit records.
10. **How would you design incident response for a suspected account compromise?**<br>
   **Answer:** Protect the account, revoke sessions and credentials, preserve evidence, assess transactions, notify affected parties, and recover access safely.

## Quick system-design answer framework

1. **Clarify:** users, scope, assumptions, and success criteria.
2. **Quantify:** approximate traffic, data size, latency, and retention.
3. **Sketch:** sources, APIs, processing, storage, and consumers.
4. **Protect:** identity, least privilege, encryption, consent, and audit.
5. **Build reliability:** timeouts, retries, idempotency, backups, and recovery.
6. **Measure:** data quality, service objectives, product outcomes, and cost.
7. **Explain trade-offs:** compare alternatives and justify what fits the requirements.

## References

### Architecture, security, and accessibility

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [W3C Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Kubernetes documentation](https://kubernetes.io/docs/home/)

### Data, health, finance, and AI

- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [HL7 FHIR overview](https://www.hl7.org/fhir/summary.html)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Python documentation](https://docs.python.org/3/)

---

[Back to index](#index)
