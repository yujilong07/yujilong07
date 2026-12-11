<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=140&section=header&text=&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=32&duration=2800&pause=1200&color=A78BFA&center=true&vCenter=true&width=960&lines=Markiian+Babaiev;Python+Backend+Developer;LLM+%26+AI+Products;FastAPI+%7C+PostgreSQL+%7C+Docker;Building+from+Rome%2C+Italy" alt="Typing SVG" />

<br/>

<p>
  <img src="https://img.shields.io/badge/CS_Student-NURE_(Kharkiv)-7C3AED?style=flat-square&logo=graduation-cap&logoColor=white"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Specialization-Artificial_Intelligence-10B981?style=flat-square"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Based_in-Rome,_Italy-6366F1?style=flat-square&logo=googlemaps&logoColor=white"/>
</p>

<p>
  <a href="https://www.linkedin.com/in/markiian-babaiev-79197b353/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  &nbsp;
  <a href="mailto:yujilong07@gmail.com">
    <img src="https://img.shields.io/badge/Email-Reach_Out-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  &nbsp;
  <a href="https://t.me/meilong23" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-Message-0088cc?style=for-the-badge&logo=telegram&logoColor=white"/>
  </a>
  &nbsp;
  <a href="https://mlgr.onrender.com" target="_blank">
    <img src="https://img.shields.io/badge/MLGR-Try_it_live-ec4899?style=for-the-badge&logo=render&logoColor=white"/>
  </a>
</p>

</div>

<br/>

---

## About

I'm a **Python backend developer** and second-year Computer Science student (specialization: **Artificial Intelligence**) at **NURE — Kharkiv National University of Radio Electronics**, studying remotely from **Rome, Italy**.

I build backend systems and LLM-powered products and take them all the way to production. My main project, **[MLGR](https://github.com/yujilong07/MLGR)**, is a live platform that turns student notes into academic documents formatted to the standard: FastAPI, PostgreSQL, Redis, a job queue, 200+ tests, CI and deployment, all built and maintained by me. Last summer I worked as a backend developer and DevOps engineer on a team SaaS project at the NIX bootcamp (Django + AWS + GitLab CI/CD).

Outside Python I write Java (a WebSocket messenger), C++ (a Linux focus tracker in progress) and tinker with ESP32 hardware.

**Long-term goal:** ML Backend / MLOps engineering.

**Open to:** Junior Python Backend roles · AI/LLM-focused backend roles · Remote, Rome-based or EU positions

---

## Tech Stack

### Languages

<p>
  <img src="https://skillicons.dev/icons?i=python,java,cpp,javascript&theme=dark"/>
</p>

### Backend

<p>
  <img src="https://skillicons.dev/icons?i=fastapi,flask,django,nodejs&theme=dark"/>
</p>

### Databases & Infrastructure

<p>
  <img src="https://skillicons.dev/icons?i=postgres,redis,docker,nginx,linux&theme=dark"/>
</p>

### Cloud & Tooling

<p>
  <img src="https://skillicons.dev/icons?i=aws,githubactions,gitlab,git,postman,vim&theme=dark"/>
</p>

---

## What I Work With

| Domain | Level | Details |
|---|---|---|
| **Backend Engineering** | Advanced | FastAPI, Flask, Django, REST APIs, JWT auth, SQLAlchemy / SQLModel, Alembic, Pydantic |
| **LLM Integration** | Advanced | OpenAI-compatible APIs (Groq, Regolo AI), streaming responses, fallback models, caching, prompts that don't invent facts |
| **Async & Job Systems** | Advanced | Celery, Redis queues, limited-concurrency build queues, rate limiting (slowapi) |
| **Testing & Quality** | Experienced | pytest (200+ tests in MLGR), JUnit 5, Mockito, CI on every push |
| **Containers & Deploy** | Advanced | Docker, Docker Compose, Caddy, Render, Railway, Netlify, Neon PostgreSQL |
| **Cloud & CI/CD** | Experienced | AWS (ECR, Elastic Beanstalk, S3), GitHub Actions, GitLab CI/CD |
| **Data & ML** | Learning | NumPy, pandas, EDA, regression, A/B testing, time-series forecasting (SARIMAX), Dash |

---

## Featured Projects

<details open>
<summary><b>MLGR — Academic Report Generator with AI</b> &nbsp;·&nbsp; <a href="https://mlgr.onrender.com">live</a></summary>

<br/>

> Students write the content; MLGR builds a properly formatted `.docx`, PDF or LaTeX document, and AI drafts the introduction and conclusion from their own work. Live in production, current release **v1.1.2**.

| Attribute | Detail |
|---|---|
| **Stack** | FastAPI · SQLModel · Alembic · PostgreSQL (Neon) · Redis · Celery · Docker · Caddy · Groq API |
| **Documents** | Lab reports, essays (реферат), coursework and diploma theses; title pages for 27 universities and colleges |
| **Output** | DOCX with a real table of contents, server-rendered PDF preview, LaTeX export ready for Overleaf |
| **Standards** | ДСТУ 3008:2015 (Ukraine), Italian and Slovak university conventions, APA-like international |
| **AI** | Streamed introduction and conclusion, long works summarised part by part, fallback model and caching |
| **Interface** | Ukrainian · English · Italian · Slovak, live A4 preview, formula editor, Python → LaTeX |
| **Production** | Build queue with place-in-queue indicator, stateless web service, strict CSP, rate limits and quotas, e-mail verification and password reset, 200+ tests, CI on every push, Render deploys from `master` |
| **Repository** | [github.com/yujilong07/MLGR](https://github.com/yujilong07/MLGR) |

**Why it matters:** this is my strongest project: a real product with real users, where I own everything from the LLM pipeline and document rendering to the queue, security and deployment.

</details>

<details>
<summary><b>ContractAI — AI Contract Analysis Platform</b> &nbsp;·&nbsp; Rome AI & Tech Week 2026 hackathon</summary>

<br/>

> Upload a PDF or DOCX contract and get legal analysis, risk scoring, charts and a voice summary in Italian. Built for Italian SMEs that review supplier contracts without a legal team.

| Attribute | Detail |
|---|---|
| **Stack** | FastAPI · Pydantic · Regolo AI (Qwen, OpenAI SDK) · PDF/DOCX parsing · ElevenLabs · Vite + JS · Chart.js |
| **Features** | Structured data extraction from contracts, chat with answers citing specific clauses, per-user chat history and folders, Google Calendar integration |
| **My role** | Backend and AI pipeline |
| **Repository** | [github.com/yujilong07/ContractAI](https://github.com/yujilong07/ContractAI) |

</details>

<details>
<summary><b>UpStack — Team SaaS Project</b> &nbsp;·&nbsp; NIX Summer Bootcamp 2026</summary>

<br/>

> Full-stack team project where I was responsible for backend logic and the whole cloud infrastructure.

| Attribute | Detail |
|---|---|
| **Stack** | Django · React · Supabase / PostgreSQL · AWS · Docker |
| **My role** | Backend developer & DevOps |
| **Delivered** | Backend logic, deployment to AWS (ECR, Elastic Beanstalk, S3 static hosting), GitLab CI/CD pipelines |

</details>

<details>
<summary><b>MeiGa — Desktop Messenger in Java</b></summary>

<br/>

> Real-time chat, file sharing and peer-to-peer audio calls over a custom WebSocket server.

| Attribute | Detail |
|---|---|
| **Stack** | Java 17 · JavaFX · java-websocket · PostgreSQL · HikariCP · Maven · JUnit 5 / Mockito · Docker Compose |
| **Features** | Read receipts, edit/delete messages, typing indicator, user search, file and image sharing, UDP audio calls with WebSocket signalling |
| **Repository** | [github.com/yujilong07/MeiGa](https://github.com/yujilong07/MeiGa) |

</details>

<details>
<summary><b>DevTracker (SeDevu) — Learning Tracker for Developers</b> &nbsp;·&nbsp; <a href="https://golden-biscotti-372732.netlify.app/index.html">live</a></summary>

<br/>

> Track learning topics, log daily progress and keep a streak, inspired by GitHub's contribution graph.

| Attribute | Detail |
|---|---|
| **Stack** | Flask · Flask-SQLAlchemy · Flask-Migrate · PostgreSQL · JWT (with token blocklist) · bcrypt · Gunicorn · Chart.js |
| **Deployment** | Railway (API + PostgreSQL) · Netlify (frontend) |
| **Repository** | [github.com/yujilong07/SeDevu](https://github.com/yujilong07/SeDevu) |

</details>

<details>
<summary><b>FocusGuard — Focus Tracker in C++</b> &nbsp;·&nbsp; in progress</summary>

<br/>

> A focus/productivity tool that watches active windows and blocks distracting apps with a warn-then-block state machine, with a desktop and a phone version linked together.

| Attribute | Detail |
|---|---|
| **Stack** | C++17 · CMake · KWin scripting · D-Bus (sd-bus) · planned computer vision (OpenCV, YOLO, MediaPipe) |
| **Design** | Platform-independent core (`FocusStateMachine`, `SessionManager`) behind abstract interfaces (`IWindowWatcher`, `ICameraWatcher`); Linux / KDE Plasma is the first target |

</details>

<details>
<summary><b>Smaller projects</b></summary>

<br/>

| Project | What it is |
|---|---|
| [MeiStatLib](https://github.com/yujilong07/MeiStatLib) | Python library of 33 statistical functions on top of NumPy: descriptive stats, correlation (Pearson, Spearman, Kendall), normalization |
| [Meitator](https://github.com/yujilong07/Meitator) | C++ CLI that converts DOCX ↔ PDF through headless LibreOffice, with file search and name-conflict handling |

</details>

---

## Experience

### Backend Developer & DevOps — NIX Summer Bootcamp (UpStack team project)
`Summer 2026 · remote`

Worked on **UpStack**, a team-built SaaS application, owning both backend logic and cloud infrastructure.

- Implemented backend application logic in Django
- Deployed the application to AWS (ECR, Elastic Beanstalk, S3 static hosting)
- Set up and maintained GitLab CI/CD pipelines

`Django` `AWS` `Docker` `GitLab CI/CD` `PostgreSQL`

### Creator & Maintainer — MLGR
`2026 – present`

Designed, built and run a public LLM-powered document platform: from v1.0.0 to v1.1.2 with multi-language support, LaTeX export, a build queue, security hardening and 200+ automated tests.

`FastAPI` `PostgreSQL` `Redis` `Celery` `Docker` `LLM`

---

## Highlights

<div align="center">

| | |
|---|---|
| 🚀 **MLGR in production** | Live at [mlgr.onrender.com](https://mlgr.onrender.com), 4 interface languages, 4 formatting standards, 27 universities |
| 🧪 **Tested & automated** | 200+ pytest tests, CI on every push, auto-deploy from `master` |
| 🏆 **Hackathon** | Built ContractAI at Rome AI & Tech Week 2026 |
| ☁️ **Cloud & DevOps** | Owned AWS infrastructure and CI/CD for a team SaaS at NIX bootcamp |

</div>

---

## Currently

```yaml
Building:
  - MLGR: growing the user base and preparing it for more load
  - FocusGuard: C++ focus tracker (Linux first, phone version next)

Learning:
  - Machine learning & neural networks
  - Data analysis: regression, A/B testing, time-series forecasting
  - System design & distributed backend systems
  - Advanced Docker & DevOps workflows

Long-term:
  - ML Backend / MLOps engineering

Open To:
  - Junior Python Backend Developer roles
  - AI / LLM-focused backend roles
  - Remote, Rome-based & EU positions
```

---

## Languages

- Ukrainian — Native
- English — B2
- Italian — B1

---

## Connect

<div align="center">

<a href="mailto:yujilong07@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-yujilong07@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
&nbsp;
<a href="https://www.linkedin.com/in/markiian-babaiev-79197b353/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-Markiian_Babaiev-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
&nbsp;
<a href="https://t.me/meilong23" target="_blank">
  <img src="https://img.shields.io/badge/Telegram-meilong23-0088cc?style=for-the-badge&logo=telegram&logoColor=white"/>
</a>

</div>

<br/>

<div align="center">

*Building backend systems and AI products, one project at a time.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer" width="100%"/>

</div>
