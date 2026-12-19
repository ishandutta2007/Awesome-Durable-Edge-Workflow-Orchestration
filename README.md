# Awesome-Durable-Edge-Workflow-Orchestration

# Top Durable Edge Workflow Orchestration Ecosystem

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

- **[Cloudflare Workflows](https://cloudflare.com)**  
  Durable execution engine built natively on Cloudflare Workers enabling multi-step, fault-tolerant serverless workflows that automatically retry steps, persist state, and sleep for days at the global edge.

- **[Temporal Cloud](https://temporal.io)**  
  Managed enterprise durable execution platform providing fault-tolerant workflow orchestration, multi-region high availability, cryptographic payload encryption, and SDKs in Go, TypeScript, Python, Java, .NET, and PHP.

- **[Inngest](https://inngest.com)**  
  Event-driven durable workflow and background job platform allowing developers to write reliable multi-step functions, fan-out pipelines, and concurrency controls directly inside existing serverless endpoints.

- **[Trigger.dev](https://trigger.dev)**  
  Developer-first open-source and managed cloud platform for building long-running background jobs, AI agent workflows, and scheduled tasks with zero timeout limits and real-time run tracing.

- **[Restate Cloud](https://restate.dev)**  
  Managed distributed durable execution platform combining stateful actors (Virtual Objects), RPC workflows, and saga compensation for low-latency serverless and microservice architectures.

- **[Hatchet Cloud](https://hatchet.run)**  
  Distributed, fault-tolerant task queue and durable workflow engine engineered for high-throughput AI workloads, DAG orchestration, rate limiting, and fairness queues.

- **[AWS Step Functions](https://amazon.com)**  
  Serverless visual and JSON-defined state machine orchestrator coordinating AWS Lambda functions, ECS tasks, DynamoDB, and external HTTPS endpoints with built-in retries and error handling.

- **[Upstash Workflow](https://upstash.com)**  
  HTTP-based durable workflow orchestration service built for serverless and edge runtimes (Next.js, Cloudflare Workers, Vercel) supporting automatic step retries, parallel steps, and zero-cost sleeping.

- **[n8n Cloud](https://n8n.io)**  
  Managed workflow automation platform blending visual node-based orchestration with custom JavaScript/Python code nodes, webhook triggers, and human-in-the-loop AI agent approvals.

- **[Pipedream](https://pipedream.com)**  
  Serverless integration and workflow automation platform designed for developers to connect thousands of APIs with event-driven Node.js/Python steps and durable state stores.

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
