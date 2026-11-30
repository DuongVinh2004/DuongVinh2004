### Duong Vinh

Software engineer working on **AI systems that cite their sources** and the platforms around them.

I build retrieval-augmented and agentic applications end to end — from the web client to the API, the database and the evaluation harness. My rule of thumb: the model proposes, deterministic code decides. Anything with side effects goes through authorization, preview, confirmation and an audit trail.

#### Selected work

- **[Campus 24/7](https://github.com/DuongVinh2004/Campus)** — Source-grounded academic assistant and campus-services platform built on public university information. RAG with citations, LangGraph agent, academic requests, timetable, room booking. <sub>Python · FastAPI · LangGraph · Next.js · pgvector</sub>
- **[VinOps](https://github.com/DuongVinh2004/VinOps)** — Common Data Environment for infrastructure projects: openBIM (IFC 4.3, BCF 3.0) viewer, remote digital signatures with PAdES-LTA, GIS/UAV surveying, offline field sync. <sub>TypeScript · NestJS · React · Three.js · PostgreSQL</sub>
- **[RevPilot AI](https://github.com/DuongVinh2004/RevPilot-AI)** — Revenue-operations platform: anomaly detection, multi-agent root-cause investigation, and actions that execute only after signed human approval. <sub>Python · FastAPI · Temporal · TypeScript</sub>
- **[AI Interview Practice](https://github.com/DuongVinh2004/ai-interview-practice)** — Interview simulator with real-time voice, sandboxed live coding, system-design whiteboard and evidence-checked AI feedback. <sub>TypeScript · NestJS · React · Redis · Terraform</sub>
- **[RAG Stack](https://github.com/DuongVinh2004/rag-stack-monorepo)** — Knowledge-base and support-copilot backend with KB-scoped access, async ingestion, hybrid retrieval and evals. <sub>NestJS · FastAPI · pgvector · BullMQ</sub>
- **[RestaurantPOS](https://github.com/DuongVinh2004/RestaurantPOS)** — Reservations, dine-in POS, checkout, cashier shifts and inventory, shipped through SQL-first release gates. [Demo](https://restaurantpos-xi.vercel.app). <sub>Laravel · MySQL · React · Next.js</sub>

Also: [AppTrainTicket](https://github.com/DuongVinh2004/App-Ticket-Train) (Android + Django REST train booking) · [ProShop Cloud Capstone](https://github.com/DuongVinh2004/proshop-cloud-capstone) (MERN on Docker with Prometheus/Grafana observability)

#### How I work

- **Grounded or silent.** Assistants answer from approved sources, show citations, and refuse when evidence is missing.
- **Contracts first.** OpenAPI and JSON Schema describe the system; tests keep code and description aligned.
- **Evidence over claims.** Evaluation sets and regression gates in CI back every quality statement.

#### Tools

Python, TypeScript, Java, PHP · FastAPI, NestJS, Laravel, Django · Next.js, React, Android · PostgreSQL + pgvector, MySQL, MongoDB, Redis · LangGraph · Docker, GitHub Actions, Terraform, AWS
