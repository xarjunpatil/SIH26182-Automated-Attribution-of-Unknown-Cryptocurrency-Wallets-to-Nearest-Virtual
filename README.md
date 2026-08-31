# SIH26182 - Automated Attribution of Unknown Cryptocurrency Wallets to Nearest Virtual Asset Service Providers (VASPs) through Blockchain Intelligence APIs

[![Smart India Hackathon 2026](https://img.shields.io/badge/SIH-2026-blue.svg)](https://sih.gov.in)
[![Category](https://img.shields.io/badge/Category-Software-emerald.svg)](https://sih.gov.in)
[![Ministry / Org](https://img.shields.io/badge/Organization-Ministry%20of%20Home%20Affairs-indigo.svg)]()
[![Theme](https://img.shields.io/badge/Theme-Blockchain%20&amp;%20Cybersecurity-purple.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Landslide%20&%20Slope%20Stability%20GIS-orange.svg)]()

---

## 🎯 Problem Statement Overview
- **Problem Statement ID:** `SIH26182`
- **Title:** Automated Attribution of Unknown Cryptocurrency Wallets to Nearest Virtual Asset Service Providers (VASPs) through Blockchain Intelligence APIs
- **Sponsoring Organization:** Ministry of Home Affairs
- **Department:** Indian Cyber Crime Coordination Centre (I4C),CIS Division
- **Category:** Software
- **Theme:** Blockchain & Cybersecurity

### 📖 Official Description
• Background The rapid adoption of Virtual Digital Assets (VDAs) and decentralized blockchain ecosystems has significantly increased the complexity of cybercrime investigations globally. Law Enforcement Agencies (LEAs) frequently encounter cryptocurrency wallet addresses linked to cyber frauds, ransomware, investment scams, darknet activities, and laundering of crime proceeds.Under the existing investigation workflow, LEAs raise lawful information disclosure requests through the SAHYOG Portal to Virtual Asset Service Providers (VASPs) such as crypto exchanges, custodial wallet providers, and trading platforms. However, in many cases, the suspect wallet identified during investigations belongs to an unhosted wallet or a wallet for which the associated VASP is unknown. This creates major delays in attribution, freezing of assets, and identification of the beneficial owner.Blockchain transactions generally pass through multiple intermediary wallets before reaching centralized exchanges. Identifying the 'nearest direct deposit accepting exchange' manually through blockchain analysis is time-consuming and requires specialized expertise.• Description The proposed system envisages development of an Automated Blockchain Intelligence & VASP Attribution Engine integrated with the SAHYOG Portal through APIs.The system should:• Automatically analyze suspect cryptocurrency wallet addresses reported during investigations on the Sahyog Platform• Automatically trace blockchain transaction paths to identify:o nearest centralized exchange, o custodial wallet service, o or VASP receiving direct deposits from the suspect wallet.• Map blockchain of deposit addresses and transaction flows across multiple blockchain networks such as:o Bitcoin, o Ethereum, o Tron, o BNB Chain, o Solana, o Polygon o and other major chains.• Support identification of:o exchange clusters, o hot wallets, o deposit wallets, o mixers/tumblers, o DeFi bridges, o and cross-chain swap services.• Integrate Sahyog with blockchain intelligence APIs and graph analytics engines.• Provide automated tagging and confidence scoring for suspected VASPs.• Generate investigation-ready reports for LEAs.• Assist investigators in automatically routing lawful disclosure or freezing requests to the correct VASP through the SAHYOG Portal.The system may additionally support:• visualization of fund movement,• cross-chain transaction mapping,• risk scoring,• identification of laundering typologies,• and alerting for high-risk wallets linked to ransomware, darknet, terrorism financing, or fraud ecosystems.• Expected Solution A software-based blockchain intelligence platform integrated with the SAHYOG ecosystem capable of:• Automated identification of nearest VASP/exchange linked to unknown wallets.• API-driven blockchain tracing and attribution support.• Multi-chain transaction analysis and visualization.• Real-time generation of investigative intelligence.• Risk classification of wallets and transaction flows.• Dashboard for LEAs with case-based analytics and reporting.• Scalable architecture capable of handling large-volume blockchain transaction analysis.The solution should aim to:• reduce investigation time,• improve asset freezing efficiency,• enhance attribution capabilities,• and strengthen cross-border cybercrime investigations involving VDAs

---

## 💡 Proposed Solution Architecture
Our team has engineered a comprehensive, production-ready solution tailored specifically for **Ministry of Home Affairs**:
1. **Interactive Mission Control Dashboard (`project/index.html`):** Glassmorphic dark-mode web application featuring real-time Chart.js telemetry, interactive parameter tuning, automated simulation triggers, and exportable audit logs.
2. **FastAPI Microservice Engine (`project/app.py`):** High-throughput Python REST backend with Pydantic v2 validation, domain-specific AI anomaly scoring, cryptographic audit logs, and OpenAPI Swagger documentation.
3. **Comprehensive Technical Whitepaper (`project/solution.md`):** Complete architectural breakdown, mathematical formulations, PostgreSQL + PostGIS DDL schemas, and deployment topologies.
4. **Automated Test Suite (`project/test_app.py`):** Built-in unit and integration tests verifying all REST endpoints.
5. **Turnkey Containerization (`project/Dockerfile` & `project/docker-compose.yml`):** Ready for one-command deployment on Docker / Kubernetes.

---

## 🚀 Quick Start Guide

### Option 1: Instant Browser Demo (Zero Setup)
Simply open `project/index.html` in any modern web browser or serve it locally:
```bash
cd "SIH26182 - Automated Attribution of Unknown Cryptocurrency Wallets to Nearest Virtual/project"
python -m http.server 8080
```
Open [http://localhost:8080](http://localhost:8080) to access the command center.

### Option 2: Run Full Python FastAPI Microservice
```bash
cd "SIH26182 - Automated Attribution of Unknown Cryptocurrency Wallets to Nearest Virtual/project"
pip install -r requirements.txt
python app.py
```
- API Server: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Interactive OpenAPI Docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### Option 3: Run Automated Tests
```bash
cd "SIH26182 - Automated Attribution of Unknown Cryptocurrency Wallets to Nearest Virtual/project"
pytest test_app.py -v
```

---

## 📂 Project Repository Structure
```plaintext
SIH26182 - Automated Attribution of Unknown Cryptocurrency Wallets to Nearest Virtual/
├── README.md                           # Main problem statement pitch & guide
├── problem_statement.json              # Official SIH 2026 metadata
└── project/
    ├── index.html                      # Interactive Dark-Mode Glassmorphism Web App
    ├── app.py                          # FastAPI REST API Microservice
    ├── test_app.py                     # Pytest automated test suite
    ├── solution.md                     # Deep-dive 8-section technical whitepaper
    ├── requirements.txt                # Python backend dependencies
    ├── Dockerfile                      # Production Docker container definition
    ├── docker-compose.yml              # Multi-container orchestration
    └── README.md                       # Project execution manual
```
