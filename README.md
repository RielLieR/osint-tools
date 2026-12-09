<div align="center">

# 🔎 OSINT Fusion

### Modular Open-Source Intelligence Toolkit for Multi-Source Investigation, Correlation, Analysis, and Reporting

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge\&logo=vite\&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge\&logo=tailwindcss\&logoColor=white)](https://tailwindcss.com/)
[![Version](https://img.shields.io/badge/CLI-v1.0.0-00D4AA?style=for-the-badge)](#)
[![GitHub Stars](https://img.shields.io/github/stars/Riel0303ru/osint-tools?style=for-the-badge\&logo=github)](https://github.com/Riel0303ru/osint-tools/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Riel0303ru/osint-tools?style=for-the-badge\&logo=github)](https://github.com/Riel0303ru/osint-tools/commits/main)

**OSINT Fusion** is a modular OSINT framework designed to collect, normalize, correlate, analyze, visualize, and report intelligence from multiple public or authorized data sources.

It combines a Python-based investigation engine with a modern React dashboard prototype, supporting workflows for usernames, emails, domains, phone numbers, IP addresses, companies, images, documents, videos, dark-web exposure, AI-assisted analysis, relationship graphs, and cross-module correlation.

[Features](#-features) •
[Architecture](#-architecture) •
[Installation](#-installation) •
[Configuration](#-configuration) •
[Usage](#-usage) •
[Project Structure](#-project-structure) •
[Roadmap](#-roadmap)

</div>

---

## 📌 Overview

OSINT Fusion is built around the idea that useful intelligence rarely comes from a single lookup.

Instead of treating each target independently, the project organizes investigation into modular workflows that can:

* collect information from multiple sources,
* evaluate confidence and risk,
* preserve scan history,
* compare changes over time,
* correlate identities and entities,
* generate relationship graphs,
* perform AI-assisted analysis,
* and export investigation results into structured reports.

The project currently contains two major layers:

| Layer                          | Technology         | Status               |
| ------------------------------ | ------------------ | -------------------- |
| Core OSINT Engine              | Python             | ✅ Implemented        |
| Interactive CLI                | Rich / Python      | ✅ Implemented        |
| Scan History                   | SQLite             | ✅ Implemented        |
| Report Generation              | HTML / PDF         | ✅ Implemented        |
| AI Analysis                    | Gemini integration | ✅ Optional           |
| Frontend Dashboard             | React + TypeScript | 🚧 UI prototype      |
| Frontend ↔ Backend Integration | API layer          | 🚧 Not yet connected |

> [!IMPORTANT]
> The React frontend currently contains demonstration/mock data for the dashboard experience.
> The Python CLI and core workflows are the primary operational investigation engine in the current repository.

---

## ✨ Features

### 🧑 Username Intelligence

Investigate usernames across multiple online platforms and correlate discovered identities.

Core capabilities include:

* asynchronous username scanning,
* configurable scan budgets,
* platform prioritization,
* username variation generation,
* search-engine reconnaissance,
* identity correlation,
* linked-account discovery,
* digital-persona classification,
* confidence scoring.

---

### 📧 Email Intelligence

Analyze email addresses using local checks and optional third-party intelligence providers.

Capabilities include:

* email validation,
* email reputation analysis,
* breach-related intelligence,
* disposable-email detection,
* domain risk analysis,
* Gravatar discovery,
* Hunter integration,
* Have I Been Pwned integration,
* Abstract Email Intelligence integration,
* BreachDirectory / RapidAPI integration,
* EmailRep integration.

---

### 🌐 Domain Intelligence

Perform domain reconnaissance and basic exposure analysis.

Capabilities represented in the current engine include:

* WHOIS analysis,
* DNS reconnaissance,
* HTTP checks,
* SSL-related intelligence,
* subdomain discovery,
* technology fingerprinting,
* security-header analysis,
* email-security inspection,
* DNS zone-transfer checks,
* Wayback-related intelligence,
* Shodan / VirusTotal integration hooks,
* domain intelligence scoring.

> [!NOTE]
> Shodan and VirusTotal hooks exist in the domain workflow, but their API-key loading is not fully wired into the current `domain_scanner.py` implementation.

---

### 📱 Phone Intelligence

Analyze phone-number metadata and associated intelligence.

Capabilities include:

* phone-number validation,
* number formatting and metadata,
* country / region identification,
* carrier-related intelligence,
* Numverify integration,
* Abstract Phone Intelligence integration,
* breach-related checks,
* intelligence scoring.

---

### 🌍 IP Intelligence

Analyze IP addresses from infrastructure and threat perspectives.

Capabilities include:

* IP metadata,
* geolocation intelligence,
* infrastructure analysis,
* service analysis,
* exposure detection,
* reputation checks,
* threat scoring,
* Abstract IP Intelligence integration,
* AbuseIPDB integration,
* modular provider and analyzer architecture.

---

### 🏢 Company Intelligence

Collect and correlate public technical intelligence related to organizations.

Capabilities include:

* company intelligence workflow,
* DNS analysis,
* SSL analysis,
* subdomain enumeration,
* infrastructure discovery,
* technology detection,
* SaaS fingerprinting,
* exposure analysis,
* security analysis,
* company correlation,
* risk scoring,
* optional Abstract Company API integration.

---

### 🖼️ Image Intelligence

Extract technical and visual intelligence from image files.

Capabilities include:

* EXIF metadata extraction,
* OCR,
* face detection,
* object detection,
* perceptual hashing,
* reverse-search support,
* steganography checks,
* image intelligence scoring.

The repository also includes a YOLOv8 model (`yolov8n.pt`) for computer-vision workflows.

---

### 📄 Document Intelligence

Inspect documents and extract potentially relevant intelligence.

Capabilities include:

* document parsing,
* metadata extraction,
* sensitive-data detection,
* email detection,
* phone-number detection,
* username detection,
* URL extraction,
* API-key / token pattern detection,
* risk analysis,
* structured intelligence output.

Supported libraries in the project include tooling for PDF, DOCX, metadata, and text extraction.

---

### 🎬 Video Intelligence

Perform multi-stage analysis of video material.

The video subsystem contains dedicated:

* extractors,
* analyzers,
* correlators,
* AI modules,
* providers,
* data models,
* reporting components.

The current dependency stack supports workflows involving:

* FFmpeg,
* OpenCV,
* OCR,
* YOLO object detection,
* Whisper / Faster-Whisper,
* language detection,
* geolocation reasoning,
* AI-assisted timeline generation,
* AI-assisted report generation.

---

### 🌑 Dark Web Intelligence

Analyze configured breach or dark-web exposure sources.

Capabilities include:

* breach processing,
* exposure analysis,
* leak parsing,
* identity correlation,
* timeline construction,
* confidence scoring,
* risk scoring,
* optional DeHashed provider integration.

> [!WARNING]
> This module should only be used with lawful data sources, valid API access, and appropriate authorization.

---

### 🧠 AI-Assisted Analysis

OSINT Fusion includes an AI analysis layer built around configurable Gemini access.

Capabilities include:

* prompt construction,
* intelligence summarization,
* risk analysis,
* AI-generated reporting,
* video reasoning,
* timeline narration,
* geospatial reasoning support.

AI functionality is optional. Core modules can still operate without a Gemini API key, although AI-specific features may be unavailable or use fallback behavior.

---

### 🔗 Cross-Module Correlation

The correlation subsystem is designed to combine findings from different investigation modules.

It includes:

* entity extraction,
* normalization,
* matching,
* identity clustering,
* relationship construction,
* confidence evaluation,
* graph generation,
* correlation reports.

This allows separate findings—such as usernames, emails, phones, domains, or infrastructure—to be represented as connected intelligence instead of isolated results.

---

### 🕸️ Relationship Graphs

The graph subsystem supports:

* graph construction,
* relationship visualization,
* historical graph comparison,
* delta analysis.

`NetworkX` is used within the Python dependency stack for graph-oriented processing.

---

### 🕒 History & Delta Analysis

OSINT Fusion stores scan history in SQLite.

The storage layer supports:

* timestamped scan persistence,
* historical snapshots,
* repeated-target comparison,
* change detection,
* metadata persistence,
* delta analysis.

Default history database:

```text
data/osint_history.db
```

---

### 📊 Reporting & Export

The project can transform investigation results into reusable output formats.

Current reporting/export capabilities include:

* CSV exports,
* Excel summaries,
* JSON-oriented workflow outputs,
* HTML reports,
* PDF reports,
* terminal-formatted summaries,
* structured scan history.

Professional reports are generated under:

```text
Osint/results/reports/<target>/
```

Typical generated report files:

```text
osint_report.html
osint_report.pdf
```

---

## 🧭 CLI Modules

The main CLI currently exposes the following investigation menu:

|  # | Module                   |
| -: | ------------------------ |
|  1 | Username Intelligence    |
|  2 | Email Intelligence       |
|  3 | Domain Intelligence      |
|  4 | Phone Intelligence       |
|  5 | Image Intelligence       |
|  6 | AI Analysis              |
|  7 | Relationship Graph       |
|  8 | History & Delta          |
|  9 | PDF Report Generator     |
| 10 | IP Intelligence          |
| 11 | Company Intelligence     |
| 12 | Cross-Module Correlation |
| 13 | Document Intelligence    |
| 14 | Dark Web Intelligence    |
| 15 | Video Intelligence       |

---

## 🏗 Architecture

```mermaid
flowchart TD
    A[Investigator] --> B[OSINT Fusion CLI]

    B --> C[OSINTFusionApp]

    C --> U[Username]
    C --> E[Email]
    C --> D[Domain]
    C --> P[Phone]
    C --> I[Image]
    C --> IP[IP]
    C --> CO[Company]
    C --> DOC[Document]
    C --> DW[Dark Web]
    C --> V[Video]

    U --> R[ScanResult]
    E --> R
    D --> R
    P --> R
    I --> R
    IP --> R
    CO --> R
    DOC --> R
    DW --> R
    V --> R

    R --> S[(SQLite History)]
    R --> X[Export Manager]
    R --> CR[Correlation Engine]
    R --> AI[AI Analysis]

    CR --> G[Relationship Graph]
    AI --> REP[Report Generator]
    S --> REP
    X --> OUT[CSV / Excel / Structured Output]
    REP --> HTML[HTML Report]
    REP --> PDF[PDF Report]

    F[React Dashboard Prototype] -. future API integration .-> C
```

### Investigation Pipeline

```text
Target
  ↓
Workflow
  ↓
Scanner / Provider
  ↓
Analyzer
  ↓
Normalized ScanResult
  ↓
Confidence / Risk Evaluation
  ↓
Storage
  ↓
Correlation
  ↓
AI Analysis
  ↓
Graph / Export / Report
```

---

## 🧰 Technology Stack

### Backend / Intelligence Engine

* Python
* AsyncIO
* aiohttp
* httpx
* Requests
* Rich
* Typer
* SQLite
* NetworkX
* dnspython
* python-whois
* phonenumbers
* PyGithub

### Computer Vision

* OpenCV
* Pillow
* EasyOCR
* Tesseract
* EXIFRead
* ImageHash
* Ultralytics YOLOv8
* Google Cloud Vision

### Document Processing

* PyPDF2
* pdfplumber
* PyMuPDF
* python-docx
* hachoir

### Video / Audio

* FFmpeg
* ffmpeg-python
* pydub
* OpenAI Whisper
* Faster-Whisper
* language detection

### AI

* Google Generative AI / Gemini

### Reporting

* Jinja2
* Markdown
* WeasyPrint
* pdfkit
* OpenPyXL

### Frontend

* React 18
* TypeScript
* Vite
* Tailwind CSS
* Framer Motion
* Zustand
* TanStack Query
* React Router
* Recharts
* XYFlow
* Radix UI
* Lucide React

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/Riel0303ru/osint-tools.git
cd osint-tools
```

---

### 2. Create a Python virtual environment

The repository does not currently pin a specific Python version, so use a modern Python environment compatible with the packages in `Osint/requirements.txt`.

#### Windows

```powershell
python -m venv .venv
.venv\Scripts\activate
```

#### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

### 3. Install Python dependencies

From the repository root:

```bash
pip install --upgrade pip
pip install -r Osint/requirements.txt
```

Some modules depend on external system tools.

Recommended optional tools:

* **FFmpeg** — video/audio processing
* **Tesseract OCR** — OCR fallback
* **WeasyPrint runtime requirements** — PDF report rendering, depending on your OS

Make sure required executables are available in your system `PATH`.

---

## 🔐 Configuration

OSINT Fusion loads environment variables from:

```text
Osint/.env.local
```

Create the file manually:

```bash
touch Osint/.env.local
```

On Windows, simply create a file named:

```text
.env.local
```

inside the `Osint` directory.

### Example `.env.local`

```env
# AI
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
GEMINI_FALLBACK_MODEL=gemini-2.5-flash

# Email Intelligence
ABSTRACT_EMAIL_KEY=
HIBP_API_KEY=
BREACHDIRECTORY_RAPIDAPI_KEY=
EMAILREP_API_KEY=
HUNTER_API_KEY=

# Phone Intelligence
NUMVERIFY_API_KEY=
ABSTRACT_PHONE_INTELLIGENCE_KEY=

# IP Intelligence
ABSTRACT_IP_KEY=
ABUSEIPDB_API_KEY=

# Company Intelligence
ABSTRACT_COMPANY_KEY=

# Dark Web Intelligence
DEHASHED_API_KEY=

# Google Cloud Vision
GOOGLE_APPLICATION_CREDENTIALS=Osint/config/gcp_service_account.json
```

> [!TIP]
> Most API-based integrations are optional. Missing keys may disable only the related provider rather than the entire application.

> [!CAUTION]
> Never commit `.env.local`, API keys, service-account files, access tokens, or private credentials to Git.

The repository `.gitignore` already excludes `.env*` files and:

```text
Osint/config/gcp_service_account.json
```

---

## ▶️ Usage

### Start the Python CLI

Run the command from the **repository root**:

```bash
python Osint/main.py
```

You will be presented with the OSINT Fusion interactive menu.

Example flow:

```text
MAIN MENU

[1] Username Intelligence
[2] Email Intelligence
[3] Domain Intelligence
[4] Phone Intelligence
[5] Image Intelligence
...
[15] Video Intelligence
[0] Exit
```

Choose a module and follow the interactive prompts.

---

## 💻 Frontend Dashboard

The repository also contains a modern dashboard interface in:

```text
frontend/
```

Install frontend dependencies:

```bash
cd frontend
npm install
```

Start the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Run type checking:

```bash
npm run typecheck
```

Run ESLint:

```bash
npm run lint
```

### Frontend Development Status

The current dashboard includes routes for:

```text
/
├── username
├── email
├── domain
├── ip
├── phone
├── company
├── image
├── document
├── video
├── darkweb
├── correlation
├── graph
├── ai
├── reports
└── settings
```

However, dashboard statistics and several interface components currently use:

```text
frontend/src/lib/mockData.ts
```

The frontend should therefore currently be treated as a **UI/dashboard prototype** until an API layer connects it to the Python intelligence engine.

---

## 📂 Project Structure

```text
osint-tools/
│
├── Osint/
│   ├── main.py
│   ├── requirements.txt
│   │
│   ├── config/
│   │   └── settings.json
│   │
│   ├── core/
│   │   ├── ai/
│   │   ├── base/
│   │   ├── company/
│   │   ├── correlation/
│   │   ├── darkweb/
│   │   ├── document/
│   │   ├── domain/
│   │   ├── email/
│   │   ├── graph/
│   │   ├── image/
│   │   ├── ip/
│   │   ├── phone/
│   │   ├── report/
│   │   ├── username/
│   │   └── video/
│   │
│   ├── data/
│   ├── ui/
│   └── utils/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── store/
│   │   └── types/
│   │
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.ts
│
├── test_vision.py
├── tree.py
├── yolov8n.pt
├── .gitignore
└── README.md
```

---

## 🧩 Core Design

OSINT Fusion separates responsibilities into multiple layers.

### Workflow Layer

Coordinates one complete investigation process.

Examples:

```text
username_workflow.py
email_workflow.py
domain_workflow.py
phone_workflow.py
ip_workflow.py
company_workflow.py
document_workflow.py
darkweb_workflow.py
video_workflow.py
```

### Scanner / Provider Layer

Collects raw intelligence from local analysis or external providers.

### Analyzer Layer

Transforms collected information into useful intelligence.

### Intelligence Layer

Combines findings into higher-level summaries and scores.

### Correlation Layer

Finds relationships across entities and modules.

### Storage Layer

Preserves timestamped scan history in SQLite.

### Reporting Layer

Turns investigation data into human-readable HTML/PDF reports.

---

## 🗃 Data & Persistence

Scan history is stored through a SQLite-backed storage system.

Default path:

```text
data/osint_history.db
```

Stored information includes fields such as:

* target,
* platform/source,
* status,
* URL,
* confidence,
* intelligence score,
* extra metadata,
* scan timestamp.

This enables historical comparison and delta analysis between multiple investigations of the same target.

---

## 📤 Exported Results

The export layer currently supports structured investigation output including:

```text
CSV
Excel
HTML
PDF
SQLite history
module-specific JSON / structured files
```

Exact output paths can vary by module.

Report output is generally organized under:

```text
Osint/results/
```

---

## ⚙️ Runtime Configuration

Basic project behavior can be adjusted through:

```text
Osint/config/settings.json
```

Current configuration categories include:

* project metadata,
* CLI colors,
* request timeout,
* retry behavior,
* SSL verification,
* output settings,
* enabled modules,
* user-agent configuration.

Example:

```json
{
  "project_name": "OSINT Fusion",
  "version": "1.0",
  "runtime": {
    "timeout": 10,
    "retries": 2,
    "verify_ssl": true
  }
}
```

---

## 🛡️ Responsible Use

OSINT Fusion is intended for:

* security research,
* defensive intelligence,
* digital-footprint awareness,
* educational research,
* authorized investigations,
* threat intelligence,
* exposure assessment,
* public-data analysis.

Do not use this project to:

* gain unauthorized access to systems,
* bypass authentication,
* stalk or harass individuals,
* violate platform terms or applicable law,
* collect restricted/private data without authorization,
* conduct malicious surveillance,
* abuse third-party APIs.

The user is responsible for ensuring that all investigations are lawful and properly authorized.

---

## 🚧 Current Development Notes

The project already has a broad modular architecture, but several areas would benefit from continued engineering work:

* connect the React frontend to the Python engine through an API,
* replace frontend mock data with real investigation data,
* add automated unit/integration tests,
* add CI workflows,
* pin dependency versions,
* remove duplicate requirements,
* standardize API-provider configuration,
* improve provider failure handling,
* expand documentation for individual modules,
* add sample investigation fixtures,
* add a formal project license.

---

## 🗺 Roadmap

### Core Platform

* [x] Modular Python OSINT engine
* [x] Interactive CLI
* [x] Username intelligence
* [x] Email intelligence
* [x] Domain intelligence
* [x] Phone intelligence
* [x] IP intelligence
* [x] Company intelligence
* [x] Image intelligence
* [x] Document intelligence
* [x] Video intelligence
* [x] Dark-web intelligence layer
* [x] Cross-module correlation
* [x] Relationship graphs
* [x] Scan history and delta analysis
* [x] HTML / PDF reporting
* [x] AI-assisted analysis

### Platform Evolution

* [ ] Backend REST API
* [ ] Frontend ↔ backend integration
* [ ] Authentication / workspace management
* [ ] Real-time scan progress
* [ ] Persistent dashboard analytics
* [ ] Investigation case management
* [ ] Graph exploration UI
* [ ] Provider health monitoring
* [ ] Plugin/provider SDK
* [ ] Docker deployment
* [ ] Automated testing
* [ ] GitHub Actions CI
* [ ] Formal release/versioning workflow
* [ ] Public documentation site

---

## 🤝 Contributing

Contributions, improvements, bug reports, and ideas are welcome.

### Suggested workflow

```bash
git clone https://github.com/Riel0303ru/osint-tools.git
cd osint-tools

git checkout -b feature/your-feature
```

Make your changes, then commit:

```bash
git add .
git commit -m "feat: add your feature"
```

Push the branch:

```bash
git push origin feature/your-feature
```

Then open a Pull Request.

When contributing, please avoid committing:

* API keys,
* `.env` files,
* private investigation results,
* personal data,
* access tokens,
* service-account credentials,
* generated datasets containing sensitive information.

---

## 🐛 Issues & Feature Requests

Found a bug or have an idea?

Use the repository issue tracker:

```text
https://github.com/Riel0303ru/osint-tools/issues
```

When reporting bugs, include:

* operating system,
* Python version,
* module being used,
* expected behavior,
* actual behavior,
* sanitized error output,
* reproduction steps.

Do **not** include API keys, credentials, or private target information.

---

## 📜 License

This repository currently does **not** include a formal license file.

Until a license is added, standard copyright restrictions apply to the source code.

If the project is intended for open-source reuse and contribution, consider adding an explicit license such as MIT, Apache-2.0, GPL-3.0, or another license appropriate for the project's goals.

---

## 👤 Maintainer

Created and maintained by **Riel0303ru**.

GitHub:

```text
https://github.com/RielLieR
```

Repository:

```text
https://github.com/RielLieR/osint-tools
```

---

<div align="center">

### 🔎 OSINT Fusion

**Collect. Correlate. Analyze. Understand.**

Built for modular, explainable, and extensible open-source intelligence workflows.

⭐ If you find this project useful, consider starring the repository.

</div>
