# Sudarshan Sunil Hadmode

**High School Student & Systems Builder · Pune, Maharashtra, India**  
Focus: **Fault-tolerant AI inference**, **multi-agent state orchestration**, and **real-time browser physics**.

[![Portfolio](https://img.shields.io/badge/Portfolio-sudarshan.dev-18181b?style=flat-square)](https://sudarshan.dev/)
[![GitHub](https://img.shields.io/badge/Public_Repos-27-2563eb?style=flat-square&logo=github&logoColor=white)](https://github.com/sudarshandev-llm?tab=repositories)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sudarshan--hadmode-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/sudarshan-hadmode)
[![Email](https://img.shields.io/badge/Email-sudarshan.deve%40gmail.com-dc2626?style=flat-square&logo=gmail&logoColor=white)](mailto:sudarshan.deve@gmail.com)

---

## Featured Engineering Systems

| System | Problem Solved & Architecture | Verified Stack & Telemetry | Links |
| :--- | :--- | :--- | :--- |
| **[Alumni AI](https://alumni-ai-teamalum.vercel.app/)** | Fault-tolerant multi-provider LLM router with 42s serverless deadline clamping, 60s–900s in-memory circuit breakers, single-probe `_pg_schema_ready()` cold-start bypass, dual SQLite WAL / Supabase PostgreSQL (RLS) persistence, AST Python snippet sandbox, and Sarvam TTS (`hi-IN`/`en-IN`). | Python 3.11+, FastAPI, PostgreSQL RLS, PyMuPDF · `228` prod events (`p50: 7,442 ms`, `p95: 35,717 ms`, Groq mean `839 ms`), `98` accounts, `1,516 ms` FCP/LCP | [Live](https://alumni-ai-teamalum.vercel.app/) · [Repo](https://github.com/sudarshandev-llm/alumni-ai) · [Org](https://github.com/Team-Alum/alumni-ai) |
| **[Physics Interactive Lab](https://physicssimulation-sand.vercel.app/)** | Zero-build, offline-capable physics suite (7 live simulations across Mechanics & Gravitation/Orbits) running `RK4` and adaptive `DOPRI5(4)` integrators with an inbuilt Smartboard Writing Board, Projector Mode, and 3D Earth orbital view (NASA-derived textures & Fresnel atmosphere shader). | Vanilla ES6 Modules, HTML5 Canvas 2D, Three.js (`r170`), Service Worker · Browser-verified energy conservation (`< 0.01%`) & orbit tests | [Live](https://physicssimulation-sand.vercel.app/) · [Pages](https://sudarshandev-llm.github.io/physics-simulations/) · [Repo](https://github.com/sudarshandev-llm/physics-simulations) |
| **[AgentForge Prototype](https://github.com/sudarshandev-llm/agent-forge-prototype)** | TypeScript Turborepo monorepo implementing a bounded ReAct loop (`maxSteps=10`, `p-retry`), sequential team role pipeline (`researcher -> executor -> reviewer -> leader`), Express + Prisma API, BullMQ + Redis progress pub/sub, and Next.js 14 UI. *(ToolRegistry & worker stubs documented transparently in `README.md`.)* | TypeScript 5.4, Turborepo, Next.js 14, Express, tRPC, BullMQ, Redis · Live Web UI: `4,940 ms` FCP, `357.9 KB` bundle | [Repo](https://github.com/sudarshandev-llm/agent-forge-prototype) · [Web UI](https://agent-forge.vercel.app/) |
| **[Newton's Apple](https://sudarshandev-llm.github.io/newton-simulation-appletheory/)** | 2D rigid-body gravitational kinematics lab isolating `Matter.Engine.update` (`16.67 ms` step) and HTML5 Canvas 2D rendering from React state reconciliation via `useRef` bridges across Moon, Mars, Earth, and Jupiter presets. | React 18, Matter.js 0.20, Vite 6, Canvas 2D · `60.0 FPS` (`16.67 ms` mean), `123.5 KB` JS + `5.4 KB` CSS, `1,172 ms` FCP/LCP | [Live](https://sudarshandev-llm.github.io/newton-simulation-appletheory/) · [Repo](https://github.com/sudarshandev-llm/newton-simulation-appletheory) |

---

## Secondary Archive & Web Utilities

- **[Engineering Portfolio](https://sudarshanbbs.github.io/sudarshan-portfolio/)** (`SudarshanBBS/sudarshan-portfolio`): Zero-build case-study site with Three.js `r169` procedural WebGL geometry and `IntersectionObserver`-gated render loops.
- **[Team Alum Portal & Admin v2](https://team-alum.vercel.app/)** (`sudarshandev-llm/team-alum`): Vanilla ES6 SPA + Vercel serverless functions (`/api/bookstore-codes`, `/api/connected-apps`) backed by Supabase PostgreSQL Row Level Security and `admin_allowlist` `SECURITY DEFINER` provisioning. *(Co-built with Soham Takale & Kaustubh Mudpe.)*
- **[Atlera Timer](https://atlera-timer.vercel.app/)**: React + Vite study timer with Web Audio ambient tracks.
- **[Prompt Engineering Blueprint](https://teamalum-bookstore.vercel.app/)**: Digital publication storefront linked to Team Alum serverless license issuance.

---

## Verified Toolkit

- **Systems & Backend**: Python 3.11+, FastAPI, SQLite WAL, PostgreSQL (`psycopg`, Supabase RLS), Node.js, Express, BullMQ, Redis, Prisma, Drizzle ORM
- **Frontend & Graphics**: TypeScript, React 18, Next.js 14, Three.js (`r169`/`r170`), Matter.js (`0.20`), HTML5 Canvas 2D, Web Audio API, Tailwind CSS
- **Tooling & Deployment**: Git, GitHub Actions, Docker, Turborepo, Vite, Vercel Serverless

---

<sub>Sudarshan Sunil Hadmode · Pune, India · Built with Team Alum (Sudarshan &amp; Soham)</sub>
