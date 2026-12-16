<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" alt="Hey, I'm Dibyaranjan Prusty — Computer Engineering student building local-first AI tools and full-stack SaaS apps." width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/dibyaranjan-prusty"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-linkedin-dark.svg"><img src="./assets/pill-linkedin-light.svg" alt="LinkedIn — Connect" height="42"></picture></a>&nbsp;&nbsp;
  <a href="https://github.com/dotDRN/craftdesk"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-craftdesk-dark.svg"><img src="./assets/pill-craftdesk-light.svg" alt="CraftDesk — GitHub Repo" height="42"></picture></a>&nbsp;&nbsp;
  <a href="https://edbase.onrender.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-edbase-dark.svg"><img src="./assets/pill-edbase-light.svg" alt="EdBase — Live SaaS" height="42"></picture></a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/about-bento-dark.svg">
  <img src="./assets/about-bento-light.svg" alt="About Dibyaranjan Prusty and core focus areas: Agentic AI and Local RAG, Full-Stack SaaS Systems, and Desktop and Real-Time Apps." width="100%">
</picture>

### Featured Projects

<sub>Click either project card below to expand key features and links.</sub>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-craftdesk-dark.svg"><img src="./assets/project-craftdesk-light.svg" alt="CraftDesk — Local-first agentic writing IDE with Hybrid RAG, 41 AI tools and reviewable diff proposals." width="97%" align="top"></picture></summary>

<br>

> **A privacy-first writing IDE** where your manuscripts stay as real files on disk (`.md`, `.html`, `.docx`, `.rtf`, `.txt`) and AI acts as a reviewable editorial proposal engine.

- **Hybrid Local RAG & Story Memory:** Incremental SHA-256 indexing into SQLite WAL + FTS5 (BM25) and local float32 vectors fused via Reciprocal Rank Fusion (`k=60`), paired with a deterministic 5-tier prompt budgeter.
- **Safe Agentic Editing & Diffs:** 41 typed editor, filesystem, and memory tools under configurable permission presets (`Standard`, `Review First`, `Turbo`) with word-level and paragraph-hunk diffs (`Accept` / `Reject` / `Undo`).
- **Offline Ollama + Cloud Failover:** Runs 100% locally via Ollama (`qwen3`, `nomic-embed-text`) or connects to OpenAI, Anthropic, Gemini, and OpenRouter with PBKDF2-HMAC encrypted key storage and automatic failover.
- **Native Desktop + Multi-Format Engine:** Tauri v2 (Rust), React 19, Meta Lexical, and FastAPI backed by a lossless Canonical Document AST and `469` passing tests.

🔗 **[Open Repository](https://github.com/dotDRN/craftdesk)** · **[Architecture Docs](https://github.com/dotDRN/craftdesk/blob/main/docs/ARCHITECTURE.md)**

</details>

<br>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-edbase-dark.svg"><img src="./assets/project-edbase-light.svg" alt="EdBase — Multi-tenant, offline-capable academic SaaS with Gemini AI and real-time collaboration." width="97%" align="top"></picture></summary>

<br>

> **A production academic operations SaaS** built for distributed schools, learning centers, and NGOs — deployed live on Render + Supabase.

- **Row-Safe Multi-Tenancy & 9-Role RBAC:** Automatic tenant isolation per request via `AsyncLocalStorage` and Prisma `$extends`, with self-service workspace onboarding and center-scoped access control.
- **Offline-Capable PWA & Sync Engine:** Tenant/user-partitioned Dexie.js (IndexedDB) stores, Workbox caching, causal outbox with temp-ID remapping, field-level 3-way conflict merging, and QR attendance check-in.
- **Grounded Gemini AI Copilot & Alerts:** Hybrid RAG across institutional records, 360° student briefings, 30-60-90 day career playbooks, automated nightly risk alerts, and role-based PII redaction.
- **Real-Time Collaboration:** Tenant-isolated Socket.IO chat, peer-to-peer WebRTC staff meetings, dynamic forms, and 6-sheet Excel reporting (`102` passing tests).

🔗 **[Live App](https://edbase.onrender.com)** · **[Open Repository](https://github.com/dotDRN/edbase)** · **[v2.0.0 Release](https://github.com/dotDRN/edbase/releases)**

</details>

### Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-bento-dark.svg">
  <img src="./assets/stack-bento-light.svg" alt="Tech stack — TypeScript, Python, JavaScript, Rust, SQL, React 19, Next.js, Vite, Tailwind CSS, Tauri v2, Meta Lexical, FastAPI, Node.js, Express 5, Prisma, PostgreSQL, SQLite FTS5, MongoDB, Ollama, Gemini AI, Hybrid RAG, Socket.IO, WebRTC, Docker, Supabase." width="100%">
</picture>

<br>

<p align="center">
  <sub>Always down to chat about AI tooling, full-stack systems, or cool ideas — <a href="https://www.linkedin.com/in/dibyaranjan-prusty">connect with me on LinkedIn</a>.</sub>
</p>
