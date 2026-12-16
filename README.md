# Hey, I'm Dibyaranjan 👋

I'm a Computer Engineering student who enjoys building practical, end-to-end software — from local-first AI tools and desktop apps to multi-tenant full-stack SaaS platforms. I care about clean architecture, solid engineering fundamentals, and shipping things that actually feel great to use.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dibyaranjan_Prusty-0A66C2?style=flat-square)](https://www.linkedin.com/in/dibyaranjan-prusty)
[![CraftDesk](https://img.shields.io/badge/Flagship-CraftDesk-18181B?style=flat-square&logo=github&logoColor=white)](https://github.com/dotDRN/craftdesk)
[![EdBase](https://img.shields.io/badge/Live_SaaS-EdBase-4F46E5?style=flat-square&logo=render&logoColor=white)](https://edbase.onrender.com)

---

## Featured Projects

### ✨ [CraftDesk](https://github.com/dotDRN/craftdesk) — Local-First Agentic Writing IDE

[![GitHub Repo](https://img.shields.io/badge/Repository-dotDRN%2Fcraftdesk-18181B?style=flat-square&logo=github&logoColor=white)](https://github.com/dotDRN/craftdesk)
[![Architecture](https://img.shields.io/badge/Docs-Architecture-3B82F6?style=flat-square&logo=readthedocs&logoColor=white)](https://github.com/dotDRN/craftdesk/blob/main/docs/ARCHITECTURE.md)
[![Tests](https://img.shields.io/badge/Tests-469_Passing-10B981?style=flat-square)](https://github.com/dotDRN/craftdesk)

> **Think VS Code / Cursor, built specifically for long-form writing** — a privacy-first desktop and web IDE where your manuscripts stay as real files on disk and AI works as a transparent editorial proposal engine instead of silently overwriting your voice.

- **Hybrid Local RAG & Story Memory:** Incrementally indexes workspaces via SHA-256 delta detection into **SQLite WAL + FTS5 (BM25)** and local float32 vectors fused with **Reciprocal Rank Fusion (`k=60`)**, paired with structured story canon and a deterministic 5-tier prompt budgeter.
- **Safe Agentic Editing & Diff Proposals:** Orchestrates **41 typed tools** across the editor, filesystem, and memory under configurable permission presets (`Standard`, `Review First`, `Turbo`), rendering edits as reviewable word-level and paragraph-hunk diffs (`Accept` / `Reject` / `Undo`).
- **100% Local AI or Cloud Failover:** Runs completely offline with **Ollama** (`qwen3`, `nomic-embed-text`) or connects to **OpenAI, Anthropic, Google Gemini, and OpenRouter** with PBKDF2-HMAC encrypted local key storage, spend caps, and automatic provider failover.
- **Native Desktop + Multi-Format Engine:** Built with **Tauri v2 (Rust)**, **React 19**, **Meta Lexical**, and **FastAPI**, using a lossless Canonical Document AST across `.md`, `.html`, `.docx`, `.rtf`, and `.txt` with a single-command unified launcher.

**Stack:** `Tauri v2 (Rust)` · `React 19` · `TypeScript` · `Lexical` · `Zustand` · `Python` · `FastAPI` · `SQLite (WAL/FTS5)` · `Ollama`

---

### 🌐 [EdBase](https://github.com/dotDRN/edbase) — Multi-Tenant, Offline-Capable Academic Operations SaaS

[![Live App](https://img.shields.io/badge/Live_Demo-edbase.onrender.com-10B981?style=flat-square&logo=render&logoColor=white)](https://edbase.onrender.com)
[![GitHub Repo](https://img.shields.io/badge/Repository-dotDRN%2Fedbase-18181B?style=flat-square&logo=github&logoColor=white)](https://github.com/dotDRN/edbase)
[![Release](https://img.shields.io/badge/Version-v2.0.0-4F46E5?style=flat-square)](https://github.com/dotDRN/edbase/releases)

> **A production academic operations & student workspace SaaS** built for distributed schools, learning centers, and NGOs — combining strict multi-tenant data isolation, resilient offline field sync, real-time staff collaboration, and a grounded Google Gemini AI copilot.

- **Row-Safe Multi-Tenancy & 9-Role RBAC:** Enforces workspace isolation automatically per request using `AsyncLocalStorage` and **Prisma `$extends`**, supporting self-service organization onboarding, center-scoped access grants, and 9 granular user roles.
- **Offline-Capable PWA & Sync Engine:** Uses tenant/user-partitioned **Dexie.js (IndexedDB)** stores, Workbox app-shell caching, a causal mutation outbox with temp-ID remapping, field-level 3-way conflict merging, and camera QR attendance check-in.
- **Grounded Gemini AI Copilot & Risk Alerts:** Powered by **Google Gemini** with hybrid RAG across institutional records, 360° student briefings, 30-60-90 day career playbooks, automated nightly dropout/attendance risk alerts, and role-based PII redaction.
- **Real-Time Collaboration & Cloud Deploy:** Includes tenant-isolated **Socket.IO** chat, peer-to-peer **WebRTC** staff meeting rooms, dynamic forms & 6-sheet Excel reporting, and single-service deployment on **Render + Supabase** (`102` passing tests).

**Stack:** `TypeScript` · `React 19` · `Node.js` · `Express 5` · `Prisma 7` · `PostgreSQL (Supabase)` · `Dexie.js` · `Socket.IO` · `WebRTC` · `Google Gemini` · `Docker`

---

## What I Work With

| Area | Technologies |
| :--- | :--- |
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111827) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |
| **Frontend & Desktop** | ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=111827) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Tauri](https://img.shields.io/badge/Tauri_v2-24C8D8?style=flat-square&logo=tauri&logoColor=111827) ![Lexical](https://img.shields.io/badge/Meta_Lexical-1877F2?style=flat-square&logo=meta&logoColor=white) |
| **Backend & Real-Time** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white) |
| **Databases & ORM** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=111827) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) |
| **AI & DevOps** | ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=111827) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

## Let's Connect

Always down to chat about AI tooling, full-stack systems, or interesting engineering problems. Feel free to explore the repos or drop a message on LinkedIn!

📫 **LinkedIn:** [linkedin.com/in/dibyaranjan-prusty](https://www.linkedin.com/in/dibyaranjan-prusty)
