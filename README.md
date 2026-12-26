# Hi, I'm Wang Zimo (王子默)

**Software Engineering (AI Track) Sophomore · Henan University of Economics and Law**  
Building **Java high-availability backends** and **local-first AI Agent systems** — focused on deterministic state machines, protocol engineering (MCP 2025-03-26), Hybrid RAG, and verifiable Eval/CI pipelines.

[![Portfolio](https://img.shields.io/badge/Portfolio-suiyi--lab.surge.sh-0f172a?style=flat-square)](https://suiyi-lab.surge.sh/)
[![3D Study](https://img.shields.io/badge/3D%20Study-Three.js-1e293b?style=flat-square)](https://suiyi-lab.surge.sh/study.html)
[![CogniAtlas Demo](https://img.shields.io/badge/Live-CogniAtlas%20v2.2-0284c7?style=flat-square)](https://cogniatlas-21.pages.dev/)
[![RoundTable Demo](https://img.shields.io/badge/Live-RoundTable%20Studio%20v1.0-7c3aed?style=flat-square)](https://roundtable-studio-35.pages.dev/)

---

## Flagship Open-Source Systems

| Project | Stack & Core Architecture | Verification & Releases |
|---|---|---|
| [**CogniAtlas `v2.2`**](https://github.com/mo-candy/cogniatlas)<br/>元学习 AI Agent 与认知星图平台 | **Java 21 · Spring Boot 3.5 · React 18 / TS**<br/>• Bounded thread-pool bulkhead + persistent async state machine & `Idempotency-Key` dedup<br/>• ReAct Feynman Examiner + Hybrid RAG (Okapi BM25 + Bigram Cosine + RRF) + 4-layer DAG self-repair<br/>• Dual-mode Caffeine CAS / **Redis Lua** atomic rate limiter + **Streamable HTTP MCP 2025-03-26 Server** (`/api/mcp`) + keyless local `llama.cpp` | [![CI](https://github.com/mo-candy/cogniatlas/actions/workflows/ci.yml/badge.svg)](https://github.com/mo-candy/cogniatlas/actions/workflows/ci.yml)<br/>22/22 JUnit 5 & concurrency tests<br/>15-case Eval: `53.3% → 100%`<br/>[Release `v2.2.0`](https://github.com/mo-candy/cogniatlas/releases/tag/v2.2.0) · [Live Demo](https://cogniatlas-21.pages.dev/) |
| [**RoundTable Studio `v1.0`**](https://github.com/mo-candy/roundtable-studio)<br/>本地优先多模型圆桌与双向 MCP 工作台 | **Electron 33 · TypeScript · SQLite · React 18**<br/>• Zero-dep streaming adapters (OpenAI / Anthropic / Gemini / DeepSeek / local `llama.cpp Qwen3.6`)<br/>• Zero-dep **Bidirectional MCP 2025-03-26** (Stdio + Streamable HTTP client + loopback server + 1-click IDE `mcp.json` import)<br/>• Bounded ReAct Tool Loop + **Safe Diff Gate** (LCS Unified Diff, optimistic lock, `.bak` snapshot atomic rollback, symlink-safe path guard) + `SKILL.md` | [![CI](https://github.com/mo-candy/roundtable-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/mo-candy/roundtable-studio/actions/workflows/ci.yml)<br/>47/47 Vitest · 12/12 Security Eval (`100%`)<br/>Dual-OS CI (`ubuntu` + `windows`)<br/>[Win x64 Portable `v1.0.0`](https://github.com/mo-candy/roundtable-studio/releases/tag/v1.0.0) · [Live Demo](https://roundtable-studio-35.pages.dev/) |

---

## Live Cross-App MCP 2025-03-26 Synergy (`RoundTable Studio` ⇄ `CogniAtlas`)

Two independent codebases — a **TypeScript / Electron** desktop workbench and a **Java 21 / Spring Boot 3.5** knowledge engine — interoperating live over **Streamable HTTP MCP 2025-03-26** (`POST http://127.0.0.1:8180/api/mcp`) with zero third-party MCP SDK dependencies:

```mermaid
flowchart LR
    RT["RoundTable Studio v1.0\n(Electron · TypeScript · ReAct Loop)"] <-->|"Streamable HTTP MCP 2025-03-26\nJSON-RPC 2.0 + Mcp-Session-Id"| CA["CogniAtlas v2.2\n(Java 21 · Spring Boot 3.5 · /api/mcp)"]
    CA --> RAG["HybridRetriever\nOkapi BM25 + Bigram + RRF (k=60)"]
    CA --> FSRS["FsrsScheduler + DagEngine\nDue/Decaying Nodes & Citations"]
```

> Captured live: RoundTable Studio dynamically discovers 4 tools from running Spring Boot CogniAtlas, invokes `cogniatlas_get_due_nodes` (`46ms`) and `cogniatlas_hybrid_search` (`31ms`), and synthesizes a grounded review plan citing exact live BM25 / RRF scores.

![RoundTable Studio x CogniAtlas v2.2 Live MCP Bridge Demo](assets/mcp-bridge-demo.gif)

---

## Selected Live Works (`36` shipped · `31` live online)

| Work | Category | Highlights | Live |
|---|---|---|---|
| **Dev Crew** | Multi-Agent Pipeline | 5-role structured handoff (PM → Architect → Engineer → Reviewer → QA) with resumable runs | [dev-crew-22.pages.dev](https://dev-crew-22.pages.dev/) |
| **第二自我 Second Self** | Local-First AI App | Encrypted memory, journal & mood timeline with JSON/HTML/PDF export; iterated `v1 → v124` | [second-self-app.pages.dev](https://second-self-app.pages.dev/) |
| **星夜书房 Starry Study** | Three.js 3D Space | Walkable 3D personal library (WASD / touch / room directory / WebGL fallback) | [suiyi-lab.surge.sh/study.html](https://suiyi-lab.surge.sh/study.html) |
| **墨劫行 Ink Slash** | 2D Action Game | 5-act ink-wash combat · 160ms input buffer · 0.45s bullet-time · gamepad support | [mojiexing.pages.dev](https://mojiexing.pages.dev/) |
| **魔王城 HR 总监 / 无限塔** | Game Systems & Balance | Rule engines, Monte Carlo balance sandbox & 100+ automated assertion suites | [mowangcheng-hr](https://mowangcheng-hr.pages.dev/) · [endless-tower](https://endless-tower-game.pages.dev/) |

---

## Engineering Principles & Core Stack

- **Deterministic State Machines & Safety Boundaries**: Persist long-running Agent transitions; enforce human-in-the-loop Diff Gates with optimistic locks & snapshot rollback rather than silent disk mutation.
- **Fault-Injection Eval over Happy-Path Demos**: Measure invariants under failure — 15-case CogniAtlas Eval (`53.3% → 100%`), 12-case RoundTable Security Eval (`100%`, P50 `23ms`), and 20-thread concurrency stress tests (`0` duplicate creates).
- **Lean Protocol Cores & Verifiable CI**: Write auditable, low-dependency protocol layers (MCP 2025-03-26, LCS Unified Diff, BM25+RRF, FSRS-4.5) backed by green GitHub Actions on every push.

**Primary Stack:** `Java 21` · `Spring Boot 3.5` · `PostgreSQL / MySQL / SQLite` · `Redis + Lua` · `TypeScript` · `React 18` · `Electron 33` · `Node.js` · `Docker` · `GitHub Actions`
