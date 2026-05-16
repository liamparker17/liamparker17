# Liam Parker

Production systems across the stack — regulated SaaS, compiler tooling, AI-agent infrastructure, applied ML, and mobile. Based in South Africa.

I work across four areas most developers don't touch in the same year, and I ship in whichever language fits the problem — TypeScript on the web, Go for systems and tooling, Kotlin on Android, Python for ML, and the occasional descent into x86 assembly.

---

### Regulated, multi-tenant SaaS

Compliance-grade software where the cost of a bug is legal, not cosmetic.

| Project | What it does | Stack |
|---|---|---|
| [**property-management-ops**](https://github.com/liamparker17/property-management-ops) | Multi-tenant property management SaaS — leases, trust accounting, role-based access, and end-to-end POPIA compliance (SAR exports, retention, deletion execution, cookie governance). I'm the registered Information Officer for the operating company. | Next.js 16 (App Router), Prisma, PostgreSQL, NextAuth |
| [**flipmodel**](https://github.com/liamparker17/flipmodel) | Property-flipping ERP — deal pipeline with double-entry accounting and RBAC. | Next.js, Prisma, PostgreSQL |
| [**transfer-tracker**](https://github.com/liamparker17/transfer-tracker) | Property transfer pipeline coordinating buyers, sellers, agents, and conveyancing attorneys. | Next.js, FastAPI, PostgreSQL |
| [**radco-workticket-helper**](https://github.com/liamparker17/radco-workticket-helper) | Workshop ticketing and delivery-note system with PDF generation. | Next.js, Prisma, React-PDF |

### Language and developer tooling

| Project | What it does | Stack |
|---|---|---|
| [**gox**](https://github.com/liamparker17/gox) | Compile-time augmentation layer for Go — sum types, exhaustive matching, and contracts. Works at the AST/type-system level rather than against an SDK. | Go |

### AI-agent infrastructure

| Project | What it does | Stack |
|---|---|---|
| [**architect-tool**](https://github.com/liamparker17/architect-tool) | CLI that drives Chrome, Brave, and Edge over the DevTools Protocol — built for AI agents that need to operate a real browser rather than scrape HTML. | Go, Chrome DevTools Protocol |
| [**video-downloader**](https://github.com/liamparker17/video-downloader) | Universal video downloader — Chrome extension front-end with a Go backend wrapping yt-dlp. Handles YouTube, HLS, DASH, and 1000+ sites. | Go, Chrome Extension, yt-dlp |

### Applied ML and mobile

| Project | What it does | Stack |
|---|---|---|
| [**trader-bot**](https://github.com/liamparker17/trader-bot) | Forex/gold scalping bot using XGBoost for entry signals, with risk management and a performance dashboard. | Python, XGBoost, MetaTrader 5 |
| [**the-price-is-right**](https://github.com/liamparker17/the-price-is-right) | Android grocery price comparison via barcode scanning, with combinatorial optimisation across shopping carts. | Kotlin, Jetpack Compose, ML Kit |
| [**personal-knowledge-digitiser**](https://github.com/liamparker17/personal-knowledge-digitiser) | Desktop OCR pipeline for digitising handwritten notes into structured text. | Python, Azure AI Vision |

### Smaller pieces

| Project | What it does | Stack |
|---|---|---|
| [**aiployee-emailer**](https://github.com/liamparker17/aiployee-emailer) | Multi-tenant transactional email service — BYO-SMTP, single VPS, ~$5/mo to operate. | TypeScript, Node.js |
| [**monkey-see-monkey-do**](https://github.com/liamparker17/monkey-see-monkey-do) | Chrome extension for cross-page content QA — text corrections, alt-tag checks, consistency. | TypeScript, Vite, Chrome APIs |
| [**tamper-monkey-acf-filler**](https://github.com/liamparker17/tamper-monkey-acf-filler) | Userscript that maps Google Docs into WordPress ACF layouts. | JavaScript |
| [**radco-workticket-asm**](https://github.com/liamparker17/radco-workticket-asm) | The workshop ticketing tool, rewritten in x86 FASM assembly — purely for the exercise. | x86 Assembly (FASM) |

---

### Background

I came into engineering laterally. Before this I ran marketing technology — sat in strategy meetings, owned campaign budgets, and was accountable for measurable outcomes. That history shapes how I build: software is a means, not the work itself. I default to fewer abstractions, smaller surface area, and shipping something a user actually uses over something that demos well.

### Stack

**Languages:** TypeScript · Go · Python · Kotlin · JavaScript · SQL · x86 Assembly
**Web:** Next.js (App Router) · React · Tailwind · shadcn/ui · NextAuth · Vercel Functions
**Backend & data:** Prisma · PostgreSQL · FastAPI · Node.js
**Mobile & systems:** Jetpack Compose · ML Kit · Chrome DevTools Protocol · Chrome Extensions · Docker
**AI & ML:** XGBoost · Azure AI Vision · MetaTrader 5 · LLM tool-use / agent plumbing

---

[![Portfolio](https://img.shields.io/badge/Portfolio-liamparker17.github.io-0d1117?style=flat&logo=github-pages)](https://liamparker17.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Liam%20Parker-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/liam-james-parker-b71071204/)
[![Email](https://img.shields.io/badge/Email-liamparker17%40gmail.com-EA4335?style=flat&logo=gmail)](mailto:liamparker17@gmail.com)
