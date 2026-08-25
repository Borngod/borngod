<div align="center">

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3200&pause=900&color=58A6FF&center=true&vCenter=true&repeat=true&width=680&height=55&lines=I+build+it.;Then+I+run+it.;Both+halves+are+the+job." alt="Typing SVG" /></a>

### Bernard Appiah
**Full-Stack Engineer** · AI Systems & Infrastructure · Accra, Ghana

![Years](https://img.shields.io/badge/5_years-commercial-58A6FF?style=for-the-badge&labelColor=0d1117)
![Systems](https://img.shields.io/badge/9_systems-in_production-3FB950?style=for-the-badge&labelColor=0d1117)
![Clouds](https://img.shields.io/badge/AWS_·_GCP_·_Azure-3_clouds-F0883E?style=for-the-badge&labelColor=0d1117)
![Pager](https://img.shields.io/badge/on_call-for_what_I_ship-DB61D9?style=for-the-badge&labelColor=0d1117)

<br/>

**Who's reading this?** Jump to the part written for you:

[![Hiring](https://img.shields.io/badge/👔_I'm_hiring-start_here-58A6FF?style=for-the-badge&labelColor=161b22)](#if-youre-hiring)
[![Engineer](https://img.shields.io/badge/⚙️_I'm_an_engineer-start_here-3FB950?style=for-the-badge&labelColor=161b22)](#if-youre-an-engineer)
[![Founder](https://img.shields.io/badge/🚀_I'm_a_founder-start_here-F0883E?style=for-the-badge&labelColor=161b22)](#if-youre-a-founder)

</div>

```console
bernard@accra:~$ neofetch

        ▄▄▄▄▄▄▄▄▄▄▄▄         bernard@accra
     ▄█▀▀          ▀▀█▄      ────────────────────────────────────────
   ▄█▀    ▄▄▄▄▄▄▄▄    ▀█▄    OS ....... Full-Stack Engineer (AI Systems)
  █▀    ▄█▀      ▀█▄    ▀█   Host ..... Accra, Ghana · GMT · remote-ready
  █    █▀    ▄▄    ▀█    █   Uptime ... 5 years commercial, since Jun 2021
  █    █    █▀▀█    █    █   Shell .... bash · zsh · a great deal of ssh
  █    █▄    ▀▀    ▄█    █   Packages . React · Next.js · NestJS · Postgres
  █▄    ▀█▄      ▄█▀    ▄█              MongoDB · Redis · RabbitMQ · Docker
   ▀█▄    ▀▀▀▀▀▀▀▀    ▄█▀    Degree ... BTech Cybersecurity, applied
     ▀█▄▄          ▄▄█▀      Running .. 1 consulting engagement · Clanzero
        ▀▀▀▀▀▀▀▀▀▀▀▀         Status ... open to work
```

---

## If you're hiring

**The 20-second version.**

|  |  |
|---|---|
| **What I am** | A full-stack engineer who also owns production. Five years, six companies, nine systems still running. |
| **What I'm best at** | AI features that survive contact with real users — generation pipelines, queues, guardrails — and the infrastructure that keeps them up. |
| **Stack** | TypeScript · React/Next.js · Node/NestJS · Postgres/MongoDB/Redis · RabbitMQ/SQS · Docker · AWS/GCP/Azure |
| **Unusual for my level** | I've run production. Deploys, migrations, monitoring, incidents, security remediation — not just feature tickets. |
| **Credential** | BTech Cybersecurity — used for OWASP ZAP assessments and hardening on live systems, not framed on a wall. |
| **Availability** | Open to full-stack, AI engineering, and platform roles. Remote, or Accra-based. Same-day reply. |

<details>
<summary><b>The questions you were about to ask →</b></summary>
<br/>

**"Have you actually shipped AI, or just called an API?"**
Both, and the difference is the interesting part. I've built multi-stage generation pipelines with structured output and schema validation, RAG with citations traceable to source, and content-safety guardrails after diagnosing classifier false negatives in production. The API call is ten minutes of the work; the other 95% is making it fail safely.

**"Can you own infrastructure, or do you need a DevOps engineer?"**
I run self-hosted client production today — Dokploy/Traefik, HTTPS, Postgres migrations via pg_dump/pg_restore, encrypted object storage, uptime and error monitoring, structured logging. I also deploy across AWS (EC2, ECS Fargate, ECR, Lambda, SQS, S3) and GCP Cloud Run.

**"Frontend too, or backend-leaning?"**
Genuinely both. React/Next.js interfaces including a block-based content editor, alongside the NestJS services and data models behind them.

**"Five years, but your degree finished in 2025?"**
I started contracting in 2021 and studied alongside it. The part-time contract and consulting engagements overlap the employed roles on purpose — see the commit log further down.

**"Remote across timezones?"**
Accra is GMT. That's full overlap with the UK/EU and a workable morning overlap with US East. I've worked with US and German clients on that basis.

</details>

---

## If you're an engineer

Here's how work actually moves through me:

```
   a request arrives
          │
          ▼
   ┌──────────────────┐
   │  React / Next.js │   typed · server-rendered · accessible
   └────────┬─────────┘
            ▼
   ┌──────────────────┐
   │   NestJS  API    │   REST · CQRS · auth · validation
   └────────┬─────────┘
            │
            ├── fast? ─────────────────▶  respond ✔
            │
            └── slow or expensive?
                        │
                        ▼
              ┌───────────────────┐
              │ RabbitMQ  /  SQS  │   retries · DLQ · per-tenant
              └─────────┬─────────┘
                        ▼
              ┌───────────────────┐
              │      workers      │   LLM · FFmpeg · cron
              └─────────┬─────────┘   ECS Fargate · PM2
                        ▼
              ┌───────────────────┐
              │    persistence    │   Postgres · Mongo · Redis · S3
              └─────────┬─────────┘
                        ▼
                 notify the user ✔
```

> **The one rule behind that whole diagram:** a 90-second model call has no
> business in a request handler. Everything to the right of the branch exists
> so the user gets a response in 200ms and the truth arrives later.

And what happens after the merge, which is the half most profiles skip:

```
   ship ──▶ deploy ──▶ observe ──▶ page ──▶ fix ──▶ redesign
     ▲                                                   │
     └───────────────────────────────────────────────────┘
```

<details>
<summary><b>The full stack, as a tree →</b></summary>

```console
bernard@accra:~$ tree ~/stack -L 2 --dirsfirst

~/stack
├── daily/
│   ├── TypeScript · JavaScript
│   ├── React · Next.js
│   ├── Node.js · NestJS · Express
│   ├── PostgreSQL · MongoDB · Redis
│   ├── RabbitMQ · AWS SQS
│   └── Docker · Prisma
├── ai/
│   ├── OpenAI · Google Gemini/Vertex · Azure AI Foundry
│   ├── RAG · embeddings · Pinecone · vector search
│   ├── structured output · schema validation · guardrails
│   └── Whisper · FFmpeg pipelines · real-time voice over WebSocket
├── cloud/
│   ├── AWS ....... EC2 · S3 · SQS · Lambda · ECS Fargate · ECR · SES
│   ├── GCP ....... Cloud Run · Vertex AI · Secret Manager
│   ├── Azure ..... AI Foundry, region-pinned deployments
│   └── self-host . Dokploy · Traefik · Nginx · PM2 · DigitalOcean
├── security/
│   ├── OWASP ZAP assessments · XSS triage · auth flow review
│   └── CSP & header hardening · secrets & credential rotation
└── also-worked-with/
    ├── Python · C# · Unity · Vue · Flutter
    └── GraphQL · FastAPI · MySQL · Supabase · Firebase · Stripe
```

</details>

<details>
<summary><b>Three opinions I'll defend in a code review →</b></summary>
<br/>

**Schema-validate every model response.** An LLM in a pipeline with no human in the loop is an untrusted input source. Validate, threshold on confidence, and fall back — never write unverified output to someone's CRM.

**The thing you didn't instrument is the thing that will page you.** Structured logs and error tracking go in before launch, not after the first incident. I've added swap to a locked-out box at an unpleasant hour; it teaches you fast.

**Boring deploys are a feature.** One pipeline run, reproducible, reversible. If shipping is exciting, something is wrong.

</details>

---

## If you're a founder

You need someone who can take an idea to a live product without a platform team behind them. That's the job I've done five times.

**Zero to production, repeatedly:** MVP shipped in ~4 weeks at Bridge Labs, then owned for 15 months. A job portal from concept to launch and a year of operating it. A fintech co-founded as CTO. An AI authoring platform built and shipped inside an existing product.

**What my first 30 days look like:**

```
week 1   read the code, map the systems, find what's undocumented
week 2   fix something small and ship it — proves the whole pipeline works
week 3   close the security and reliability gaps nobody has had time for
week 4   first real feature, with monitoring attached before it goes live
```

**What that gets you:** one person covering frontend, backend, data model, queues, deploys, billing integration, and security review — with documentation left behind so you're not dependent on me forever. I've inherited an undocumented five-app platform and written the technical map of record for it.

---

## Selected work

Problem first, because the tech list is the least interesting part.

| Problem | What I built | Outcome |
|---|---|---|
| **Five-app platform, one departing engineer, no map** | Took engineering ownership: 5 Next.js apps on shared Atlas, an SQS→Lambda→Fargate media pipeline, a Cloud Run bridge for real-time voice AI | Platform documented and operable; consulting engagement, 2026 → now |
| **Course creation took experts days per module** | AI course authoring tool + the generation engine behind it — block library, command executor, authoring state machines, async generation on RabbitMQ | Structured, publishable courses from a single prompt |
| **LLM outputs unsafe for a B2B education product** | Region-pinned Azure AI Foundry deployments for GDPR, layered content filters with custom blocklists and prompt-level guardrails | Closed a classifier false-negative gap on image generation |
| **Lead research ate most of a team's day** | Prospecting pipeline: scraping, LLM qualification and enrichment, CRM write-back, schema-validated with confidence thresholds | MVP live in ~4 weeks; owned for 15 months |
| **Client app with no production discipline** | Dokploy/Traefik on DigitalOcean, HTTPS, pg_dump/pg_restore migrations, encrypted S3-compatible storage, monitoring, structured logging, Prisma pool tuning | Live, monitored, ZAP-assessed and remediated |
| **Slow listing pages on a live job portal** | Schema tuning and targeted indexes on the hottest queries; owned deploys, caching and incidents | Meaningful p95 reduction, [jobsbyus.com](https://jobsbyus.com/) |
| **VR app broke after a 3D WebView upgrade** | Traced multi-root-cause input bugs — event camera, coordinate clamping, caret, scroll — plus Quest/Windows builds and a containerised headless Linux server | Input restored; multiplayer testable in Docker |

<details>
<summary><b>Also: side builds and one wind-down →</b></summary>
<br/>

**RAG support agent** — OpenAI + Pinecone, answers with citations back to source so every claim is traceable. Plus a multilingual retrieval assistant on Azure AI Foundry with cross-language quality validation.

**[AI Flashcard SaaS](https://ai-flashcard-smoky.vercel.app/flashcard)** — AI-generated flashcards from text and documents, Stripe Checkout with webhook-driven entitlement enforced server-side.

**[8th Wonder](https://8thwonder.xyz)** *(wound down)* — co-founded a fintech for retail access to financial markets as CTO; led technical decisions, built a small team, shipped the initial product.

</details>

---

## Five years, as a commit log

```console
bernard@accra:~$ git log --graph --oneline --since="5 years ago"

* 2026-08  consulting: engineering ownership of a 5-app SaaS platform
|          media pipeline · live-AI bridge · AWS + GCP
* 2026-08  code-raccoon: wrapped a 20-month tenure
|          authoring tool + the AI generation engine behind it
* 2026-05  bridge-labs: closed a 15-month engagement
|          MVP in 4 weeks, then hardening, integrations, incidents
* 2026-01  unity: production VR debugging + Quest build pipeline
|
* 2025-01  code-raccoon: joined — full-stack, AI systems
|          block library · CQRS · RabbitMQ · Redis
* 2024-12  xcelsz: closed out a 3.5-year part-time contract
|          REST APIs · e-commerce · first CI/CD pipelines
* 2024-10  brics-africa: handed over jobsbyus after a year live
|          lead of three engineers · schema tuning · p95 work
* 2024-06  clanzero: registered the agency
|
* 2024-01  8th-wonder: co-founded, CTO — later wound down
|
* 2023-11  brics-africa: lead engineer, commercial job portal
|
* 2021-06  xcelsz: first commercial role — Node.js, MySQL, deploys
|
* 2021-06  (root) started counting
```

> The overlaps are deliberate. Contracts ran alongside employed roles — that's
> where most of the infrastructure and ops experience actually came from.

---

<div align="center">

<img height="165em" src="https://github-readme-stats.vercel.app/api?username=Borngod&show_icons=true&theme=github_dark&hide_border=true&count_private=true&bg_color=0d1117" />
<img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Borngod&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&langs_count=8" />

</div>

---

<div align="center">

### Still reading? Then we should probably talk.

[![Email](https://img.shields.io/badge/appiahbernard42@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117)](mailto:appiahbernard42@gmail.com)
[![LinkedIn](https://img.shields.io/badge/bernard--appiah360-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117)](https://www.linkedin.com/in/bernard-appiah360)

**Open to full-stack, AI engineering and platform roles — remote or Accra.**
Happy to talk shop about RAG, LLM ops, queue architecture, or self-hosted infrastructure.

<img src="https://komarev.com/ghpvc/?username=Borngod&style=flat-square&color=58A6FF" alt="Profile views" />

</div>
