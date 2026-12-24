<!-- Animated header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Jatin%20Gupta&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full-stack%20engineer%20moving%20into%20AI%20%C2%B7%20I%20ship%20products%20end%20to%20end&descAlignY=60&descSize=18" alt="Jatin Gupta, software engineer" width="100%" />

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2F81F7&center=true&vCenter=true&width=760&height=45&lines=Full-stack+engineer+%E2%86%92+AI+engineer;Sole+engineer+on+3+client+platforms;Built+CricRadio%3A+100K%2B+downloads%2C+10K%2B+DAU;Now+building+AI%3A+multi-agent+systems+%C2%B7+RAG;Open-source+contributor:+Pangolin+(YC)+%C2%B7+TaskDesk;Remote+for+US+%26+worldwide+teams" alt="AI Engineer, forward-deployed and founding engineer, remote worldwide" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-Full--Stack%20%7C%20Backend%20%7C%20AI%20Engineer%20%7C%20FDE%20%7C%20Founding-2ea44f?style=for-the-badge" alt="Open to Full-Stack, Backend, AI Engineer, FDE and Founding Engineer roles" />
  <img src="https://img.shields.io/badge/On--site-India-blue?style=for-the-badge" alt="On-site in India" />
  <img src="https://img.shields.io/badge/Remote-Worldwide-blue?style=for-the-badge" alt="Remote worldwide" />
  <img src="https://img.shields.io/badge/Full--time%20%7C%20Part--time%20%7C%20Freelance-purple?style=for-the-badge" alt="Full-time, part-time or freelance" />
  <img src="https://img.shields.io/badge/Replies-Within%20a%20Day-orange?style=for-the-badge" alt="Replies within a day" />
</p>

<p align="center">
  <a href="mailto:jatin.gupta.engineer@gmail.com?subject=Interview%20invite%20for%20Jatin"><img src="https://img.shields.io/badge/Invite%20me%20to%20interview-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Invite me to interview by email" /></a>
  <a href="https://www.linkedin.com/in/jatin-gupta9120/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/jatingupta9905"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://leetcode.com/u/Jatingupta9120/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
</p>

---

## For founders, in 30 seconds

- **What I do:** I'm a full-stack engineer moving into AI. I turn a business problem into a working product: the
  backend, real-time features, integrations and AWS deployment, and now the AI around them (LLM pipelines, agents,
  document AI). My latest proof:
  [ClinicFlow AI](https://github.com/Jatingupta9120/clinicflow-ai), a multi-agent assistant with
  [a live demo](https://clinicflow-ai-liart.vercel.app) and 45/46 evals passing, plus
  [ReelForge AI](https://github.com/Jatingupta9120/reelforge-ai) and [Loopsend](https://loopsend-nu.vercel.app).
- **Open source:** Merged fixes for a Redis race condition in
  [Pangolin](https://github.com/fosrl/pangolin) (YC S25, [#4337](https://github.com/fosrl/pangolin/pull/4337)) and a server-mode bug in
  [TaskDesk](https://github.com/taskdeskdev/taskdesk) ([#3434](https://github.com/taskdeskdev/taskdesk/pull/3434)).
  Two more Pangolin PRs are in review ([#4361](https://github.com/fosrl/pangolin/pull/4361), [#4386](https://github.com/fosrl/pangolin/pull/4386)),
  and I test other contributors' Pangolin PRs.
- **Proof:** 2.5 years in production. Software Engineer at **Melonleaf Consulting**, where I'm the **sole engineer
  on 3 client platforms**, coordinating directly with client teams. Before that I architected **[CricRadio](https://cricradio.com/)**
  (100K+ Play Store downloads, 10K+ daily users) and built the backend of **IGX**, India's first digital
  natural-gas trading platform.
- **How I work:** I sit with the customer, find the real problem, ship fast, and stay accountable for it working.
  That is the forward-deployed engineer job, and it's how I already work.
- **Where and how:** on-site anywhere in India, or remote worldwide with overlap for US, Europe and APAC teams.
  Full-time, part-time or freelance.

👉 **Hiring?** [**Send an interview invite**](mailto:jatin.gupta.engineer@gmail.com?subject=Interview%20invite%20for%20Jatin): a role link or two lines is enough. I reply within a day.

---

## Open source

| Project | Contribution | Status |
|---|---|---|
| [**fosrl/pangolin**](https://github.com/fosrl/pangolin) (YC, self-hosted tunnelled reverse proxy) | Fix a race in Docker container-chunk reassembly: concurrent WebSocket frames overwrote each other's chunk in a shared Redis key, so blueprints for sites with 15+ containers were never applied. Per-chunk keys, an atomic `SET NX` claim so a batch applies exactly once across gateway nodes, and a concurrency test. | ✅ Merged · [#4337](https://github.com/fosrl/pangolin/pull/4337) |
| [**taskdeskdev/taskdesk**](https://github.com/taskdeskdev/taskdesk) (self-hosted background AI agents) | Fix server mode running Codex launchers on the wrong Node when a system `node` came first on `PATH`, which made Codex turns fail. The service's own Node now takes priority, with tests. | ✅ Merged · [#3434](https://github.com/taskdeskdev/taskdesk/pull/3434) |
| [**fosrl/pangolin**](https://github.com/fosrl/pangolin) (YC) | Close raw resource listeners when a resource is disabled. | 🔍 In review · [#4361](https://github.com/fosrl/pangolin/pull/4361) |
| [**fosrl/pangolin**](https://github.com/fosrl/pangolin) (YC) | Allow NS delegation for the domains defined in `config.yml` (`type: ns`), so a base domain can be delegated to Pangolin's DNS. The issue is assigned to me. | 🔍 In review · [#4386](https://github.com/fosrl/pangolin/pull/4386) for issue [#4135](https://github.com/fosrl/pangolin/issues/4135) |
| [**1inch/sdks**](https://github.com/1inch/sdks) (DeFi SDKs) | Check the event topic before decoding Aqua logs, so other events are no longer read as `Docked`; document fetching event logs with viem. | 🔍 In review · [#144](https://github.com/1inch/sdks/pull/144), [#145](https://github.com/1inch/sdks/pull/145) |
| [**1inch/cross-chain-sdk**](https://github.com/1inch/cross-chain-sdk) | Mark the ESM build output as a module. | 🔍 In review · [#101](https://github.com/1inch/cross-chain-sdk/pull/101) |
| [**fosrl/pangolin**](https://github.com/fosrl/pangolin) (YC) | Report: the domain namespaces list omits namespaces whose id differs from their domain id. | 🐛 Issue open · [#4396](https://github.com/fosrl/pangolin/issues/4396) |
| [**rivet-dev/rivet**](https://github.com/rivet-dev/rivet) (YC) | Report, with a reproduction: a connection action with an unencodable argument never settles. | ✅ Issue closed as completed · [#6095](https://github.com/rivet-dev/rivet/issues/6095) |

**Code reviews on Pangolin:** I run other contributors' PRs against the old code and report what I find. For example,
the authors followed up on [#4249](https://github.com/fosrl/pangolin/pull/4249) (list totals counting other orgs' rows),
[#4385](https://github.com/fosrl/pangolin/pull/4385) (blueprint export dropping `policy` and `rules`) and
[#4381](https://github.com/fosrl/pangolin/pull/4381) (overlapping CIDR allocation, added IPv6 tests).

**Smaller fixes in review:**
[TorBox media center #72](https://github.com/TorBox-App/torbox-media-center/pull/72) ·
[Hydrata run_anuga #55](https://github.com/Hydrata/run_anuga/pull/55) ·
[Cyborg proxy #1](https://github.com/Cyborg-Network/cyborg-proxy/pull/1), [#2](https://github.com/Cyborg-Network/cyborg-proxy/pull/2) ·
[project-raven #42](https://github.com/Laxcorp-Research/project-raven/pull/42) ·
[Zbooni hammock #25](https://github.com/Zbooni/hammock/pull/25) ·
[Vinelab RSS #18](https://github.com/Vinelab/RSS/pull/18)

---

## Featured work

### 🩺 [ClinicFlow AI](https://github.com/Jatingupta9120/clinicflow-ai): multi-agent clinic assistant

**[Try the live demo](https://clinicflow-ai-liart.vercel.app)** · [2-minute video](https://github.com/Jatingupta9120/clinicflow-ai/blob/main/docs/demo.mp4) · [write-up: what I built and what broke](https://medium.com/@jatinofficial9120/i-built-a-multi-agent-clinic-assistant-to-learn-ai-engineering-heres-what-broke-8fab07ebc129)

Answers patient questions from the clinic's own documents with citations, and books or cancels appointments.

- **Multi-agent with LangGraph:** a safety agent and a supervisor route to FAQ and booking agents, with tool calling
  and hand-off to a human when needed.
- **Grounded answers:** hybrid-search RAG on pgvector; every answer cites the documents, and citations are checked.
- **Safe actions:** the user confirms before any booking; conversation memory across turns.
- **Measured:** a self-written eval set, **45 of 46 cases passing**, plus automated tests in GitHub Actions.

`Python` `FastAPI` `LangGraph` `PostgreSQL + pgvector` `React` `TypeScript` `Docker`

### 🎬 [ReelForge AI](https://github.com/Jatingupta9120/reelforge-ai): AI pipeline that turns one video into a week of content

One long talking-head video in; Shorts, Reels, captions, thumbnails, platform copy, a posting calendar and YouTube
drafts out. I built it to run my own channel.

- **Self-repairing speech-to-text:** Whisper `medium` + `large-v3`; weak regions are detected against a silence map,
  re-transcribed and spliced back.
- **Grounded LLM steps:** schema-validated JSON; every caption must cite the transcript, invented numbers are rejected.
- **Provider fallback:** Claude, then Ollama, then rules, with retries, caching and usage logs.
- **Production habits:** incremental stages that resume after a crash, golden-set evals (WER, clip precision/recall),
  a policy engine against account flags, and a memory fix that runs two speech models on 8 GB.

`Python` `faster-whisper` `LLMs` `ffmpeg` `YouTube Data API + OAuth` `pytest`

### 🔁 [Loopsend](https://github.com/Jatingupta9120/loopsend): paste a post link, get a WhatsApp-ready GIF

**[Try it live](https://loopsend-nu.vercel.app)** · free, no sign-up · [source and system design](https://github.com/Jatingupta9120/loopsend)

Posts on X, Giphy, Tenor and other sites often can't be saved straight to WhatsApp. Loopsend finds the clip behind a
link and converts it into a WhatsApp GIF, sticker, video or GIF file.

- **Runs at zero hosting cost:** a FastAPI function on Vercel only resolves the link; the browser downloads the media
  and converts it with ffmpeg.wasm.
- **Safe with user links:** SSRF guard, and a size-capped proxy that only serves signed URLs.
- **Designed to grow:** a server mode with Redis queues and workers, a system design document, 5 architecture
  decision records, tests and CI.

`Next.js` `TypeScript` `Python` `FastAPI` `ffmpeg.wasm` `yt-dlp` `PWA`

### 🏨 [Pandawan HMS](https://github.com/Jatingupta9120/pandawan-hms): hotel management system with QR room service

Front desk, room calendar, guest ordering by QR code, kitchen tickets, housekeeping and GST invoicing for a resort.

- **Money-safe:** integer paise, idempotency keys on creates, and compare-and-set status changes, so a retry never double-charges.
- **Real time:** a guest orders from the room, the kitchen is alerted, and delivery posts the charge to the bill.

`Go` `SQLite` `React Native` `Expo` `TypeScript`

### 🏢 Production work

| Platform | What I built | Result |
|---|---|---|
| **Live virtual events** (Melonleaf client) | NestJS API, attendee app and admin dashboard; Daily.co WebRTC video (1,000+ concurrent users per event across rooms of up to 200, green rooms), real-time chat, Q&A and polls over Socket.io; Prometheus/Grafana alerts; AWS deploys with automatic rollback | Led the root-cause fix of a live audio incident in **2 days**, cut video load per attendee **3-4x**, fixed 7 more defects before the next event |
| **Commercial leasing** (Melonleaf client) | NestJS + Next.js platform: **159 REST endpoints**, 36-page staff portal, 15-minute incremental sync with retries and a dead-letter store | DocuSign embedded signing with HMAC-verified webhooks; **AI document pipeline** on GCP: BullMQ + **Google Document AI** extract uploaded documents and turn them into leads (IAM-scoped service accounts); 17 lease templates filled from deal data |
| **B2B wholesale ordering** (Melonleaf client) | NestJS API + Next.js frontend; orders run as one MongoDB transaction (stock, discounts, minimums) | Two-way **Salesforce** integration; AWS stack (EC2, S3/CloudFront, nginx, backups) and migration to MongoDB Atlas |
| **[CricRadio](https://cricradio.com/)** (Lifease Solutions) | Architected the backend: Node.js/NestJS microservices, 10GB+ data, Express-to-NestJS migration, CI/CD | **100K+ downloads, 10K+ DAU**; API **800 ms to 400 ms**, DB load -35%, deploys 45 to 27 min, 99.5% availability |
| **IGX** (Big Oh Tech) | Backend from scratch for India's first digital natural-gas trading platform: data model, CRUD and bulk-upload APIs, Redis caching, service gateway | Shared infrastructure every endpoint runs on |


<details>
<summary><b>🌐 Live products and client sites</b> (SaaS and websites I built for clients)</summary>

| Site | What it is |
|---|---|
| **[Lumos ERP](https://demo.lumoserp.com/)** | School management SaaS: attendance, marks and results, fee invoices and receipts, timetables and parent notices, with one workspace for admins, teachers, parents and students |
| **[AyurCare Health](https://www.ayurcarehealth.com/)** | Ayurvedic health brand: formulations browsable by health concern, consultations, therapies, enquiries and hiring |
| **[Divya Makeup Studio](https://divya-makeup-studio.vercel.app/)** | Bridal makeup studio and academy: services, classes and bookings |
| **[Baahubali Gym](https://baahubali-gym.vercel.app/)** | Gym website: training programs, memberships and free-trial booking |
| **[SinghMunch](https://sher-e-punjab-frontend.vercel.app/)** | Restaurant ordering: menu to doorstep, delivery or collection, online or cash payment, order tracking |

</details>

---

## Why founders hire me

- **I own outcomes, not tickets.** I run client platforms alone: architecture, building, AWS, deploying and support.
- **I'm comfortable in front of customers.** I ask questions until I understand the problem, and I say so when
  something isn't worth building.
- **I fix production fast.** Root cause, fix, then rehearsals and monitoring so it doesn't happen again.
- **I communicate async, clearly.** Short written updates, no disappearing for weeks.

## Stack

| | |
|---|---|
| **AI** | Multi-agent systems (LangGraph), tool calling, MCP, LLM pipelines, RAG with pgvector, Google Document AI, speech-to-text (Whisper), evals, Claude, Ollama, FastAPI |
| **Backend** | TypeScript, Python, Go, NestJS, Node.js, REST, microservices, Kafka, WebSockets, WebRTC (Daily.co), OAuth 2.0, webhooks |
| **Data and queues** | PostgreSQL, MongoDB, Redis, BullMQ |
| **Frontend** | React, Next.js, Tailwind CSS |
| **Cloud and DevOps** | AWS (EC2, S3, CloudFront), GCP (IAM, Document AI), Docker, Kubernetes, GitHub Actions, Nginx, Prometheus, Grafana |
| **Integrations** | Salesforce, DocuSign, MRI Software, Google Document AI, YouTube Data API |

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,go,nestjs,nodejs,react,nextjs,postgres,mongodb,redis,aws,docker,kubernetes,githubactions&perline=14" alt="Python, TypeScript, NestJS, Node.js, React, Next.js, PostgreSQL, MongoDB, Redis, AWS, Docker, Kubernetes, GitHub Actions" />
</p>

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Jatingupta9120&show_icons=true&theme=highcontrast&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jatingupta9120&theme=highcontrast&hide_border=true&layout=compact" alt="Top languages" />
</p>

---

## 📬 Interview me

Open to **Full-Stack, Backend, AI Engineer, Forward-Deployed Engineer and Founding Engineer** roles:
**on-site in India or remote worldwide**, as **full-time, part-time or freelance**. Best fit: teams adding AI to a real product, where I can own the backend and the AI part.
Open-source maintainers: I also take short, fixed-scope contract work on your project.
Send any of these and I'll reply within a day:

1. A role or job link
2. The problem you're hiring for, in a few lines
3. Full-time, part-time, freelance or a paid trial project

- Email: [jatin.gupta.engineer@gmail.com](mailto:jatin.gupta.engineer@gmail.com?subject=Interview%20invite%20for%20Jatin)
- LinkedIn: [linkedin.com/in/jatin-gupta9120](https://www.linkedin.com/in/jatin-gupta9120/)
- X: [@jatingupta9905](https://x.com/jatingupta9905)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" alt="footer" width="100%" />
