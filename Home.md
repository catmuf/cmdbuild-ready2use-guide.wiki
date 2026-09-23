# Welcome to the CMDBuild READY2USE Enterprise Wiki

Welcome to the definitive operational and technical wiki for **CMDBuild** and **CMDBuild READY2USE** (ITIL ITSM Edition).

This wiki provides comprehensive documentation, architectural blueprints, deployment guides, and practical operational tutorials for system administrators, IT infrastructure architects, and Service Desk teams.

---

## 🗺️ Visual Architecture Blueprint

The following diagram illustrates how the presentation, application server, relational storage, and peripheral services interact within an enterprise CMDBuild READY2USE deployment:

```mermaid
flowchart TD
    subgraph Presentation ["1. Presentation Layer"]
        UI["Management Web App (Operators & Admins)"]
        PORTAL["Self-Service Portal (End-Users)"]
        MOBILE["CMDBuild Mobile App (Barcode / QR)"]
    end

    subgraph ReverseProxy ["Edge & Security"]
        NGINX["Nginx Reverse Proxy (SSL / TLS / WebSocket)"]
    end

    subgraph AppServer ["2. Application Layer (Apache Tomcat 10)"]
        CORE["CMDBuild Core Engine (Classes, Domains, RBAC)"]
        WORKFLOW["Shark / TWE Workflow Engine (ITIL Processes)"]
        SCHEDULER["Quartz Scheduler (Cron Jobs & Alerts)"]
        REPORTS["JasperReports Engine (PDF / XLSX Reports)"]
        REST["RESTful Web Services API v3"]
    end

    subgraph DataLayer ["3. Database Engine (PostgreSQL 16)"]
        PGSQL[("PostgreSQL Database Schema")]
        POSTGIS[("PostGIS 3 Spatial Extension")]
        UUID[("uuid-ossp Library")]
    end

    subgraph Peripherals ["4. External Integrations"]
        DMS["Alfresco DMS / CMIS Document Store"]
        DISCOVERY["OCS Inventory / Zabbix Network Discovery"]
        LDAP["Active Directory / OpenLDAP"]
    end

    UI --> NGINX
    PORTAL --> NGINX
    MOBILE --> NGINX
    NGINX --> CORE
    
    CORE --> WORKFLOW
    CORE --> SCHEDULER
    CORE --> REPORTS
    CORE --> REST

    CORE --> PGSQL
    PGSQL --- POSTGIS
    PGSQL --- UUID

    CORE -.-> DMS
    CORE -.-> DISCOVERY
    CORE -.-> LDAP
```

---

## 🧭 Learning & Operational Roadmap

Follow this structured roadmap whether you are setting up your first test lab or preparing a multi-site enterprise production rollout:

```mermaid
flowchart LR
    A["1. Sizing & Prerequisites"] --> B["2. Deploy WAR / Docker"]
    B --> C["3. Database Init (Demo/Empty)"]
    C --> D["4. Production Hardening"]
    D --> E["5. Model Infrastructure & Assets"]
    E --> F["6. Deploy ITIL Workflows"]
    F --> G["7. Launch Self-Service Portal"]
```

---

## 📚 Wiki Chapter Index

| Chapter | Focus Area | Highlights |
| :--- | :--- | :--- |
| **[01. Architecture & Core Concepts](01.-Architecture-&-Core-Concepts)** | CMDB Metamodel | Classes, Inheritance, Domains, Attributes, Cards |
| **[02. System Requirements](02.-Prerequisites-&-System-Requirements)** | Infrastructure Prep | Sizing matrix, OpenJDK 17, PostgreSQL 16 + PostGIS, Tomcat |
| **[03. Installation Guide](03.-Step-by-Step-Installation-Guide)** | Installation Methods | Web GUI Wizard, Headless CLI (`cmdbuild.sh dbconfig`) |
| **[04. Docker Quickstart](04.-Docker-Quickstart)** | Container Stack | 1-command startup with `docker-compose.yml` |
| **[05. Production Hardening](05.-Production-Hardening-&-Reverse-Proxy)** | Security & Reliability | Systemd unit, Nginx SSL, Hot Backups, JVM Tuning |
| **[06. Mastering ITIL Workflows](06.-Mastering-ITIL-Workflows)** | Service Desk Ops | Incident, Request Fulfillment, Change (CAB), Problem |
| **[07. Datacenter & Rack Modeling](07.-Physical-Datacenter-&-Rack-Modeling)** | Infrastructure Management | Sites $\rightarrow$ Buildings $\rightarrow$ Rooms $\rightarrow$ 42U Racks $\rightarrow$ Server Units |
| **[08. Visual Graph & Impact](08.-Visual-Dependency-&-Impact-Simulation)** | Dependency Analytics | Multi-tier mapping, Outage impact cascade simulation |
| **[09. Self-Service Portal](09.-Self-Service-Portal-Guide)** | End-User Experience | Catalog ordering, incident reporting, asset tracking |
| **[10. Admin & Metamodel Config](10.-Administration-&-Metamodel-Customization)** | Customization | Dynamic attributes, RBAC, Form layouts, CSV import |
| **[11. Troubleshooting & FAQ](11.-Troubleshooting-&-FAQ)** | Diagnostic Guide | Out-of-memory, PostGIS errors, JasperReports font crash |

---

## ⚡ 60-Second Docker Launch

If you want to explore the platform immediately with sample data, clone the repository and run:

```bash
git clone https://github.com/catmuf/cmdbuild-ready2use-guide.git
cd cmdbuild-ready2use-guide
docker compose up -d
```

Navigate to `http://localhost:8080/cmdbuild` and log in with default credentials:
* **Username:** `admin`
* **Password:** `admin`
