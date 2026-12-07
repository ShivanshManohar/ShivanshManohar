# Shivansh Manohar

**AI-Native Software Engineer · Full-Stack Systems, LLM Fine-Tuning & Production GenAI**  
B.Tech Computer Science & Engineering · VIT Vellore

I design and ship full-stack software systems where deterministic engineering meets practical AI—from concurrency-safe transaction backends and React/TypeScript interfaces to QLoRA fine-tuning, role-scoped RAG pipelines, and containerized cloud deployments.

- **Focus Areas:** Production AI Backends · Agentic Workflows & RAG · QLoRA/PEFT Fine-Tuning & Eval · Distributed Full-Stack Systems (`.NET 8`, `FastAPI`, `TypeScript`) · Docker, Kubernetes & AWS

---

## Selected Engineering Work

### [VaultBank](https://github.com/ShivanshManohar/VaultBank) · [Live Demo](https://vaultbank-sage.vercel.app/)
**AI-Powered Digital Banking & Personal Wealth Intelligence Platform**  
Engineered an end-to-end banking core and wealth simulation platform built on strict financial invariants rather than generic CRUD.
- **Correctness & Resilience:** Implemented decimal-exact quarterly compounding (`InterestCalculationEngine`), `Idempotency-Key` request deduplication, optimistic concurrency tokens (`ConcurrencyStamp` → HTTP `409`), virtual savings-goal earmarks that preserve ledger integrity, and `X-Correlation-Id` observability.
- **Role-Filtered Policy RAG (VAULT AI):** Built a read-only multi-turn Gemini assistant backed by a role-gated Policy RAG retriever (`VB-POL-*` vs. admin-only `VB-ADM-*`), prompt-injection guardrails, XSS-safe rendering, and deterministic offline fallback.
- **Cloud Readiness:** Packaged with non-root multi-stage Dockerfiles, `docker-compose`, Helm/Kubernetes manifests (`/health/live`, `/health/ready`), AWS VPC/EKS/private-RDS Terraform, and GitHub Actions CI.  
**Stack:** C# · ASP.NET Core 8 · EF Core · SQL Server / SQLite · React 18 · TypeScript · Gemini API · Docker · Helm · Terraform

---

### [CareLoop](https://github.com/ShivanshManohar/CareLoop) · [Live Demo](https://careloop-app-rust.vercel.app/)
**AI-Driven Clinical Appointment, Triage & Follow-Up Platform**  
Built a multi-specialty clinic workflow application combining concurrency-safe scheduling with structured clinical AI.
- **Concurrency & Reliability:** Prevented double-bookings via 5-minute slot-hold locks, composite unique DB constraints `(doctorId, slotStart)`, and atomic transactions returning clean HTTP `409` conflicts, paired with exponential-backoff notification retries and automated leave-conflict rebooking.
- **Clinical GenAI:** Integrated **Google Gemini 2.0 Flash** for structured pre-visit urgency triage briefs and token-by-token streamed post-visit patient summaries with resilient fallback.  
**Stack:** TypeScript · React · Node/Prisma · PostgreSQL · Google Gemini 2.0 Flash · Vercel

---

### [ChatTubeAI](https://github.com/ShivanshManohar/ChatTubeAI)
**Zero-Cost Video-to-Blog & Grounded Lecture Doubt-Solver (Built for IQ Classes, Lucknow)**  
Full-stack AI learning platform that converts educational YouTube lectures into structured study guides and citation-grounded Q&A.
- **Async Architecture:** Implemented a crash-resilient database job queue in PostgreSQL/SQLite (recovering orphaned `processing` jobs on restart) without external broker overhead.
- **Grounded CPU RAG:** Transcribes audio via Groq Whisper, synthesizes structured guides via Groq LLaMA, and runs local 384-dim `all-MiniLM-L6-v2` embeddings + FAISS similarity search for grounded doubt resolution.  
**Stack:** Python · FastAPI · Groq (Whisper & LLaMA) · Sentence Transformers · FAISS · PostgreSQL / SQLite

---

### [TicketMindAI](https://github.com/ShivanshManohar/TicketMindAI)
**QLoRA Fine-Tuning & Benchmark Evaluation for Structured Support Triage**  
Built a reproducible fine-tuning and evaluation pipeline comparing prompt engineering against parameter-efficient fine-tuning on unstructured customer support tickets.
- **Methodology & Result:** Fine-tuned a **3.2B-parameter LLM** using **QLoRA + Unsloth** (training `24.3M` / `0.75%` parameters across `2,697` ChatML tickets) and benchmarked against `540` held-out tickets with strict JSON schema validation.
- **Measured Impact:** Raised combined `Category + Subcategory + Priority` exact classification accuracy from **34.70% → 98.56%**.  
**Stack:** Python · PyTorch · QLoRA / LoRA (PEFT) · Unsloth · Hugging Face Transformers · Scikit-learn · JSON Schema

---

### [CogniCare AI](https://github.com/ShivanshManohar/CogniCareAI)
**Agentic RAG Platform for Elder Care & Longitudinal Monitoring**  
Multi-step conversational companion and caregiver intelligence backend tracking patient interactions, medication adherence, and behavioral risk patterns.
- **Memory & Orchestration:** Combines long-term semantic memory retrieval (FAISS) with LangGraph/LangChain state orchestration, mood/pattern extraction, and automated caregiver summary generation.  
**Stack:** Python · FastAPI · LangGraph · LangChain · Groq LLM · FAISS · PostgreSQL · SQLAlchemy

---

### Additional Systems & Foundations
- **[AidFlow / DRRATS](https://github.com/ShivanshManohar/aidflow-realtime)** — Full-stack Disaster Relief Resource Allocation & Tracking System with RBAC (`Admin`, `Volunteer`, `Victim`) and real-time inventory coordination (`TypeScript`).
- **[P2P File Share](https://github.com/ShivanshManohar/p2p-file-share)** — Direct browser-to-browser file transfer using **WebRTC DataChannels** (chunked streaming, zero central file storage) and WebSocket room signaling (`Node.js`, `Express`, `ws`).
- **[Voice-Enabled AI Assistant](https://github.com/ShivanshManohar/voice-enabled-ai-assistant)** — Local conversational voice pipeline integrating Speech-to-Text, LangChain conversational memory, live Open-Meteo API tool calls, gTTS, and **Ollama (Llama 3.2)**.
- **[Digital Certificate Blockchain](https://github.com/ShivanshManohar/DigitalCertificateBlockchain)** — Tamper-evident hash-linked certificate ledger in Python paired with a **Solidity** Ethereum identity registration smart contract.
- **[Face Detection (Haar Cascades)](https://github.com/ShivanshManohar/face-detection)** — Real-time Viola–Jones bounding-box face detection pipeline (`Python`, `OpenCV`).

---

## Technical Stack

| Domain | Technologies |
|---|---|
| **Languages** | Python · TypeScript · C# · SQL · Java · C++ · JavaScript |
| **AI / ML & LLM Systems** | PyTorch · Hugging Face Transformers · QLoRA / LoRA (PEFT) · Unsloth · LangGraph · LangChain · FAISS · Sentence Transformers · Google Gemini · Groq · Ollama · OpenCV |
| **Backend & Data** | ASP.NET Core 8 · Entity Framework Core · FastAPI · Node.js / Express · Prisma · SQLAlchemy · PostgreSQL · Microsoft SQL Server · SQLite · MongoDB |
| **Frontend** | React 18 · TypeScript · Tailwind CSS · Vite · WebRTC / WebSockets |
| **Cloud, DevOps & QA** | Docker (Multi-Stage) · Kubernetes & Helm · Terraform (AWS VPC, EKS, RDS) · GitHub Actions CI/CD · xUnit · Vercel |

---

## Leadership & Beyond Engineering

- **Vice Chairperson, VIT Music Club & Keyboardist, *Soulstice*:** Directed operations, live production, and cross-team logistics for a 300+ member student organization while performing and competing at national collegiate music festivals.

---

## Contact

- **GitHub:** [github.com/ShivanshManohar](https://github.com/ShivanshManohar)
- **LinkedIn:** [linkedin.com/in/shivanshmanohar](https://linkedin.com/in/shivanshmanohar)
- **Email:** shivanshmanohar95@gmail.com
- **Instagram:** [@callmechronicl](https://instagram.com/callmechronicl)
