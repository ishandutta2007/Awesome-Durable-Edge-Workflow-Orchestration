# Awesome-Durable-Edge-Workflow-Orchestration

## Top Durable Edge Workflow Orchestration Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Durable Execution Engines, Stateful Serverless & Edge Workflows, Deterministic Replay, Human-in-the-Loop AI Agents & Reliable Background Queues*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Durable Edge Workflow Orchestration**. These engines guarantee that multi-step business logic, AI agent loops, payment sagas, and webhook pipelines execute to completion across transient network failures, process crashes, cold starts, and multi-day `sleep()` timers—automatically persisting step checkpoints and replaying state deterministically without duplicate side effects.



**Examples** include Cloudflare Workflows, Temporal Cloud, Inngest, Trigger.dev, Restate, Hatchet, AWS Step Functions, Upstash Workflow, n8n, and Pipedream (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, code-first durable execution runtimes (Temporal, Restate, DBOS, Inngest, Trigger.dev, Hatchet), lightweight Postgres/SQLite-backed state machines, and visual low-code workflow orchestrators — ideal for distributed systems engineers, backend developers, AI agent builders, and serverless architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Step Functions](https://amazon.com)** | Serverless visual and JSON-defined state machine orchestrator coordinating AWS Lambda functions, ECS tasks, DynamoDB, and external HTTPS endpoints with built-in retries and error handling. | **$0.025 per 1,000 state transitions** (Standard); **$1.00 / 1M requests** + $0.00001667/GB-sec (Express) | **4,000 free state transitions/month** (Standard, forever); no free tier for Express | **~$2.7T+ Market Cap** (Amazon) / **~$184B ARR** (AWS) |
| **[Cloudflare Workflows](https://cloudflare.com)** | Durable execution engine built natively on Cloudflare Workers enabling multi-step, fault-tolerant serverless workflows that automatically retry steps, persist state, and sleep for days at the global edge. | **$5/month** (Workers Paid plan base) | **100,000 requests/day**, 3,000 steps/day, 10ms CPU/invocation, 1 GB-month storage (forever) | **~$110B–$125B Market Cap** / **~$2.73B TTM Revenue** |
| **[Temporal Cloud](https://temporal.io)** | Managed enterprise durable execution platform providing fault-tolerant workflow orchestration, multi-region high availability, cryptographic payload encryption, and SDKs in Go, TypeScript, Python, Java, .NET, and PHP. | **$0/month base** (Pay-as-you-go for actions & storage) | **$5/month in free usage credits** (~100,000 actions/month, forever); up to $150–$1,000 initial trial credits | **~$12.55B Valuation** / **$250M+ ARR** |
| **[n8n Cloud](https://n8n.io)** | Managed workflow automation platform blending visual node-based orchestration with custom JavaScript/Python code nodes, webhook triggers, and human-in-the-loop AI agent approvals. | **$20/month** (Starter, billed annually) or **$24/month** (monthly) for 2,500 executions | **14-day free trial** with **1,000 workflow executions**, 5 concurrent executions, 180s timeout (no permanent free cloud tier) | **~$5.2B Valuation** / **$100M+ ARR** |
| **[Inngest](https://inngest.com)** | Event-driven durable workflow and background job platform allowing developers to write reliable multi-step functions, fan-out pipelines, and concurrency controls directly inside existing serverless endpoints. | **$99/month** (Pro plan, includes 1M executions & 5M+ events) | **50,000 executions/month**, 500,000 events/month, 5 concurrent steps, 24h trace history (forever) | **~$100M–$250M Est. Valuation** ($34M raised, ~$2.5M+ ARR) |
| **[Pipedream](https://pipedream.com)** | Serverless integration and workflow automation platform designed for developers to connect thousands of APIs with event-driven Node.js/Python steps and durable state stores. | **$99/month** (Startup, billed annually) or **$150/month** (monthly) for 10,000 credits | **750 seconds/day test runtime**, daily credit limit, dev-only (forever) | **~$100M–$250M Est. Valuation** (Acquired by Workday; $20M raised) |
| **[Restate Cloud](https://restate.dev)** | Managed distributed durable execution platform combining stateful actors (Virtual Objects), RPC workflows, and saga compensation for low-latency serverless and microservice architectures. | **$75/month** (Starter plan, ~5M durable actions, 99.9% SLA) | **100,000 durable actions/month**, 1-day retention (forever) | **$32.3M Raised** (Series A) |
| **[Trigger.dev](https://trigger.dev)** | Developer-first open-source and managed cloud platform for building long-running background jobs, AI agent workflows, and scheduled tasks with zero timeout limits and real-time run tracing. | **$10/month** (Hobby, includes $10 credits) or **$50/month** (Pro) | **$5/month in usage credits**, 20 prod concurrent runs, 10 schedules, 1-day log retention (forever) | **$19.5M Raised** (~$2.7M Est. ARR) |
| **[Upstash Workflow](https://upstash.com)** | HTTP-based durable workflow orchestration service built for serverless and edge runtimes (Next.js, Cloudflare Workers, Vercel) supporting automatic step retries, parallel steps, and zero-cost sleeping. | **$1 per 100,000 steps** (Pay-as-you-go); **$180/month** (Fixed 1M/day) | **1,000 steps/day**, 50 GB/month bandwidth, 7-day max sleep, 10 concurrent steps (forever) | **$11.9M Raised** ($1M+ ARR) |
| **[Hatchet Cloud](https://hatchet.run)** | Distributed, fault-tolerant task queue and durable workflow engine engineered for high-throughput AI workloads, DAG orchestration, rate limiting, and fairness queues. | **$30 per 1M task runs** & **$5 per 1M events** (overage beyond free tier) | **1M task runs/month**, **1M events/month**, 10 GB/day active storage, 7-day retention (forever) | **$500K Raised** (~$440K Est. ARR) |



## Open-Source GitHub Projects



- **[Temporal (`temporalio/temporal`)](https://github.com)**  

  Flagship open-source durable execution platform originally created at Uber (Cadence) powering mission-critical microservices, payment sagas, and long-running workflows via deterministic event-sourced replay.



- **[Restate (`restatedev/restate`)](https://github.com)**  

  Modern, single-binary open-source durable execution engine written in Rust featuring an embedded Raft/rocksdb log, stateful Virtual Objects, and low-overhead serverless SDKs.



- **[Inngest (`inngest/inngest`)](https://github.com)**  

  Open-source event-driven durable execution engine and local dev server enabling step-by-step checkpointing, declarative retries, throttling, and `waitForEvent` human-in-the-loop pauses.



- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com)**  

  Open-source background jobs and durable workflow framework offering checkpoint-and-resume execution, subtask triggering, concurrency queues, and a rich observability dashboard.



- **[Hatchet (`hatchet-dev/hatchet`)](https://github.com)**  

  High-performance open-source distributed task queue and workflow orchestrator written in Go and backed by PostgreSQL for DAG execution, streaming responses, and AI agent pipelines.



- **[DBOS Transact (`dbos-inc/dbos-transact-py` & `dbos-transact-ts`)](https://github.com)**  

  Lightweight open-source durable execution library built directly on PostgreSQL—eliminating external orchestrator servers by storing workflow checkpoints inside standard ACID database transactions.



- **[Cadence (Uber)](https://github.com)**  

  Battle-tested open-source distributed, scalable, durable, and highly available orchestration engine designed to execute asynchronous long-running business logic at hyperscale.



- **[LittleHorse](https://github.com)**  

  High-performance open-source microservice and workflow orchestration engine built on Apache Kafka and RocksDB featuring visual DAG inspection, human tasks, and multi-language SDKs.



- **[Conductor (Netflix / Orkes Conductor OSS)](https://github.com)**  

  Enterprise-grade open-source distributed workflow orchestration engine originally developed at Netflix for coordinating microservices, human tasks, and dynamic forks/joins.



- **[Camunda Platform / Zeebe](https://github.com)**  

  Cloud-native, horizontally scalable open-source workflow and decision engine (`Zeebe`) powered by BPMN/DMN standards and Raft consensus for high-throughput stateful orchestration.



- **[Kestra](https://github.com)**  

  Declarative, event-driven open-source orchestration and scheduling platform using YAML workflows and a rich web UI to coordinate APIs, microservices, and data pipelines.



- **[Windmill](https://github.com)**  

  Ultra-fast open-source developer platform and workflow engine written in Rust turning Python, TypeScript, Go, Bash, and SQL scripts into durable DAG workflows and internal apps.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Fair-code/open-source self-hostable workflow automation tool combining 400+ integrations, webhook state persistence, and LangChain-powered AI agent workflows.



- **[Activepieces](https://github.com)**  

  Open-source, TypeScript-first no-code and developer workflow automation platform with modular pieces, webhook triggers, branching, and self-hosted Docker deployment.



- **[BullMQ](https://github.com)**  

  Fast, rock-solid open-source Node.js message queue and parent-child flow orchestrator backed by Redis/Valkey with exponential backoff retries, rate limiting, and delayed jobs.



- **[River (`riverqueue/river`)](https://github.com)**  

  Modern, high-performance open-source job queue and transactional workflow engine in Go backed by PostgreSQL—allowing jobs to be enqueued atomically within application DB transactions.



- **[Graphile Worker](https://github.com)**  

  High-performance open-source job queue for Node.js and PostgreSQL utilizing `SKIP LOCKED` and `LISTEN/NOTIFY` for low-latency transactional background tasks.



- **[Procrastinate](https://github.com)**  

  Open-source Python distributed task processing and workflow library backed purely by PostgreSQL with async support, retries, locks, and cron scheduling.



- **[LangGraph (LangChain)](https://github.com)**  

  Popular open-source framework for building stateful, cyclic, multi-actor AI agent workflows with built-in PostgreSQL/SQLite persistence checkpointers and human-in-the-loop interrupts.



- **[Dapr Workflows](https://github.com)**  

  CNCF graduated distributed application runtime providing built-in durable workflow authoring (`Dapr Workflow`) alongside state management, pub/sub, and mTLS service invocation.



### Additional Strong Open-Source Options



- **[Golem Cloud (`golemcloud/golem`)](https://github.com)** — Open-source durable computing platform built on WebAssembly that persists worker memory and execution state automatically across crashes.

- **[Absurd / Oban (`oban-bg/oban`)](https://github.com)** — Battle-tested open-source background job and multi-step workflow engine for Elixir backed by PostgreSQL with transactional guarantees.

- **[Celery](https://github.com)** — Classic open-source distributed task queue for Python supporting Canvas workflows (chains, groups, chords) over Redis or RabbitMQ.
