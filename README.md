# Mashhud Patel
**GTM Engineer · Forward Deployed AI Engineer**  
Pune / Bengaluru, India · Open to Global Remote  
[mashhud.vercel.app](https://mashhud.vercel.app) · [LinkedIn](https://linkedin.com/in/mashhud-patel) · [mashhudpatel.in@gmail.com](mailto:mashhudpatel.in@gmail.com)

I build production revenue infrastructure and applied AI systems—combining a Marketing BBA with 3+ years of forward-deployed engineering across Python, SQL, TypeScript, Clay, HubSpot, and Salesforce. Deterministic code handles facts, math, and state; calibrated AI handles judgment—with every CRM write idempotent, audited, and unit-economics-tracked.

---

## Flagship GTM Engineering Systems

| System | What It Does | Verified Proof & Stack |
| :--- | :--- | :--- |
| [**Bouncer**](https://github.com/project-robin/bouncer) | Autonomous inbound lead qualifier (<12s speed-to-lead) with 2-layer citation verification & 1-click Slack HITL approvals | **5.04s** replay / **9.67s** live · **100%** hallucination catch (5/5) · **96.7%** routing accuracy (29/30) · \$0.00042–\$0.00110/lead · `Python` `FastAPI` `Postgres` `HubSpot` `Salesforce` `Slack` `Next.js` |
| [**Riffle**](https://github.com/project-robin/riffle) | Cost-ranked contact enrichment waterfall with 30-day Postgres cache, SQL ROI ledger, DLQ replay & Clay HTTP endpoint | **-55%** spend vs. all-provider · **+24pp** verified coverage vs. Apollo-only · **0** dupes on `kill -9` (300-lead DBOS test) · Live **Clay** integration · `Python` `DBOS` `Postgres` `SQL` `Clay CLI` |
| [**Nightjar**](https://github.com/project-robin/nightjar) | Nightly CRM hygiene, fuzzy/SQL dedupe, & reply intelligence with write-ahead audit log and 1-command rollback | Dupes **18.0% → 0.1%** (**100%** precision) · **3,796** writes rolled back in **7.8s** · **97.8%** reply accuracy (**0.53s** p50) · `Python` `DuckDB` `SQL` `RapidFuzz` `HubSpot` |
| [**SuccessionScout**](https://github.com/project-robin/succession-scout) | Multi-source off-market acquisition & buying-signal engine joining SBA PPP, state charters & DOL 5500 filings | **+20.0pp** headcount coverage · **276** resolved entities · **119** verbatim Crawl4AI citations · Lob + CRM activation · `Polars` `DuckDB` `Crawl4AI` `Trigger.dev` `Next.js` |

---

## Applied AI & Commercial Systems

- [**Zero-CAM**](https://github.com/project-robin/zerocam) — Agentic RFQ-to-G-code compiler (STEP + 2D drawings + email → verified CNC programs & quotes); **198 tests passing**, **0** simulator false passes across 266 internet STEP files (`Python`, `OpenCASCADE`, `CAMotics`, `Three.js`).
- [**CarbonComply**](https://github.com/project-robin/CarbonComply) — EU CBAM emissions reporting SaaS delivered to **3 paying B2B clients in <48h per engagement** (`Next.js`, `TypeScript`, `Convex`, `Clerk`).
- **Vectis** ([vectis.space](https://vectis.space)) — Real-time inbound/outbound voice AI platform executing live CRM & calendar tool calls (`OpenAI Realtime`, `Gemini Live`, `LangGraph`, `Twilio`, `WebRTC`).
- [**Verlay**](https://github.com/project-robin/Verlay) — Permission-based encrypted device mesh for people and AI agents (`Go`, `Kotlin`, `PAKE`, `Android`).

---

## Core Stack

| Layer | Technologies |
| :--- | :--- |
| **GTM & RevOps** | Clay (HTTP API, Clay CLI), HubSpot, Salesforce, n8n, Make, Smartlead, Instantly, Slack Block Kit, Lob, Apollo, Prospeo, Hunter, SPF/DKIM/DMARC |
| **Data & Pipelines** | SQL (PostgreSQL, DuckDB, Polars, CTEs, Window Functions), DBOS Transact, Trigger.dev v3, Reverse ETL, RapidFuzz, Webhooks, Idempotency & DLQ Replay |
| **AI & Agents** | Calibrated System-1 Models (Nace.AI Drex), Claude / OpenAI / Gemini APIs, LangGraph, Vercel AI SDK, Google ADK, Structured Outputs, Citation Evals, Crawl4AI |
| **Full-Stack & Infra** | Python (FastAPI, Pydantic, pytest), TypeScript, JavaScript, Next.js, React, Node.js, Supabase, Convex, Docker, Cloudflare Tunnels, Linux |

---

## Engineering Principles
1. **Write-Ahead, Reversible CRM Operations:** Native CRM merges are destructive. Every write is logged field-by-field before execution with conflict-safe rollback and idempotency keys.
2. **Citation-Grounded AI + Eval Harnesses:** Models output structured choices or grounded claims verified against verbatim scraped spans; every pipeline ships with golden & adversarial test suites.
3. **Unit Economics First:** Track cost-per-verified-lead, cache hit rate, and provider ROI directly in SQL so GTM systems scale profitably.
