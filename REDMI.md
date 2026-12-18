# Data: The Heart of Technology
## Interview Pocket Guide

A practical guide to the 26 technology domains in this repository. Use it to
review how data is **created, captured, processed, stored, transferred, secured,
analysed, and turned into value**.

> **Scope note:** Amazon, YouTube, GitHub, Google Maps, Netflix, and wearable
> technology are used as interview scenarios. The examples describe common
> engineering patterns, not claims about the proprietary internals of those
> services.

## How to use this guide

1. Pick a domain from the [index](#index).
2. Answer its questions aloud; explain trade-offs, not just definitions.
3. Use the [data-lifecycle sketch](#data-lifecycle-sketch) to structure system
   design answers.
4. Practise applying the ideas to an [application scenario](#application-scenarios).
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

## Data-lifecycle sketch

```mermaid
flowchart LR
    S[Sources: user, device, sensor] --> C[Capture: app, API, event]
    C --> V[Validate and consent-check]
    V --> P[Process: stream or batch]
    P --> D[(Operational store)]
    P --> A[(Analytics store)]
    D --> R[Product response]
    A --> I[Insights and models]
    I --> R
    C -. telemetry .-> O[Logs, metrics, traces]
    V -. protect .-> G[Identity, access, encryption, retention]
    P -. protect .-> G
    D -. protect .-> G
    A -. protect .-> G
```

In an interview, clarify the users and requirements first. Then cover data
volume, latency, consistency, failure handling, privacy, and cost before
choosing technologies.

## Application scenarios

| Scenario | Data and engineering themes to explore |
|---|---|
| **Amazon** | Product catalogue, inventory, orders, payments, recommendations, fulfilment, and reliable commerce workflows. |
| **YouTube** | Video upload and processing, metadata, delivery, playback quality, search, recommendations, and creator analytics. |
| **GitHub** | Repositories, commits, issues, access control, webhooks, CI workflows, audit events, and collaboration. |
| **Google Maps** | Geospatial data, routing, location updates, map tiles, traffic signals, freshness, and location privacy. |
| **Netflix** | Content metadata, streaming quality, playback events, recommendations, and multi-device experiences. |
| **Wearable technologies** | Sensor readings, timestamps, battery and connectivity limits, offline buffering, user consent, and health-data protection. |

These are prompts for system design, not descriptions of any company's private
implementation.

### A small data-quality example

This Python example validates and normalizes incoming wearable readings and
provides an event ID for downstream deduplication. Production systems should
additionally enforce authentication, consent, schema versioning, retention, and
access controls.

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
        "event_id": str(event["event_id"]),  # idempotency key
        "device_id": str(event["device_id"]),
        "metric": str(event["metric"]).lower(),
        "value": value,
        "recorded_at": recorded_at.isoformat(),
    }
```

## Interview questions

### 1. Devices and hardware

1. How do CPU, memory, storage, and network constraints shape an application?
2. What happens to sensor data between capture and an app displaying it?
3. How would you select sensors for a wearable that measures activity?
4. How do sampling rate and sensor accuracy affect battery life and data quality?
5. How would you buffer readings when a device temporarily loses connectivity?
6. What is the difference between volatile memory and persistent storage?
7. How do thermal limits affect sustained processing on a phone or edge device?
8. How would you securely pair a phone with an IoT or wearable device?
9. What hardware signals would you monitor to diagnose an unreliable device?
10. How would you design a hardware-independent interface for multiple device models?

### 2. Operating systems

1. How does an operating system schedule processes and threads?
2. What is the difference between a process and a thread?
3. How do permissions and isolation protect app data on mobile devices?
4. How would you investigate an app that is slow only under memory pressure?
5. What work should a mobile app defer when it moves to the background?
6. How do files, sockets, and device drivers expose resources to applications?
7. What are system calls, and why do applications use them?
8. How do Linux containers use operating-system isolation primitives?
9. How would you handle differences between iOS, Android, Windows, and Linux?
10. What makes an operating system suitable for a real-time or embedded device?

### 3. Application ecosystem

1. How do web, mobile, desktop, SaaS, and enterprise applications differ?
2. How would you split responsibilities between a client app and backend services?
3. What makes a public API different from an internal service interface?
4. How would you design an app that works offline and synchronizes later?
5. How do app stores and browser delivery affect release and rollback strategies?
6. What does multi-tenancy mean, and how can tenant data be isolated?
7. How would an Amazon-style checkout coordinate catalogue, inventory, and payment?
8. How would a GitHub-style product expose integrations without granting excess access?
9. How do accessibility and localization requirements change application design?
10. Which product and reliability metrics would you use to evaluate an application?

### 4. Frontend engineering

1. How does a browser turn HTML, CSS, and JavaScript into a rendered page?
2. How would you keep a product listing responsive while data is loading?
3. When would you use client-side rendering, server-side rendering, or static generation?
4. How do you manage state shared by multiple UI components?
5. How do you make a search or video interface accessible to keyboard and screen-reader users?
6. What are debouncing and throttling, and when would you use each?
7. How should a frontend handle API errors, retries, and stale data?
8. How would you safely display user-generated content such as repository comments?
9. What techniques help optimize large images or video previews?
10. How would you test a map or streaming interface across browsers and screen sizes?

### 5. Backend engineering

1. What responsibilities belong in an API service versus a background worker?
2. How would you design a versioned REST API for creating and retrieving orders?
3. When would you choose REST, GraphQL, or gRPC?
4. How do authentication and authorization differ in a backend?
5. How would you make a payment or order endpoint safe to retry?
6. How should a service validate input and return useful errors?
7. What are the trade-offs between a monolith and microservices?
8. How would you process a YouTube-like video upload asynchronously?
9. How do connection pools and timeouts affect service reliability?
10. Which backend metrics would reveal slow or failing requests?

### 6. Database and storage

1. When would you choose a relational database, document store, key-value store, or object storage?
2. What do atomicity, consistency, isolation, and durability mean?
3. How do indexes improve reads, and what costs do they introduce?
4. How would you model products, inventory, and orders for an e-commerce workflow?
5. What is the difference between a primary key and a secondary index?
6. How do replication and backups address different failure scenarios?
7. What consistency guarantees matter when updating a user's settings?
8. How would you store large video files and searchable video metadata?
9. What data would you partition, and how would you choose a partition key?
10. How do retention, deletion, and data residency requirements influence storage design?

### 7. Infrastructure

1. How do compute, memory, storage, and network capacity affect application performance?
2. What is the role of a load balancer?
3. How would you estimate capacity for a service with predictable traffic peaks?
4. What do containers provide compared with virtual machines?
5. How do DNS, firewalls, and subnets contribute to an application's infrastructure?
6. What is a content delivery network, and when does it help?
7. How would you plan redundancy across availability zones?
8. What is the difference between horizontal and vertical scaling?
9. How do infrastructure changes affect backup and disaster-recovery plans?
10. Which infrastructure costs would you track for a video-streaming service?

### 8. Cloud computing

1. How do IaaS, PaaS, and SaaS differ?
2. When might a managed database be preferable to operating one yourself?
3. What are the benefits and limitations of serverless computing?
4. How would you design a cloud deployment for an API with uneven demand?
5. What is the shared-responsibility model in cloud security?
6. How do regions and availability zones affect latency and resilience?
7. What controls help prevent accidental exposure of cloud object storage?
8. How would you monitor cloud costs without compromising service reliability?
9. When could hybrid or edge computing be appropriate for wearable devices?
10. How would you approach portability and avoid unnecessary cloud lock-in?

### 9. AI and machine learning

1. How do supervised, unsupervised, and reinforcement learning differ?
2. What data is needed to train and evaluate a recommendation model?
3. How would you measure relevance in a Netflix-style recommendation scenario?
4. What are precision, recall, and the trade-off between them?
5. How can data leakage create misleading evaluation results?
6. How would you detect model drift after deployment?
7. What is the difference between model training and inference?
8. How would you explain an AI-generated result to a user?
9. What privacy and fairness risks can arise from location or wearable data?
10. When is a simple rules-based approach preferable to machine learning?

### 10. Quantum computing

1. How does a qubit differ from a classical bit?
2. What does superposition mean, and what does it not imply?
3. How does measurement affect a quantum state?
4. What is quantum entanglement?
5. What kinds of problems are being explored for quantum algorithms?
6. Why are quantum computers sensitive to noise and decoherence?
7. What is the difference between a quantum gate and a classical logic gate?
8. How can classical computers simulate small quantum circuits?
9. Why is quantum computing not a general replacement for classical computing?
10. How would you evaluate whether a business problem is a plausible quantum-computing use case?

### 11. DevOps and platform engineering

1. What stages belong in a CI/CD pipeline?
2. How do version control and code review reduce delivery risk?
3. What is infrastructure as code, and why review it like application code?
4. How do containers and Kubernetes help deploy services?
5. What are canary and blue-green releases?
6. How would you roll back a release that introduced errors?
7. What is a software supply chain, and how can dependency risks be managed?
8. How can platform engineering make secure deployment easier for development teams?
9. What should a deployment pipeline do before promoting a change to production?
10. How would you define deployment frequency, change failure rate, and recovery time?

### 12. Cybersecurity and privacy

1. How do authentication, authorization, and accounting differ?
2. What is the principle of least privilege?
3. How do encryption in transit and encryption at rest protect data?
4. How would you secure API credentials and rotate them?
5. What common web risks should be addressed when accepting user input?
6. How would you protect a user's location history or wearable readings?
7. What is the purpose of threat modelling?
8. How do audit logs help investigate suspicious access?
9. How would you respond to a suspected data breach?
10. How do consent, data minimization, retention, and deletion support privacy?

### 13. Networking and communication

1. What happens after a user enters a URL into a browser?
2. How do TCP and UDP differ?
3. What do DNS and TLS do in a typical web request?
4. How do HTTP methods and status codes communicate API behavior?
5. What is the purpose of a reverse proxy?
6. How do latency, bandwidth, and packet loss affect video playback?
7. How would you handle a mobile device switching between Wi-Fi and cellular data?
8. What is the difference between WebSockets and ordinary request-response communication?
9. How can a map application reduce the impact of an unreliable network?
10. What network boundaries should be considered when designing a secure service?

### 14. Data engineering

1. How do ETL and ELT differ?
2. What is the difference between batch and streaming pipelines?
3. How would you design an ingestion pipeline for playback events?
4. What are schema evolution and schema compatibility?
5. How do you detect and handle duplicate or out-of-order events?
6. What is data lineage, and why is it useful?
7. How would you monitor freshness and completeness of a data pipeline?
8. What is a data lake, and how does it differ from a data warehouse?
9. How would you make a pipeline safely re-runnable?
10. How do data quality checks prevent downstream analytics errors?

### 15. Analytics and business intelligence

1. What is the difference between a metric, a dimension, and a KPI?
2. How would you define a reliable measure of successful video playback?
3. How can dashboards mislead when definitions are inconsistent?
4. What is cohort analysis, and when is it useful?
5. How would you distinguish correlation from causation in product data?
6. What should be considered when designing an experiment or A/B test?
7. How do you handle missing, delayed, or duplicated events in a report?
8. What is the difference between operational and analytical reporting?
9. How would you communicate uncertainty in a business forecast?
10. How can analytics support inventory or fulfilment decisions in e-commerce?

### 16. Multimedia and digital content

1. What stages might be involved in processing an uploaded video?
2. How do codecs, containers, and resolutions differ?
3. Why might a service create multiple renditions of one video?
4. What is adaptive bitrate streaming?
5. How do thumbnails, captions, and metadata improve content discovery and access?
6. How would you measure startup delay, buffering, and playback failures?
7. What are the trade-offs between image quality, file size, and delivery cost?
8. How should a content pipeline handle malformed or unsupported media?
9. What accessibility needs should be considered for audio and video?
10. How do rights, moderation, and retention affect user-generated content systems?

### 17. Software testing and quality

1. How do unit, integration, system, and acceptance tests differ?
2. What belongs in a test for an API that creates an order?
3. How would you test a pipeline that ingests sensor events?
4. What is a test double, and when is it useful?
5. How do load and stress tests answer different questions?
6. How would you test failure recovery when a database is unavailable?
7. What is the value and limitation of code coverage?
8. How can end-to-end tests be made less flaky?
9. How would you test a frontend with accessibility requirements?
10. What release checks would you require for a payment-related change?

### 18. Observability and monitoring

1. How do logs, metrics, and traces complement one another?
2. What is the difference between monitoring and observability?
3. How would you trace a slow request across multiple services?
4. What is a service-level indicator, objective, and agreement?
5. How should an alert be designed to be actionable?
6. Which metrics would reveal worsening video playback quality?
7. How can correlation IDs help connect events across services?
8. What risks arise from putting personal data into logs?
9. How would you investigate a sudden increase in API error rates?
10. How do dashboards and runbooks help during an incident?

### 19. Distributed systems

1. What challenges arise when a request spans multiple services?
2. What is eventual consistency, and when can it be acceptable?
3. How do message queues decouple producers from consumers?
4. What are at-most-once, at-least-once, and exactly-once processing claims?
5. How do retries create duplicate work, and how can idempotency help?
6. What is backpressure, and why does it matter in streaming systems?
7. How would you handle a temporarily unavailable downstream service?
8. What is a distributed transaction, and what alternatives are common?
9. How can clocks and event ordering complicate distributed data processing?
10. How would you design a resilient event-driven notification workflow?

### 20. Software architecture

1. How do you translate functional and non-functional requirements into an architecture?
2. What trade-offs distinguish a modular monolith from microservices?
3. How do you choose service boundaries?
4. What is domain-driven design, and how can bounded contexts help?
5. How should APIs evolve without breaking existing clients?
6. How do caching and consistency interact?
7. How would you sketch a high-level architecture for a Git hosting service?
8. How do you identify and manage single points of failure?
9. How should an architecture balance scalability, security, cost, and simplicity?
10. How do architecture decision records support future maintenance?

### 21. Automation and robotics

1. How do industrial automation, RPA, and autonomous robotics differ?
2. How does a robot use sensor data to make a control decision?
3. What is a feedback loop in a control system?
4. How do latency and safety constraints affect edge processing?
5. How would you handle noisy sensor readings in a robotic system?
6. What should happen when a robot loses communication with its controller?
7. How can simulation reduce risk before deploying automation in a real environment?
8. What safety checks are needed before allowing an autonomous action?
9. How could warehouse automation integrate with inventory and order systems?
10. Which operational metrics would indicate an automation system needs maintenance?

### 22. Blockchain and Web3

1. What problem does a distributed ledger attempt to solve?
2. How do public and permissioned blockchains differ?
3. What is a smart contract, and why is testing it important?
4. What are consensus mechanisms intended to provide?
5. What trade-offs exist between decentralization, throughput, and latency?
6. Why can blockchain transactions be difficult to reverse?
7. What information should generally not be placed directly on a public ledger?
8. How do private keys relate to ownership and transaction authorization?
9. How would you assess whether a conventional database is a better fit?
10. What security and governance risks should be evaluated before using a smart contract?

### 23. Business and e-commerce

1. How do catalogue, pricing, inventory, checkout, payment, and fulfilment relate?
2. How would you prevent an item from being oversold during a traffic spike?
3. What does an idempotent checkout request protect against?
4. How would you make order status visible while fulfilment events arrive asynchronously?
5. What data is needed to recommend relevant products responsibly?
6. How do payment authorization, capture, refund, and reconciliation differ?
7. What operational data helps a supply chain respond to delays?
8. How would you design a resilient shopping experience during a flash sale?
9. Which conversion and reliability measures should be considered together?
10. How do privacy and fraud prevention requirements affect commerce data?

### 24. Research and emerging technology

1. How do you evaluate whether an emerging technology is mature enough for production?
2. What is edge computing, and when can it reduce latency or data transfer?
3. What is a digital twin, and what data must keep it useful?
4. How do spatial-computing applications combine sensor and visual data?
5. What is bioinformatics, and why are data quality and reproducibility important?
6. How would you design a safe proof of concept for an unproven technology?
7. What is the difference between a prototype, pilot, and production system?
8. How should teams assess technical, privacy, safety, and business risks?
9. How can a research result be reproduced by another team?
10. What evidence would convince you to stop or continue an emerging-technology project?

### 25. Healthcare

1. What makes healthcare data particularly sensitive?
2. How should patient identity and access be handled across care systems?
3. What is the difference between clinical data and consumer wellness data?
4. How can interoperability standards help exchange health records?
5. How would you preserve provenance for a measurement from a wearable device?
6. What validation is needed before software supports a clinical workflow?
7. How can a system prevent stale or incomplete records from misleading clinicians?
8. What audit and consent capabilities should a patient-data platform provide?
9. How would you design reliable access to medical images and reports?
10. How do availability, privacy, safety, and retention requirements shape healthcare architecture?

### 26. Banking and finance

1. How do accounts, transactions, balances, and statements relate in a financial system?
2. Why should a financial ledger preserve an auditable transaction history?
3. How do authorization, settlement, and reconciliation differ?
4. How would you prevent a duplicate payment when a client retries a request?
5. What controls help detect suspicious transaction patterns?
6. How can data quality affect credit-risk analysis?
7. Why is strong identity verification important for financial services?
8. How would you handle a transaction that succeeds at one service but times out at another?
9. What privacy, retention, and audit requirements influence financial data storage?
10. How would you design an incident response for a suspected account compromise?

## A compact answer framework

For design and scenario questions, structure a concise response:

1. **Clarify:** users, scope, assumptions, and success criteria.
2. **Quantify:** approximate traffic, data size, latency, and retention.
3. **Sketch:** sources, APIs, processing, storage, and consumers.
4. **Protect:** identity, least privilege, encryption, consent, and audit.
5. **Reliability:** timeouts, retries, idempotency, backups, and recovery.
6. **Measure:** data quality, service objectives, product outcomes, and cost.
7. **Trade off:** explain alternatives and why the chosen design fits.

## References

### General engineering

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [W3C Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [Python documentation](https://docs.python.org/3/)

### Data, health, and finance

- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [HL7 FHIR overview](https://www.hl7.org/fhir/summary.html)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

---

[Back to index](#index) · [Back to README](README.md)
