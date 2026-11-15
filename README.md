# DevForge (Kiro Architecture Extension)

> **Architecture-First Web IDE with Continuous Constraint Enforcement, Real-Time Risk Scoring, and AWS Cost Governance**  
> Developed by **Team HackerStreet Rebels** for the **AWS Hackathon (Hack2Skill)**.  
> Lead Architect: **Aakash Nair** ([@Sky-Code06](https://github.com/Sky-Code06)).

---

## Executive Summary

Modern software engineering frequently suffers from **architectural drift**, premature overengineering, and uncontrolled cloud expenditures. In fast-paced development cycles, developers inadvertently violate system constraints (e.g., protocol misuse, missing security boundaries, hardcoded credentials, unbudgeted infrastructure scaling) long before code reaches review or production.

**DevForge** (the *Kiro Architecture Extension*) transforms system architecture into a **first-class, active citizen** inside the developer's workflow. Before writing code, teams define their system blueprint, scale expectations, and architectural invariants. As code is authored, DevForge continuously validates implementations against these blueprints in real time—delivering actionable mentor feedback, computing multi-dimensional risk scores, and enforcing **AWS Cost Whisperer** financial guardrails.

---

## Core Capabilities

```mermaid
flowchart TD
    subgraph Client ["Client Browser (DevForge IDE)"]
        UI["React Frontend Application"]
        Editor["Monaco Code Editor & Blueprint Designer"]
        Console["AI Architecture Mentor Console"]
    end

    subgraph CoreEngine ["Continuous Validation Core"]
        Parser["Constraint Tokenizer & Parser"]
        Validator["Static AST & Rule Validator"]
        Scorer["Multi-Dimensional Risk Scoring Engine"]
    end

    subgraph AWSGovernance ["AWS Cost & Scale Governance"]
        CostWhisperer["AWS Cost Whisperer Engine"]
        AWSPriceAPI["AWS Price List API Integration"]
        BudgetGate["Monthly Budget & Gatekeeper Alerts"]
    end

    Editor -->|Live Code & Blueprints| Parser
    Parser --> Validator
    Validator --> Scorer
    Scorer --> Console
    Editor --> CostWhisperer
    AWSPriceAPI --> CostWhisperer
    CostWhisperer --> BudgetGate
    BudgetGate --> Console
```

### 1. Interactive Architecture Blueprinting
* Enables teams to formally declare service nodes, data stores, communication protocols (e.g., gRPC, REST, WebSockets), and layer boundaries prior to coding.
* Establishes system-wide scale definitions (expected concurrent users, peak requests/sec, latency budgets).

### 2. Real-Time Constraint Validation Engine
* Parses human-readable architectural rules into strict AST constraint patterns (e.g., *"All inter-service communications must use gRPC"*, *"No service shall perform direct database queries across tenant boundaries"*).
* Flags violations instantaneously as syntax diagnostics within the editor, eliminating architectural debt at the keystroke level.

### 3. Multi-Dimensional Risk Scoring Engine
* Synthesizes static AST telemetry to compute a real-time **System Health & Risk Score**:
  * **Scalability Risk**: Evaluates bottlenecks against declared throughput targets.
  * **Overengineering Risk**: Detects unnecessary distributed patterns for sub-scale workloads.
  * **Security Compliance**: Catches exposed endpoints, hardcoded credentials, and missing TLS/HTTPS boundaries.
  * **Architectural Drift**: Quantifies deviation between the approved blueprint and actual code.

### 4. AWS Cost Whisperer (Financial Guardrails)
* Live infrastructure cost modeling integrated via the **AWS Price List API**.
* Automatically projects monthly cloud expenditures based on active architectural components (e.g., Amazon ECS/EKS clusters, DynamoDB read/write units, RDS instances, ALB listeners).
* **Cost Gate System**: Halts accidental over-provisioning by triggering interactive warnings if architectural scale pushes projected spend past user-defined budget thresholds.

---

## Technical Specifications & Documentation Index

This repository houses the complete engineering and architectural specification suite:

* 📄 **[Requirements Specification (`requirements.md`)](./requirements.md)**: Exhaustive functional requirements (FR-1 through FR-12), non-functional guarantees (NFRs for latency, security, and uptime), user personas, and success metrics.
* 🏗️ **[System Design Document (`design.md`)](./design.md)**: Deep dive into the modular client-heavy architecture, component interaction sequence diagrams, validation state machines, and API schemas.
* 📋 **[Implementation Task Breakdown (`tasks.md`)](./tasks.md)**: Structured phased roadmap (Phase 1: Validation Engine, Phase 2: AWS Cost Whisperer, Phase 3: Mentor Console UI).

---

## Architecture & Technology Stack

| Domain | Technology / Tooling | Purpose |
| :--- | :--- | :--- |
| **Frontend IDE** | React 18, TypeScript, Monaco Editor | High-performance browser-based code editing and blueprint visualization |
| **Styling & Design** | Tailwind CSS, Lucide Icons | Responsive modern dark-mode IDE interface |
| **Rule Engine** | Custom AST Parser & Static Rule Validator | Sub-second architectural compliance verification |
| **Cloud Governance** | AWS Price List API, Amazon CloudWatch SDK | Real-time cloud pricing discovery and budget threshold verification |
| **Backend Services** | Node.js, Express, WebSocket | Light-weight session coordination and blueprint persistence |

---

## Repository Structure

```text
HackerStreet-Rebels/
├── requirements.md     # Full Product Requirements Document (PRD) & NFR matrices
├── design.md           # System Architecture, component diagrams & data models
├── tasks.md            # Phased implementation roadmap & task tracking
├── .gitignore          # Environment and build exclusion rules
├── .gitattributes      # Line ending and formatting configurations
└── README.md           # Project showcase, system overview & architecture guide
```

---

## Team & Hackathon Attribution

* **Event:** AWS Hackathon (Hack2Skill)
* **Team:** HackerStreet Rebels
* **Lead Architect:** **Aakash Nair** ([@Sky-Code06](https://github.com/Sky-Code06))

---
*Built for the AWS Hackathon to empower developers with architecture-first engineering discipline.*
