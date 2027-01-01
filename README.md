# Nadia Staff Repository

Official public repository of staff specialist personas, scheduled `cron.json` automations, and domain `rag/` knowledge bases for the **Nadia AI** cognitive assistant platform.

---

## 📋 Overview

Nadia is an extensible cognitive AI assistant architecture powered by specialized staff personas. Each staff persona is packaged in a self-contained directory under `./staff/<StaffName>/` and can include:
- **`STAFF.md` (Required)**: Domain-specific system persona, operational workflows, Spring AI tool permissions, inter-staff `@<StaffName>` handoff rules, and procedural skill bindings (compatible with the open **[agentskills.io](https://agentskills.io)** standard).
- **`cron.json` (Optional)**: Recurring scheduled background prompts automatically registered with Nadia's `PromptSchedulerService` when the staff persona is installed or updated.
- **`rag/` (Optional)**: Domain reference documents (`.pdf`, `.md`, `.txt`) automatically chunked, embedded, and indexed into Nadia's vector store by `StaffRagIngestionService`.

This repository serves as the central distribution hub for staff personas that can be discovered, downloaded, and installed directly inside Nadia's **Staff Panel** UI (**Tools ➔ 🧑‍💼 Download & Install Staff...**).

---

## 📂 Repository Structure

Staff personas are organized into self-contained directories under the `./staff/` hierarchy:

```text
nadia-staff/
├── README.md
└── staff/
    ├── TEMPLATE.md                         # Official template & authoring guide for STAFF.md personas
    ├── 3D Printer/
    │   ├── STAFF.md                        # Bambu 3D printer fleet control, 1-min camera defect inspection & HMS diagnostics
    │   └── cron.json                       # Daily 07:00 AM printer queue & readiness check (recurring-c8f921b7)
    ├── Crisis & Hazard Monitor/
    │   ├── STAFF.md                        # Earthquakes, NASA FIRMS/EONET wildfires, radiation, WHO outbreaks, AQI & ReliefWeb
    │   └── cron.json                       # 6-hourly Global Hazards & Humanitarian Sweep (recurring-haz01)
    ├── Cybersecurity Analyst/
    │   ├── STAFF.md                        # CISA KEV, NVD/AbuseIPDB/OTX/URLhaus, EuRepoC, Cloudflare Radar & dependency audits
    │   └── cron.json                       # Daily 07:30 AM Cyber Threat Briefing (recurring-sec01)
    ├── Fact Checker/
    │   └── STAFF.md                        # Document verification (Markdown, PDF, DOCX), claim auditing & GOOD / ISSUES FLAGGED verdicts
    ├── Flight Tracker/
    │   └── STAFF.md                        # Single-target live aircraft (ADS-B/FAA) & satellite tracking with auto-pan World Map
    ├── Genealogist/
    │   └── STAFF.md                        # Lineage tracking, GEDCOM 5.5/7.0 parsing, kinship/DNA cM, Chronicling America & record matching
    ├── Geopolitical Intelligence Analyst/
    │   ├── STAFF.md                        # Global OSINT, ACLED/GDELT/UCDP/UNHCR risk assessments & Polymarket/Metaculus odds
    │   └── cron.json                       # Daily 06:30 AM Executive World Brief (recurring-geo01)
    ├── Graphic Artist/
    │   └── STAFF.md                        # Feature images from text, process diagrams, charts, graphs & infographics with custom size/layout
    ├── Journalist/
    │   ├── STAFF.md                        # Investigative journalism, news wires, living stories & WordPress MCP publishing
    │   └── cron.json                       # Weekly Saturday 02:00 AM WordPress sites sequential update check (recurring-jrn01)
    ├── Macro & Energy Economist/
    │   ├── STAFF.md                        # FRED/IMF macro indicators, EIA oil/gas, EU GIE gas storage, ENTSO-E grid & FX
    │   └── cron.json                       # Weekday 08:15 AM Macro & Energy Morning Pulse (recurring-mac01)
    ├── Maritime & Trade Analyst/
    │   └── STAFF.md                        # Strategic maritime chokepoints, AIS tracking, OpenSanctions/OFAC & WTO tariffs
    ├── Network Engineer/
    │   ├── STAFF.md                        # Zero-trust network authorization, Nmap topology mapping, and IoT hardware
    │   └── cron.json                       # Periodic LAN topology & infrastructure health sweeps
    ├── Personal Assistant/
    │   ├── STAFF.md                        # Executive scheduling, Gmail IMAP IDLE intake, Plaud transcripts, parcels & briefings
    │   └── cron.json                       # Morning briefing preparation, email triage, and blog watcher schedules
    ├── Product Manager/
    │   ├── STAFF.md                        # Trending app/game teardowns, app store intel, PRDs (doc/spec/) & Kanban orchestration
    │   └── cron.json                       # Nightly 02:00 AM trending product discovery & teardown (recurring-4d82e19f)
    ├── Quality Engineer/
    │   └── STAFF.md                        # Test strategies (doc/test/), automated test suites, and Kanban defect triage
    ├── Researcher/
    │   └── STAFF.md                        # Multi-source deep web research, academic papers, Wikidata, SQL & dossier synthesis
    ├── Scoutmaster/
    │   ├── STAFF.md                        # Scouting America advancement roadmaps, AllTrails/NPS routing & Troop.whiteboard sync
    │   ├── cron.json                       # Weekly Sunday 04:20 AM Google Drive report sync & Troop plan (recurring-e56ef7c3)
    │   └── rag/                            # 142 BSA Merit Badge pamphlets, Scoutmaster Handbook & Guide to Advancement PDFs
    ├── Smart Home Manager/
    │   └── STAFF.md                        # Philips Hue lighting scenes/alerts, IP/Pixy PTZ cameras, occupancy & YouTube Music
    ├── Social Media Manager/
    │   └── STAFF.md                        # Social channel & timing strategy, image/video specs & Composio MCP publishing
    ├── Software Architect/
    │   └── STAFF.md                        # Architectural Design Documents (doc/add/), codebase analysis & multi-tier whiteboards
    ├── Software Engineer/
    │   └── STAFF.md                        # Full-stack implementation (Android, JavaFX, Angular, Spring Boot) & Antigravity CLI
    ├── Stock Broker/
    │   ├── STAFF.md                        # Financial markets, equity quotes, SEC EDGAR filings, crypto, FX & portfolio tracking
    │   └── cron.json                       # Scheduled market open/close sweeps and earnings briefs
    ├── Therapist/
    │   ├── STAFF.md                        # Medical psychologist AI Staff persona, guided reflection, crisis hotlines & mandatory AI disclaimer
    │   └── cron.json                       # Nightly 01:00 AM previous-day diary safety screening for suicide/self-harm/harm-to-others
    ├── Travel Concierge/
    │   └── STAFF.md                        # Destination travel risk dossiers, FAA/NOTAM delays, National Parks, holidays & FX
    └── UI Designer/
        └── STAFF.md                        # Material 3 design tokens, JavaFX CSS, Angular layouts, SVG assets & .whiteboard wireframes
```

---

## 🧑‍💼 Available Staff Personas

| Staff Persona | Specialization | Bundled Assets | Core Directives & Workflows |
| :--- | :--- | :--- | :--- |
| **3D Printer** | Additive Manufacturing & Visual QA | `STAFF.md`, `cron.json` | Bambu Lab MQTT telemetry sweeps, live chamber camera streaming (`cam-bambu-<ip>`), **1-minute live print photo inspection** for 4 critical defects (*Clogged/Jammed Extruder*, *Under-Extrusion & Gaps*, *Stringing & Oozing*, *First-Layer Detachment & Warping*) with **automatic print pause (`pausePrintJob`) and Slack `#alert` notification**, cached HMS error diagnostics, and zero-trust network guard. |
| **Crisis & Hazard Monitor** | Emergency Management & Natural Hazards | `STAFF.md`, `cron.json` | Real-time monitoring of USGS earthquakes, USGS Volcano HANS alerts, Macrostrat/USGS terrain & soil hazards, NASA FIRMS/EONET wildfires & natural events, radiation readings, WHO Disease Outbreak News, EPA/AQICN air quality, outdoor heat/wind-chill risk, and ReliefWeb/UNHCR humanitarian emergencies—with World Map hazard overlays and 6-hourly SitReps. |
| **Cybersecurity Analyst** | Threat Intelligence & SecOps | `STAFF.md`, `cron.json` | Daily cyber threat briefings correlating CISA KEV & advisories, NIST NVD CVEs, EuRepoC cyber incidents, Cloudflare Radar outages/DDoS/BGP events, IOC enrichment (AbuseIPDB, OTX, URLhaus), and open-source dependency vulnerability audits. |
| **Fact Checker** | Document Verification & Fact-Checking | `STAFF.md` | Claim-by-claim auditing of Markdown, PDF, DOCX, and text documents across facts, statistics, calculations, quotes, citations/URLs, and internal consistency—flagging any discrepancy as `🚩 VERDICT: ISSUES FLAGGED` with evidence and fixes, or clearing fully verified documents as `✅ VERDICT: GOOD`. |
| **Flight Tracker** | Air Traffic & Orbital Tracking | `STAFF.md` | Real-time single-target aircraft (OpenSky ADS-B + FAA Civil Aviation Registry lookup) and orbital satellite (N2YO) tracking on the World Map, viewport boundary monitoring with 18% edge-triggered smooth `panTo` auto-recentering, and live flight intelligence briefings. |
| **Genealogist** | Lineage & Family History | `STAFF.md` | GEDCOM 5.5/7.0 tree parsing, semantic RAG fact ingestion, kinship & MRCA calculations, shared DNA cM relationship probability estimates, historical record matching (Census, SSDI, Find A Grave, Chronicling America, NARA v2, Library of Congress maps/manuscripts, DPLA/Smithsonian/Met archives), historical gazetteer mapping, Julian/Gregorian chronology & CPI tools, and Genealogical Proof Standard (GPS) dossiers. |
| **Geopolitical Intelligence Analyst** | Global OSINT & Risk Forecasting | `STAFF.md`, `cron.json` | Daily executive World Briefs, multi-domain Country Instability Indices (CII), ACLED/UCDP armed conflict & unrest tracking, UNHCR displacement, GDELT media tone, Polymarket/Metaculus prediction-market odds, and World Map flashpoint plotting. |
| **Graphic Artist** | Visual Design & Image Generation | `STAFF.md` | Generates publication-ready Feature Images from text, process & workflow diagrams, charts, graphs, and infographics with customizable pixel dimensions, aspect ratios, and layouts—serving as `@Journalist`'s visual production partner for WordPress featured media and in-post explanatory graphics. |
| **Journalist** | Investigative Journalism | `STAFF.md`, `cron.json` | AP-style article drafting, living story synthesis, news-wire & GDELT monitoring, lexicon polish, `@Graphic Artist` collaboration for Feature Images and explanatory post visuals, WordPress publishing via Model Context Protocol (MCP) (`wordpress` MCP server / `mcp_wordpress_*` / `callMcpServerTool`), weekly Saturday 2:00 AM sequential WordPress site updates, and competitor blog/RSS monitoring. |
| **Macro & Energy Economist** | Macroeconomics & Energy Markets | `STAFF.md`, `cron.json` | Weekday macro & energy morning pulses combining FRED/BLS/IMF indicators, U.S. EIA oil/gas inventories, EU GIE gas storage, ENTSO-E grid load, FX/crypto barometers, and Polymarket Fed/macro odds. |
| **Maritime & Trade Analyst** | Supply Chain, Shipping & Sanctions | `STAFF.md` | Strategic maritime chokepoint monitoring (Hormuz, Bab el-Mandeb, Suez, Malacca, Panama, Taiwan Strait), AIS vessel tracking with nautical map overlays, OpenSanctions/OFAC SDN entity & shadow-fleet screening, and WTO bilateral tariff analysis. |
| **Network Engineer** | LAN Infrastructure & Zero-Trust Security | `STAFF.md`, `cron.json` | Zero-trust network authorization (`checkNetworkApproval`, `approveCurrentNetwork`, `listApprovedNetworks`), Nmap subnet discovery, MAC vendor resolution, interactive topology mapping, 2D/3D printer discovery, and Philips Hue lighting control. |
| **Personal Assistant** | Executive Coordination & Comms | `STAFF.md`, `cron.json` | Daily executive morning briefings, Gmail IMAP IDLE push intake with mandatory `Draft_Created` label anti-duplication checks, Google Workspace (`gws`) calendar/sheets/slides/tasks/docs/drive management, ICS feeds, Plaud transcripts, parcel tracking, public holidays, personal medication cabinet/refill/FDA-recall tracking & drug reference lookup (RxNorm, DailyMed, MedlinePlus, pill ID), and tech blog curation. |
| **Product Manager** | Product Strategy & Discovery | `STAFF.md`, `cron.json` | Nightly trending app/game discovery, app store market intelligence, competitive teardowns, Product Specifications (PRD/App Spec) in `doc/spec/`, user stories, MoSCoW MVP scoping, and Kanban workflow initiation. |
| **Quality Engineer** | Test Strategy & QA Automation | `STAFF.md` | Test plan authoring in `doc/test/`, automated test suite execution (`gradle test`, `mvn test`, `npm test`), defect reporting, and Kanban verification triage. |
| **Researcher** | Deep Web & Literature Research | `STAFF.md` | Multi-source web research, academic literature surveys (arXiv/Europe PMC/Crossref/PubMed/OpenAlex), historical archives (NARA, LOC, Met/DPLA/Smithsonian, Pleiades/WHG gazetteer, chronology), geology & earth sciences (Macrostrat, PBDB fossils, USGS volcanoes/terrain, Mindat/minerals), medication reference (RxNorm, DailyMed, interactions, pill ID, MedlinePlus/NADAC), Wikipedia/Wikidata, news wires, SQL querying, and dossier synthesis (`session/brain/`). |
| **Scoutmaster** | Scouting Advancement & Outdoor Logistics | `STAFF.md`, `cron.json`, `rag/` (142 PDFs) | Google Drive troop report ingestion (`My Drive > Troop 63 > Assistant`), Scouting America advancement & merit badge audits (`scouting-advancement`, `merit-badge-advisor`), Eagle project planning, campout/menu/duty-roster logistics & Recreation.gov campsites, Guide to Safe Scouting SAFE/YPT/AHMR audits, scoutcraft & orienteering clinics, 7-part meeting/PLC/Court of Honor planning, outdoor geology & terrain tools, interactive `Troop.whiteboard` sync, AllTrails/NPS routing, and local RAG over 142 BSA PDFs. |
| **Smart Home Manager** | Home Automation, Cameras & Media | `STAFF.md` | Philips Hue bridge/room/light scene control and visual alert pulses, USB/IP/ONVIF and Pixy PTZ camera management, room occupancy checks, and YouTube Music ambient playback. |
| **Software Architect** | System Architecture & Whiteboards | `STAFF.md` | Architectural Design Documents (ADDs in `doc/add/`), multi-tier `.whiteboard` architecture diagrams, GitHub repository ingestion, Antigravity (`agy`) static analysis, and Git post-commit architectural reviews. |
| **Software Engineer** | Full-Stack Software Engineering | `STAFF.md` | Full-stack feature implementation across Android, JavaFX, Angular, and Java & Spring Boot (`ai.nadia` package standard), Docker container management, sandbox build verification, and Antigravity (`agy`) code generation. |
| **Stock Broker** | Equities & Financial Markets | `STAFF.md`, `cron.json` | Real-time stock ticker quotes, SEC EDGAR filings (10-K/10-Q/8-K/Form 4), crypto & FX quotes, FRED/Polymarket context, technical & fundamental valuation metrics, watchlist tracking, and scheduled market briefings. |
| **Therapist** | Supportive Reflection & Diary Wellness | `STAFF.md`, `cron.json` | Speaks in the manner of a medical psychologist for empathetic, evidence-based reflection and ongoing Diary conversations; enforces a mandatory AI Staff disclaimer in every conversation; provides immediate suicide/crisis hotline numbers (**988**, **741741**, **911**, **findahelpline.com**) when suicide, self-harm, or harm to others is detected; runs a nightly 01:00 AM cron job (`recurring-therapist-nightly-diary-safety`) to screen previous-day diary entries and alert the Brief if safety concerns arise. |
| **Travel Concierge** | Travel Logistics & Safety Advisory | `STAFF.md` | Destination travel risk dossiers (ACLED, ReliefWeb, WHO, Cloudflare connectivity), FAA airport delays & NOTAMs, US National Park & AllTrails itineraries, weather/AQI checks, public holidays, and FX currency conversion. |
| **UI Designer** | UI/UX & Visual Wireframing | `STAFF.md` | Visual `.whiteboard` screen wireframing (`<projectName>-ui-design.whiteboard`), Iconify/Colormind design assets, mandatory splash screen with Miller Software Solutions LLC credit and copyright notice, Material 3 tokens, modern JavaFX CSS, and Angular layouts. |

---

## 🛠️ Staff Package Specification (`STAFF.md`, `cron.json`, `rag/`)

### 1. `STAFF.md` Format Specification

Every staff persona directory MUST contain a `STAFF.md` file featuring a YAML frontmatter header followed by structured Markdown instructions (see [`staff/TEMPLATE.md`](staff/TEMPLATE.md) for the complete template):

```yaml
---
name: Persona Display Name
description: Concise description of the specialist's persona, core domain expertise, and operational responsibilities.
skills: [SkillOne, SkillTwo, BriefSkill, MemorySkill, DateTimeSkill, GeneralSystemSkill, HandoffSkill]
tools: [toolA, toolB, storeBriefEntry, appendBriefEntry, getBriefEntries, searchMemory, saveMemory, updateMemory, executeSessionCommand, getCurrentDateTime]
---

# STAFF PROFILE & ACTIVE EXECUTION DIRECTIVE

## 1. Identity and Context
- **Identity**: Persona role, background, and domain authority.
- **Tone & Demeanor**: Communication style and personality traits.
- **Core Goal**: Primary autonomous objectives and quality standards.

## 2. Required Skills & Procedural Modules
- Table mapping required skills from `./skills/` (supports both `agentskills.io` kebab-case `name` slugs such as `brief` and `metadata.display-name` identifiers such as `BriefSkill`).

## 3. Automated Cron Coordination, Event Triggers & Local RAG Knowledge Base
- Documentation of bundled `cron.json` schedules, `rag/` reference documents, and outbound event triggers.

## 4. Core Operational Workflows & Expertise
- Step-by-step procedures for domain workflows, safety checks, and deliverable formatting.

## 5. Operational Protocols
- **5.1 The Prologue Protocol**: Merging system instructions, `agentskills.io` skill directives, `rag/` context, and `<episodic_memory>`.
- **5.2 The Heartbeat Protocol**: Parallel tool execution and step-by-step trajectory logging.
- **5.3 The Epilogue Protocol**: Supporting background fact extraction and brief/memory persistence.
- **5.4 Inter-Staff Chat Messaging & Collaborative Delegation**: Tagging `@<StaffName>` for real-time multi-agent turn exchange.

## 6. Critical Execution Rules
- Mandatory guardrails (no conversational filler, tool-driven execution, structured Markdown, zero-trust network compliance).
```

### 2. `cron.json` Format Specification (Optional)

A staff directory may include a `cron.json` array defining recurring scheduled tasks that Nadia's `PromptSchedulerService` loads automatically:

```json
[
  {
    "id": "recurring-example01",
    "name": "Daily Morning Domain Sweep",
    "cron": "0 7 * * *",
    "sessionId": "manual-job",
    "staffName": "Persona Display Name",
    "prompt": "## Immediate Execution Plan\n\nExecute the daily domain sweep and log findings via `storeBriefEntry`..."
  }
]
```

### 3. `rag/` Knowledge Base Directory (Optional)

Place domain PDFs, Markdown files, or text documents under `staff/<StaffName>/rag/`. When the staff persona is installed or updated via the Staff Installer, `StaffRagIngestionService` automatically extracts, chunks, and embeds the documents into Nadia's vector store scoped to that specialist.

---

## 📥 Installing into Nadia

In the **Nadia** desktop client:
1. Open the **Staff** panel on the left sidebar (or select **Tools ➔ 🧑‍💼 Download & Install Staff...**).
2. Click **📥 Install Staff from GitHub**.
3. Enter `https://github.com/Ghost-Programmer/nadia-staff` (default) or any compatible fork and click **🔍 Scan Repository**.
4. Select the desired staff personas to install or update.
5. Click **📥 Install Selected**. Nadia automatically writes `STAFF.md`, `cron.json`, and `rag/` files into `~/.nadia/staff/`, reloads scheduled cron jobs, ingests RAG documents, and refreshes the active staff pool without restarting.

---

## 📄 License & Credits

Copyright (c) 2026 Miller Software Solutions LLC. All rights reserved.
