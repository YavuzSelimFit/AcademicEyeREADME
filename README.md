# AcademicEye - Intelligent Academic Career Tracking and Paper Recommendation Platform

![AcademicEye Banner](docs/banner.png)

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg)](https://flask.palletsprojects.com/)
[![Next.js](https://img.shields.io/badge/Next.js-14-black.svg)](https://nextjs.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![METU](https://img.shields.io/badge/University-METU-red.svg)](https://www.metu.edu.tr/)

**AcademicEye** is a comprehensive AI-powered academic helper and project matching ecosystem designed for researchers and students at Middle East Technical University (METU). 

The platform consists of two integrated main systems:
1. **AcademicEye Portal (Flask)**: A researcher dashboard that tracks career metrics, automates publication analysis (via METU AVESİS), and recommends daily papers via **Telegram**.
2. **ODTÜ Research Connect (Next.js)**: A dedicated project research center matching academicians looking for assistants with student researchers looking for projects.

---

## Table of Contents

- [Introduction](#introduction)
- [Key Features](#key-features)
- [Optional & Expandable Features](#optional--expandable-features)
- [Platform Ecosystem Architecture](#platform-ecosystem-architecture)
- [Technology Stack](#technology-stack)
- [Directory Structure](#directory-structure)
- [Developer & Acknowledgments](#developer--acknowledgments)
- [License](#license)

---

## Introduction

AcademicEye acts as a centralized intelligence and collaboration layer for academic researchers, students, and department administrators. By bridging academic databases, advanced Large Language Models (LLMs), and an active project matchmaking center, the platform simplifies daily literature reviews, automates department-wide reporting, and facilitates student-researcher matching.

---

## Key Features

### 🔍 Intelligent Paper Recommendations (AcademicEye Portal)
* **Multi-Source Aggregation**: Periodically aggregates pre-prints and publications from **ArXiv** and **Semantic Scholar**.
* **Semantic Vector Matching**: Matches raw abstracts against researcher profiles using high-dimensional embeddings (via ChromaDB and Sentence Transformers).
* **Automated Notification Feeds**: Matched papers are summarized and sent directly to researchers via **Telegram**.
* **Interactive AI Q&A**: Researchers have a 30-minute interactive window to ask questions and converse with Google Gemini regarding the recommended paper.
* **Audio Summaries**: Generates text-to-speech (TTS) audio files summarizing matched papers.

### 📈 Academic Career Tracking & Admin Tools (AcademicEye Portal)
* **AVESİS Integration**: Automatically extracts project logs, book chapters, books, and department-wide statistics directly from METU's AVESİS portal.
* **Global Grants & Partners**: Horizon Europe partner search integration and open funding radar to track global research calls.
* **Email Collaboration Matcher**: Uses semantic search to parse incoming emails for partner/funding opportunities and match them to academic staff profiles.

### 🤝 Student-Project Matching (ODTÜ Research Connect / Center)
* **Project Matching**: Academicians post research openings with specific skill requirements, and student researchers explore and apply to matching roles.
* **Unified SSO (Single Sign-On)**: Smooth user transition from the Flask Dashboard to the Next.js Research Center via secure token generation (`sso_bridge`).
* **Prisma & Postgres Storage**: Manages user profiles, skills matrices, project drafts, application statuses, and cover letters.
* **Bi-lingual UI**: Fully translated Turkish and English navigation (`next-intl`) with customizable applicant tracking views.

---

## Optional & Expandable Features

> [!NOTE]
> **Modular Capabilities**  
> The following features are fully implemented in the codebase but are currently deactivated or shelved. They can be reactivated via configuration updates if needed:
> 
> * **WhatsApp Notification Bot**: Delivers matching alerts via WhatsApp templates (using WhatsApp Cloud API) with interactive button responses.
> * **Scopus & YÖK Database Sync**: Cross-matches publications from Scopus and YÖK database profiles using fuzzy matching to detect missing entries on either platform.
> * **Mendeley Library Sync**: Automatically synchronizes matched papers into the researcher's Mendeley library via OAuth.

---

## Platform Ecosystem Architecture

### System Flow Diagram

The Flask Web Dashboard communicates with SQLite database, background scraping threads, and the Telegram Bot API, while Nginx handles reverse proxying to both the Flask server (port 5000) and the Next.js Research Connect application (port 3000) with Single Sign-On (SSO) integration.

```
                  ┌──────────────────────┐
                  │      Nginx Proxy     │
                  └──────────┬───────────┘
                             │
            ┌────────────────┴────────────────┐
            │ /                               │ /rc
      ┌─────▼──────┐                    ┌─────▼──────┐
      │  Web App   │                    │  Research  │
      │   Flask    │◄───[SSO Bridge]───►│  Connect   │
      │ (Port 5000)│                    │ (Next.js)  │
      └─────┬──────┘                    └─────┬──────┘
            │                                 │
     ┌──────┴──────┐                   ┌──────┴──────┐
     │  Database   │                   │  Database   │
     │   SQLite    │                   │ PostgreSQL  │
     └──────┬──────┘                   └─────────────┘
            │
 ┌──────────┴──────────┐
 │   Background Jobs   │
 │                     │
 │  - AVESİS Bot       │
 │  - ArXiv Scanner    │
 │  - Telegram Bot     │
 └─────────────────────┘
```

---

## Technology Stack

### AcademicEye Core (Flask)
* **Backend Framework**: Flask (with SSE for real-time streaming updates)
* **Database**: SQLite3 (with WAL mode)
* **Natural Language Processing & AI**: Google Gemini 1.5 Flash API, Sentence Transformers, ChromaDB, gTTS & pydub.
* **Notification Interface**: Telegram Bot API.

### ODTÜ Research Connect (Next.js Center)
* **Frontend/Backend Framework**: Next.js 14 (App Router, Server Components)
* **Database**: Neon PostgreSQL with Prisma ORM
* **Authentication**: NextAuth.js (JWT Strategy, Mock CAS Provider)
* **Localization**: `next-intl` (Fully bi-lingual English / Turkish router)
* **Styling**: Tailwind CSS with custom branding colors

---

## Directory Structure

```
AcademicEye/
├── run.py                          # Unified CLI Entry Point
├── app.py                          # Main Flask Application
├── database.py                     # SQLite database schema & sync logic
├── config.py                       # Application configuration
│
├── research_connect/               # ODTÜ Research Connect / Center (Next.js App)
│   ├── src/                        # Next.js source code (locale-based app router)
│   ├── prisma/                     # Database schemas and seed scripts
│   ├── package.json                # Dependencies and commands
│   └── tsconfig.json               # TypeScript configuration
│
├── bots/                           # Bot implementations (Telegram)
│   ├── __init__.py
│   └── telegram_bot.py
│
├── services/                       # Background task runners
│   └── paper_scanner.py
│
├── modules/                        # Core business logic packages
│   ├── career_engine/              # AVESİS scrapers, partner matching
│   └── feed_engine/                # Recommendation engines & PDF parsers
│
├── scripts/                        # System maintenance utilities
│   └── maintenance/
│
├── templates/                      # Jinja2 HTML templates
└── static/                         # Assets, styling, and uploaded resources
```

---

## Developer & Acknowledgments

* **Developer**: [Yavuz Selim Fit](https://github.com/YavuzSelimFit)
* **Institution**: Middle East Technical University (METU)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
