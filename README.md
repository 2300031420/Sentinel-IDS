# 🛡️ Sentinel-IDS
### Intelligent Event-Driven Intrusion Detection and Security Monitoring System

**Sentinel-IDS** is a distributed, event-driven Intrusion Detection and Security Monitoring System designed to identify, analyze, correlate, and monitor suspicious network and application activities in real time.

The platform combines signature-based threat detection, behavioral analysis, cross-layer event correlation, adaptive threat scoring, and digital evidence preservation within a modular microservices architecture.

By coordinating multiple independent detection services through a centralized event-processing pipeline, Sentinel-IDS aims to identify complex attack patterns that may remain undetected when individual security events are analyzed in isolation.

---

## Overview

Modern applications face increasingly sophisticated security threats, including SQL injection, cross-site scripting, path traversal, command injection, and abnormal application behavior.

Traditional detection approaches frequently analyze security events independently, limiting their ability to recognize coordinated or multi-stage suspicious activities.

Sentinel-IDS addresses this challenge through an event-driven security architecture that:

- Collects and processes application security events.
- Identifies known malicious patterns using signature-based detection.
- Analyzes suspicious behavior through behavioral monitoring.
- Correlates findings across multiple detection layers.
- Calculates adaptive threat scores and severity levels.
- Generates and manages centralized security incidents.
- Preserves relevant evidence for forensic investigation.
- Provides real-time security visibility through a monitoring dashboard.

## Architecture

Sentinel-IDS follows a distributed microservices architecture in which each service performs a specialized security function.

Services communicate through Redis Streams, enabling asynchronous event processing and independent service execution.

### High-Level System Architecture

```mermaid
flowchart TD
    A["Network and Application Traffic"] --> B["API Gateway"]
    B --> C["Event Ingestion Pipeline"]

    C --> D["Event Processing Service"]

    D --> E["Signature Detection Service"]
    D --> F["Behavior Analysis Service"]

    E --> G["Cross-Layer Correlation Engine"]
    F --> G

    G --> H["Adaptive Threat Scoring"]

    H --> I["Incident Management Service"]

    I --> J["Evidence Preservation Service"]
    I --> K["Alert and Notification Service"]

    K --> L["Real-Time Monitoring Dashboard"]

    I --> M[("MySQL Database")]
    J --> M

    L --> N["Security Analytics and Visualization"]
```

### Microservices Architecture

| Microservice | Primary Responsibility |
|---|---|
| API Gateway | Entry point for incoming application requests and traffic management. |
| Event Service | Event ingestion, processing, and distribution. |
| Signature Detection | Detection of known attack patterns and malicious input signatures. |
| Behavior Analysis | Identification of abnormal application activities and suspicious behavioral patterns. |
| Cross-Layer Correlation | Correlation of security findings across independent detection services. |
| Threat Scoring | Threat assessment, severity classification, and prioritization. |
| Incident Management | Creation, tracking, and lifecycle management of security incidents. |
| Evidence Preservation | Retention of relevant security evidence for investigation. |
| Alert Service | Security alert processing and notification management. |
| Dashboard | Centralized security monitoring and real-time visualization. |

---

## Key Features

### 1. Multi-Layer Threat Detection

Sentinel-IDS combines multiple detection mechanisms to identify suspicious activities across application and network-facing components.

Supported detection categories include:

- **SQL Injection:** Identification of suspicious database query manipulation patterns.
- **Cross-Site Scripting (XSS):** Detection of potentially malicious script injection attempts.
- **Path Traversal:** Identification of suspicious directory and file access patterns.
- **Command Injection:** Detection of potentially dangerous command-related input patterns.
- **Behavioral Anomalies:** Identification of unusual application activities.

### 2. Cross-Layer Event Correlation

The Cross-Layer Correlation Engine is a central component of Sentinel-IDS.

Rather than treating every detection independently, the engine evaluates related security findings from different detection services.

Correlation can consider:

- Event relationships and timestamps.
- Source identifiers and request context.
- Detection categories.
- Repeated suspicious activities.
- Severity and confidence of individual findings.

This approach helps identify potentially coordinated security activities and provides additional context for incident investigation.

### 3. Adaptive Threat Scoring

The Threat Scoring Service evaluates security findings and assigns threat scores based on relevant detection information.

The scoring mechanism supports:

- Severity classification.
- Detection confidence assessment.
- Correlation-based risk evaluation.
- Incident prioritization.
- Identification of high-risk security activities.

Threat scores are intended to support security analysts in prioritizing investigations rather than independently establishing that an attack has occurred.

### 4. Digital Evidence Preservation

Sentinel-IDS incorporates an evidence-preservation mechanism to maintain relevant information associated with security incidents.

Evidence may include:

- Event identifiers.
- Request metadata.
- Detection results.
- Event timestamps.
- Correlation information.
- Threat assessment results.
- Incident references.

Evidence retention supports historical analysis, incident investigation, and security auditing.

### 5. Event-Driven Processing with Redis Streams

Redis Streams provides the communication infrastructure between independent microservices.

Key architectural capabilities include:

- Asynchronous event processing.
- Stream-based event distribution.
- Consumer group support.
- Independent service execution.
- Improved processing scalability.
- Decoupled service communication.

### 6. Real-Time Security Monitoring

The monitoring dashboard provides centralized visibility into security events and incidents.

Using Socket.IO, the platform supports real-time communication between backend services and the frontend monitoring interface.

Dashboard capabilities include:

- Security event monitoring.
- Incident visualization.
- Threat severity monitoring.
- Detection activity tracking.
- Security alert updates.
- Historical incident visibility.

### 7. Centralized Incident Management

The Incident Management Service consolidates security findings into manageable incidents.

It provides a centralized foundation for:

- Incident creation.
- Incident classification.
- Threat prioritization.
- Incident status tracking.
- Evidence association.
- Historical investigation.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Backend Runtime | Node.js |
| Backend Framework | Express.js |
| Frontend Framework | Next.js, React.js |
| Programming Language | JavaScript |
| Event Streaming | Redis, Redis Streams |
| Database | MySQL |
| Real-Time Communication | Socket.IO |
| Architecture | Distributed Microservices |
| Containerization | Docker |
| API Testing | Postman |
| Version Control | Git, GitHub |

---

## Project Structure

The following represents the proposed logical organization of the Sentinel-IDS platform. Actual directory names should reflect the implemented repository.

```text
sentinel-ids/
│
├── gateway/
│   └── API Gateway
│
├── server/
│   └── Core Backend Configuration
│
├── event-service/
│   └── Event Ingestion and Processing
│
├── signature-service/
│   └── Signature-Based Threat Detection
│
├── behavior-service/
│   └── Behavioral Analysis
│
├── cross-layer-correlation-service/
│   └── Security Event Correlation
│
├── threat-service/
│   └── Adaptive Threat Scoring
│
├── incident-service/
│   └── Incident Lifecycle Management
│
├── evidence-preservation-service/
│   └── Digital Evidence Management
│
├── alert-service/
│   └── Alert Processing and Notifications
│
├── dashboard/
│   └── Next.js Security Monitoring Dashboard
│
├── docs/
│   ├── architecture.png
│   ├── dashboard.png
│   ├── incidents.png
│   └── threat-monitoring.png
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## Installation and Setup

### Prerequisites

Ensure the following technologies are installed:

- Node.js (LTS recommended)
- npm
- MySQL
- Redis
- Git
- Docker (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/sentinel-ids.git

cd sentinel-ids
```

### 2. Install Dependencies

Install the required dependencies inside each service directory.

Example:

```bash
cd gateway
npm install
```

Repeat the process for the backend services and dashboard.

### 3. Configure Environment Variables

Create environment configuration files for the individual services.

Example `.env` configuration:

```env
NODE_ENV=development

PORT=4000

MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=sentinel_ids

REDIS_HOST=localhost
REDIS_PORT=6379
```

Configure service-specific environment variables according to the actual implementation.

**Important:** Never commit production credentials, database passwords, API keys, or sensitive configuration values to GitHub.

### 4. Start Redis

Using Docker:

```bash
docker run -d \
  --name sentinel-redis \
  -p 6379:6379 \
  redis:7
```

### 5. Configure MySQL

Start the MySQL server and create the required database.

```sql
CREATE DATABASE sentinel_ids;
```

Configure the database schema according to the implemented backend services.

### 6. Start Backend Services

Navigate to each microservice directory and execute its configured development command.

```bash
npm run dev
```

Ensure Redis and MySQL are available before starting services that depend on them.

### 7. Start the Dashboard

```bash
cd dashboard

npm install

npm run dev
```

Open the dashboard using the local URL displayed in the terminal.

---

## Security Testing and Evaluation

Sentinel-IDS can be evaluated through controlled security testing scenarios in an authorized environment.

| Test Category | Example Test Scenario |
|---|---|
| SQL Injection | Identification of suspicious SQL manipulation patterns. |
| Cross-Site Scripting | Detection of potentially malicious script inputs. |
| Path Traversal | Identification of suspicious file path manipulation. |
| Command Injection | Detection of potentially dangerous command-related inputs. |
| Behavioral Analysis | Identification of unusual request patterns. |
| Event Correlation | Correlation of related findings from multiple detection services. |
| Threat Scoring | Validation of severity and risk classification. |
| Incident Management | Verification of incident creation and lifecycle tracking. |

Testing should only be performed against systems you own or have explicit authorization to assess.

### Evaluation Metrics

The following metrics can be used to evaluate the detection pipeline:

- **Detection Rate:** Percentage of test threats successfully identified.
- **Precision:** Percentage of generated detections that are valid.
- **Recall:** Percentage of actual test threats successfully detected.
- **False Positive Rate:** Percentage of legitimate activities incorrectly classified as suspicious.
- **Event Processing Latency:** Time required to process incoming security events.
- **Correlation Accuracy:** Effectiveness of identifying relationships between security findings.
- **Incident Generation Time:** Time required to transform relevant findings into incidents.

---

## Research and Technical Contributions

Sentinel-IDS explores the integration of distributed computing and intelligent security monitoring.

Its primary technical contributions include:

1. **Distributed Security Architecture:** Independent microservices for specialized detection and security operations.
2. **Event-Driven Processing:** Redis Streams-based asynchronous communication between security components.
3. **Multi-Layer Detection:** Combination of signature-based and behavioral threat analysis.
4. **Cross-Layer Correlation:** Relationship analysis across independent security detection services.
5. **Adaptive Threat Assessment:** Context-aware security scoring and incident prioritization.
6. **Evidence Preservation:** Retention of relevant security information for incident investigation.
7. **Real-Time Monitoring:** Centralized security visibility through a live monitoring dashboard.

The central research objective is to improve the identification and contextual assessment of suspicious activities through coordinated analysis across multiple independent detection layers.

---

## Future Enhancements

Sentinel-IDS can be extended through the following research and development directions:

### Artificial Intelligence and Machine Learning
- Machine-learning-based anomaly detection.
- Intelligent behavioral profiling.
- Historical event pattern analysis.
- False-positive reduction using adaptive detection models.

### Advanced Threat Intelligence
- Integration with external threat intelligence feeds.
- IP reputation analysis.
- Known malicious indicator identification.
- Threat intelligence enrichment.

### Automated Incident Response
- Configurable response workflows.
- Automated incident prioritization.
- Security notification integrations.
- Analyst approval-based response mechanisms.

### Advanced Security Analytics
- Historical attack pattern visualization.
- Advanced incident relationship graphs.
- Detection performance analytics.
- Threat trend analysis.

### Scalability and Reliability
- Distributed service deployment.
- Docker Compose-based orchestration.
- Kubernetes integration.
- Redis consumer recovery and retry mechanisms.
- Improved service health monitoring.
- Horizontal scaling of event-processing services.

### Forensic Capabilities
- Tamper-evident evidence storage.
- Evidence integrity verification.
- Improved incident timelines.
- Structured forensic investigation reports.

---

## Screenshots and Demonstrations

Add actual screenshots of the implemented platform to demonstrate its functionality.

Recommended screenshots:

| Screenshot | Description |
|---|---|
| Architecture | Overall microservices architecture. |
| Dashboard | Main security monitoring interface. |
| Threat Monitoring | Threat scores and detection activity. |
| Incident Management | Security incident tracking interface. |
| Event Analysis | Security event processing and correlation. |

Suggested documentation directory:

```text
docs/
├── architecture.png
├── dashboard.png
├── threat-monitoring.png
├── incidents.png
└── event-analysis.png
```

---

## Project Information

| Attribute | Details |
|---|---|
| Project Name | Sentinel-IDS |
| Full Name | Intelligent Event-Driven Intrusion Detection and Security Monitoring System |
| Domain | Cybersecurity |
| Category | Intrusion Detection and Security Monitoring |
| Architecture | Event-Driven Distributed Microservices |
| Backend | Node.js, Express.js |
| Frontend | Next.js, React.js |
| Event Processing | Redis Streams |
| Database | MySQL |
| Real-Time Communication | Socket.IO |
| Primary Objective | Multi-layer threat detection and security event correlation |

---

## Contributing

Contributions, technical suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Test the modifications.
5. Submit a pull request.

---

## Disclaimer

Sentinel-IDS is developed for educational, research, and authorized cybersecurity testing purposes.

It is intended as a security monitoring and intrusion detection research platform. It has not been independently validated as an enterprise-grade security solution and should not replace professionally tested security infrastructure.

All security testing must be conducted in environments where explicit authorization has been granted.

---

## License

Add an appropriate open-source license to the repository if you intend to distribute or permit reuse of the project.

---

**Sentinel-IDS — Intelligent Security Monitoring Through Distributed Event Processing, Multi-Layer Threat Detection, and Cross-Layer Security Correlation.**
