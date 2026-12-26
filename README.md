<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=190&section=header&text=Hi,%20I'm%20Suyash%20Jadhav&fontSize=40&fontAlignY=36&animation=twinkling&desc=Final-Year%20CSE%20Student%20at%20BIT%20Mesra&descSize=18&descAlignY=56" alt="Header"/>
</p>

<p align="center">
  <a href="https://github.com/suyashpjadhav">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=620&lines=Backend+%26+Full-Stack+Engineer;Agentic+AI+%26+RAG+Builder;Android+Developer+(Kotlin);Product-minded+Engineer;1500%2B+DSA+problems+%7C+Codeforces+Specialist" alt="Typing animation"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/suyashhj/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/suyashpjadhav">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="mailto:suyashjadhav1603@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://codeforces.com/profile/Destined_to_reach">
    <img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces"/>
  </a>
  <a href="https://huggingface.co/suyashpjadhav">
    <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/>
  </a>
</p>

---

## Highlights

- **Software Engineer Intern at Indunex AI**: built the execution engine, background jobs and UI for a DAG-based workflow engine in a manufacturing ERP
- **Backend that holds up in production**: async job queues, retries, caching (**~22 s → ~2.3 s**), idempotency and CI-tested APIs
- **Agentic AI**: LangGraph agents with function calling and human-in-the-loop approval, plus RAG pipelines and evaluation harnesses
- **Android**: released **Scrollin**, a native Kotlin + Jetpack Compose app ([download APK](https://github.com/suyashpjadhav/Scrollin/releases/tag/v1.1.2))
- **Product-minded**: I build for real users and measure the outcome, from 100+ IntervAI users to latency and accuracy metrics
- **Problem solving**: **1500+** DSA problems solved, **Codeforces Specialist** (max 1499)

---

## About Me

I build software end to end, from APIs, queues and databases to the AI and mobile layers on top. I enjoy making things reliable: async pipelines, caching, idempotency, schema validation and measurable evaluation.

- B.Tech in Computer Science and Engineering at **BIT Mesra** (2023 – 2027), CGPA **8.07/10**
- Currently a **Research Intern (ML)** in the Department of Computer Science, BIT Mesra
- Previously a **Software Engineer Intern** at Indunex AI and a **freelance engineer** building a RAG course generator
- I use AI coding tools (Google Antigravity) daily for code generation, testing and debugging, and I review everything I ship
- Based in Bengaluru, India
- Looking for **SDE, Backend, Full-Stack AI and Android** internship opportunities

### What I work on

| Area | Where to look |
|---|---|
| **Backend & Full-Stack** | [IntervAI](https://github.com/suyashpjadhav/IntervAI), [Event-Sourced Hiring Tracker](https://github.com/suyashpjadhav/mini-hiring-pipeline), Indunex AI workflow engine |
| **Agentic AI & RAG** | [Talent Market Scout](https://github.com/suyashpjadhav/talent-market-scout-agent), RAG course generator, Indunex AI agent nodes |
| **Android** | [Scrollin](https://github.com/suyashpjadhav/Scrollin) |
| **Machine Learning** | AgriAid research, [Tire Safety Classifier](https://github.com/suyashpjadhav/Tire-Safety-Classifier), [SMS Spam Detector](https://github.com/suyashpjadhav/SMS-Spam-Detector) |
| **Product Thinking** | User-facing products, real users and design decisions (see below) |

---

## Product Thinking

I like building things people actually use, so I think about the user and the outcome, not just the code.

- **Shipping to real users:** IntervAI is used by 100+ students for interview prep, and Scrollin is released as a downloadable Android app
- **Designing around the user's workflow:** at Indunex AI, I built features around how manufacturing teams actually work: BOMs, costing, work orders, quotations and approvals
- **Designing for behaviour:** Scrollin adds friction on purpose, with timed math challenges to earn extra screen time, rather than simply blocking apps
- **Designing for trust:** Talent Market Scout pauses for human approval before acting, and never lets the LLM invent numbers
- **Measuring outcomes:** latency (~22 s → ~2.3 s), accuracy (90.4% F1, 69.94% → 86.06%) and test coverage, so decisions are backed by data

---

## Experience

### Software Engineer Intern | Indunex AI
`May 2026 – Jul 2026 · Delhi, India`

**Workflow automation for a manufacturing ERP.**

- Implemented step execution for a **DAG-based workflow engine** (8+ node types such as BOM, cost, work orders and transport, MongoDB-backed) using topological sorting, so each step, including AI agent nodes, runs only after its dependencies and receives all of their outputs
- Collaborated on an **agentic pipeline** that monitors 8+ workflow data sources, detects anomalies (overdue tasks, budget overruns, low stock) and triggers actions such as emails and logs
- Developed **Inngest** background jobs for scheduled email notifications, quotation PDF generation, scheduled workflow triggers, Google Form polling and inventory import, running as durable serverless functions with retries so the REST API stays non-blocking
- Built agent activity logging (tool calls, results, reasoning traces, run IDs) in MongoDB for debugging and audit trails
- Built the **React Flow** frontend that gives each node type a visual interface

**Tech Stack:** Node.js, MongoDB, Inngest, React, React Flow, graphology-dag

---

### Research Intern, Machine Learning | BIT Mesra (Dept. of Computer Science)
`Jan 2026 – Present`

**AgriAid: a modular multimodal crop-advisory pipeline.**

- Engineered a pipeline that routes crop inputs through 2 independent branches (potato disease classification, rice disease severity) into one advisory output
- Fine-tuned an **EfficientNetB0** classifier for 7-class potato leaf disease detection, raising test accuracy from **69.94% to 86.06%** with two-phase training and Weights & Biases tuning
- Designed a 3-stage computer vision pipeline for rice Brown Spot severity: HSV leaf segmentation, **Segment Anything Model (SAM)** lesion detection and IRRI-standard grading, validated on 350 images
- Added a 3-tier confidence protocol (High / Moderate / Low) to flag uncertain predictions and reduce false-positive recommendations

**Tech Stack:** Python, PyTorch, EfficientNetB0, Segment Anything Model (SAM), Weights & Biases

---

### Freelance Software Engineer | RAG Course & Curriculum Generator
`Oct 2025 – Dec 2025 · Remote`

**A retrieval-grounded service that builds courses from PDFs, slides and articles.**

- Built a modular **FastAPI REST service** (Docker) ingesting 3 source formats (PDF, PPTX, articles), with a SQLite hash/version manifest for **idempotent ingestion** that skips unchanged documents
- Integrated a **RAG pipeline (LangChain LCEL)** with a custom cosine-similarity chunker and open-source Hugging Face embeddings (all-mpnet-base-v2)
- Put local (**ChromaDB**) and cloud (**Pinecone**) vector stores behind one interface using the Strategy pattern
- Replaced manual prompt engineering with a compiled **DSPy** pipeline (BootstrapFewShot) for consistent, structured output
- Added deduplication and token budgeting to size retrieved context by course duration

**Tech Stack:** Python, FastAPI, Docker, LangChain, DSPy, ChromaDB, Pinecone, Sentence-Transformers, SQLite

---

## Featured Projects

### Backend & Full-Stack

#### [IntervAI: AI-Powered Interview Preparation Platform](https://github.com/suyashpjadhav/IntervAI)
**A full-stack platform used by 100+ students** that turns a resume into structured, schema-validated STAR interview prep sheets.

- Async job pipeline (**BullMQ + Redis**) that returns **202 Accepted in under 0.5 s** while ~90 s of LLM generation runs in a background worker
- 3-attempt exponential backoff under API rate limits, and **SHA-256 Redis caching** that cut repeat-request latency from **~22 s to ~2.3 s**
- **12+ REST endpoints** with HttpOnly JWT auth, and every LLM output validated against Zod schemas (50+ fields)
- **5 Docker Compose services**, deployed live, with **GitHub Actions CI** running **42 Jest/Supertest tests** on every push and PR

**Tech Stack:** React, Node.js, Express.js, MongoDB, Redis, BullMQ, OpenAI API, Zod, JWT, Docker, GitHub Actions, Jest

**Live Demo:** [intervai-app.vercel.app](https://intervai-app.vercel.app)

---

#### [Event-Sourced Hiring Tracker with NL Search](https://github.com/suyashpjadhav/mini-hiring-pipeline)
**An API-first, event-sourced candidate tracker** with a tamper-evident audit log and a deterministic natural-language search engine.

- SHA-256 hash-chained audit log, with data integrity enforced by 5 SQL triggers, WAL-mode transactions and **optimistic concurrency**
- Deterministic natural-language search (rule parser, AST validator, parameterized SQL compiler, tiered fuzzy name matching) answering queries in **under 4 ms (p95 3.56 ms)**
- Offline evaluation harness over 47 queries: 100% route and exact-AST accuracy, **90.4% clause F1**
- Quality gates (ruff, `mypy --strict`, **176 tests**) enforced by a single check script

**Tech Stack:** Python, FastAPI, SQLAlchemy, SQLite, Alembic, HTMX, Alpine.js, uv

---

#### [Mediversal: Healthcare Management Platform](https://github.com/rakshit432/Mediversal) *(team project)*
**A multi-role healthcare platform** for patients, doctors and admins.

- JWT-based role access control across patient, doctor and admin roles
- Conflict-free appointment booking
- HMAC-verified Razorpay payments
- Symptom triage bot powered by Gemini 2.5 Flash

**Tech Stack:** React 19, Express 5, MongoDB, Gemini API, Razorpay

**Live Demo:** [mediversal-tf2h.vercel.app](https://mediversal-tf2h.vercel.app)

---

### Agentic AI

#### [Talent Market Scout: Human-in-the-Loop Market Intelligence Agent](https://github.com/suyashpjadhav/talent-market-scout-agent)
**A LangGraph agent** that turns hiring requests into market briefs built from live job postings.

- Uses **LLM function calling**, with two **human-in-the-loop** interrupt/resume pauses (clarification, plan approval) and parallel Send fan-out over 20-posting batches
- Keeps every figure in **deterministic Python**, so the LLM never writes numbers
- Separates failed searches from thin markets, with primary/fallback model retries and caching
- **65 tests** on fixtures and fake LLMs; deployed on Vercel + Render

**Tech Stack:** LangGraph, Python, FastAPI, Next.js, TypeScript, Gemini

**Live Demo:** [talent-market-scout-agent-nine.vercel.app](https://talent-market-scout-agent-nine.vercel.app)

---

### Android

#### [Scrollin: Anti-Doomscrolling & Digital Wellbeing App](https://github.com/suyashpjadhav/Scrollin)
**A native Android app** that helps users cut down on short-video doomscrolling. Fully offline, with no servers or telemetry.

- Jetpack Compose + Material 3 UI with **MVVM** and a repository layer; **Room** (3 entities, Flow DAOs) feeds the UI through StateFlow
- An **AccessibilityService** walks the live UI node tree to detect the Instagram Reels feed and exits it with a global back action
- A **foreground service** (Android 14 specialUse) polls UsageStatsManager every 5 s to enforce per-app daily limits, with a full-screen blocking screen and a boot receiver that restarts monitoring
- Timed math challenges across 3 difficulty tiers let users earn extra time

**Tech Stack:** Kotlin, Jetpack Compose, Material 3, MVVM, Room, Coroutines & Flow, AccessibilityService, UsageStatsManager

**Download:** [Scrollin v1.1.2 APK](https://github.com/suyashpjadhav/Scrollin/releases/tag/v1.1.2)

---

### Machine Learning

#### [Tire Safety Classifier](https://github.com/suyashpjadhav/Tire-Safety-Classifier)
**A ResNet-50 transfer-learning classifier** that labels tires as Safe or Defective with ~95% accuracy, deployed as a Gradio app.

**Tech Stack:** PyTorch, torchvision, Gradio, Hugging Face Spaces · **Live Demo:** [Hugging Face Space](https://huggingface.co/spaces/suyashpjadhav/Tire-Safety-Classifier)

#### [SMS Spam Detector](https://github.com/suyashpjadhav/SMS-Spam-Detector)
**A PyTorch logistic-regression spam classifier** reaching 97.5% accuracy and 94% F1 on the UCI SMS Spam Collection.

**Tech Stack:** PyTorch, scikit-learn, Gradio, Hugging Face Spaces · **Live Demo:** [Hugging Face Space](https://huggingface.co/spaces/suyashpjadhav/SMS-Spam-Detector)

---

## 🛠️ Tech Stack & Tools

### **Programming Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)

### **Backend Development**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-E0234E?style=for-the-badge)
![Inngest](https://img.shields.io/badge/Inngest-000000?style=for-the-badge&logo=inngest&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

### **Databases**
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FFB000?style=for-the-badge)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white)

### **Frontend Development**
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=for-the-badge)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?style=for-the-badge&logo=alpinedotjs&logoColor=black)

### **Android**
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)

### **Generative AI & LLMs**
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![DSPy](https://img.shields.io/badge/DSPy-4B0082?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-FF6F61?style=for-the-badge)

### **ML & Computer Vision**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Weights & Biases](https://img.shields.io/badge/Weights_&_Biases-FFBE00?style=for-the-badge&logo=weightsandbiases&logoColor=black)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=for-the-badge)

### **DevOps, Testing & Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Antigravity](https://img.shields.io/badge/Google_Antigravity-4285F4?style=for-the-badge&logo=google&logoColor=white)

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=suyashpjadhav&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=suyashpjadhav&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=suyashpjadhav&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=suyashpjadhav&theme=tokyo-night&hide_border=true&area=true" alt="Contribution graph"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suyashpjadhav/suyashpjadhav/output/github-contribution-grid-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/suyashpjadhav/suyashpjadhav/output/github-contribution-grid-snake.svg"/>
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/suyashpjadhav/suyashpjadhav/output/github-contribution-grid-snake.svg"/>
  </picture>
</p>

---

## How I Build

- **Async first:** long-running work goes behind queues, with retries and backoff
- **Measure it:** tests, evaluation harnesses and quality gates before I trust an output
- **Idempotent by design:** safe re-runs, hashes and manifests instead of repeated work
- **Validate everything:** schema-validated LLM output (Zod, Mongoose) over free-form text
- **Humans stay in control:** approval steps for agents, and deterministic code for anything that must be exact
- **AI-assisted, human-reviewed:** AI coding tools speed me up, and I review what ships

---

## Achievements & Leadership

- **Codeforces Specialist** (max rating 1499); **1500+** DSA and competitive programming problems solved
- Smart India Hackathon (SIH) internal-round finalist, BIT Mesra
- Qualified JEE Main and Advanced 2023; top 3% category rank in JEE Main on the first attempt
- **Senior Consultant, 180 Degrees Consulting, BIT Mesra:** organized the 2024 consulting cohort for 2000+ students from 15+ colleges
- **Events Lead, Leo Club, BIT Mesra:** led all events of Deepotsav 2025, increasing participants by 50% year over year

---

## Currently Working On

- AgriAid crop-disease research at the CS Department, BIT Mesra
- Backend and AI systems: event sourcing, job queues, agent workflows and evaluation harnesses
- Looking for **SDE / Backend / Full-Stack AI / Android** internship opportunities

---

## 📫 Let's Connect!

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suyashhj/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/suyashpjadhav)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:suyashjadhav1603@gmail.com)

**Thanks for visiting! Feel free to reach out if you want to collaborate or just say hi.**

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=110&section=footer" alt="Footer"/>
</p>
