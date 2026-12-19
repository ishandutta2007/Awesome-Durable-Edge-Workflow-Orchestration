<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Durable Edge Workflow Orchestration Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Durable-Edge-Workflow-Orchestration/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Durable-Edge-Workflow-Orchestration/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Durable-Edge-Workflow-Orchestration?style=flat-square" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Durable Edge Workflow Orchestration

## 🚀 Top Durable Edge Workflow Orchestration Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Durable Execution Engines, Stateful Serverless & Edge Workflows, Deterministic Replay, Human-in-the-Loop AI Agents & Reliable Background Queues*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Durable Edge Workflow Orchestration**. These engines guarantee that multi-step business logic, AI agent loops, payment sagas, and webhook pipelines execute to completion across transient network failures, process crashes, cold starts, and multi-day `sleep()` timers—automatically persisting step checkpoints and replaying state deterministically without duplicate side effects.

**Examples** include Cloudflare Workflows, Temporal Cloud, Inngest, Trigger.dev, Restate, Hatchet, AWS Step Functions, Upstash Workflow, n8n, and Pipedream (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, code-first durable execution runtimes (Temporal, Restate, DBOS, Inngest, Trigger.dev, Hatchet, LangGraph), lightweight Postgres/SQLite-backed state machines, and visual low-code workflow orchestrators — ideal for distributed systems engineers, backend developers, AI agent builders, and serverless architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Workflow Orchestration & Durable Execution** market—spanning serverless state machines, distributed task queues, and AI agent orchestration—is estimated at **$12B–$18B+ annually** in 2026, growing rapidly (>20% CAGR) as enterprises adopt long-running AI agents and event-driven microservices. The sector is **moderately fragmented**: hyperscalers (AWS Step Functions, Cloudflare Workflows) and category leaders (Temporal, n8n) capture significant enterprise share, while specialized developer-first platforms (Inngest, Trigger.dev, Restate, Hatchet) thrive across edge, TypeScript, and AI-native niches rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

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

## 🔓 Open-Source GitHub Projects

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code workflow automation platform combining a visual node-based editor with custom JavaScript/Python code execution, 400+ integrations, and native AI agent orchestration.

- **[LangGraph (`langchain-ai/langgraph`)](https://github.com/langchain-ai/langgraph)** [![GitHub Stars](https://img.shields.io/github/stars/langchain-ai/langgraph?style=social&color=white)](https://github.com/langchain-ai/langgraph/stargazers)  
  Resilient, stateful orchestration framework for building cyclical, multi-actor AI agent workflows with built-in persistence, time-travel debugging, and human-in-the-loop checkpoints.

- **[Conductor (`conductor-oss/conductor`)](https://github.com/conductor-oss/conductor)** [![GitHub Stars](https://img.shields.io/github/stars/conductor-oss/conductor?style=social&color=white)](https://github.com/conductor-oss/conductor/stargazers)  
  Enterprise-grade open-source distributed workflow orchestration engine originally developed at Netflix for coordinating microservices, human tasks, and dynamic forks/joins.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Declarative, event-driven open-source orchestration and scheduling platform using YAML workflows and a rich web UI to coordinate APIs, microservices, and data pipelines.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  Open-source, TypeScript-based no-code/low-code workflow automation platform with an extensible piece ecosystem and AI-first automation flows.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Flagship open-source durable execution platform originally created at Uber (Cadence) powering mission-critical microservices, payment sagas, and long-running workflows via deterministic event-sourced replay.

- **[Prefect (`PrefectHQ/prefect`)](https://github.com/PrefectHQ/prefect)** [![GitHub Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Modern Python-native workflow orchestration engine for building, observing, and recovering resilient data and AI pipelines with dynamic DAGs and caching.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  Ultra-fast open-source developer platform and workflow engine written in Rust turning Python, TypeScript, Go, Bash, and SQL scripts into durable DAG workflows and internal apps.

- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com/triggerdotdev/trigger.dev)** [![GitHub Stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=social&color=white)](https://github.com/triggerdotdev/trigger.dev/stargazers)  
  Open-source background jobs and durable workflow framework offering checkpoint-and-resume execution, subtask triggering, concurrency queues, and a rich observability dashboard.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Cloud-native, asset-oriented orchestrator for data and ML pipelines featuring declarative dependencies, integrated lineage, and strong local testing ergonomics.

- **[Cadence (`cadence-workflow/cadence`)](https://github.com/cadence-workflow/cadence)** [![GitHub Stars](https://img.shields.io/github/stars/cadence-workflow/cadence?style=social&color=white)](https://github.com/cadence-workflow/cadence/stargazers)  
  Battle-tested open-source distributed, scalable, durable, and highly available orchestration engine created at Uber to execute asynchronous long-running business logic at hyperscale.

- **[Hatchet (`hatchet-dev/hatchet`)](https://github.com/hatchet-dev/hatchet)** [![GitHub Stars](https://img.shields.io/github/stars/hatchet-dev/hatchet?style=social&color=white)](https://github.com/hatchet-dev/hatchet/stargazers)  
  High-performance open-source distributed task queue and workflow orchestrator written in Go and backed by PostgreSQL for DAG execution, streaming responses, and AI agent pipelines.

- **[Inngest (`inngest/inngest`)](https://github.com/inngest/inngest)** [![GitHub Stars](https://img.shields.io/github/stars/inngest/inngest?style=social&color=white)](https://github.com/inngest/inngest/stargazers)  
  Open-source event-driven durable execution engine and local dev server enabling step-by-step checkpointing, declarative retries, throttling, and `waitForEvent` human-in-the-loop pauses.

- **[Restate (`restatedev/restate`)](https://github.com/restatedev/restate)** [![GitHub Stars](https://img.shields.io/github/stars/restatedev/restate?style=social&color=white)](https://github.com/restatedev/restate/stargazers)  
  Modern, single-binary open-source durable execution engine written in Rust featuring an embedded Raft/RocksDB log, stateful Virtual Objects, and low-overhead serverless SDKs.

- **[Camunda Platform / Zeebe (`camunda/camunda`)](https://github.com/camunda/camunda)** [![GitHub Stars](https://img.shields.io/github/stars/camunda/camunda?style=social&color=white)](https://github.com/camunda/camunda/stargazers)  
  Cloud-native, horizontally scalable open-source workflow and decision engine (`Zeebe`) powered by BPMN/DMN standards and Raft consensus for high-throughput stateful orchestration.

- **[DBOS Transact (`dbos-inc/dbos-transact-py`)](https://github.com/dbos-inc/dbos-transact-py)** [![GitHub Stars](https://img.shields.io/github/stars/dbos-inc/dbos-transact-py?style=social&color=white)](https://github.com/dbos-inc/dbos-transact-py/stargazers)  
  Lightweight open-source durable execution library built directly on PostgreSQL—eliminating external orchestrator servers by storing workflow checkpoints inside standard ACID database transactions.

- **[LittleHorse (`littlehorse-enterprises/littlehorse`)](https://github.com/littlehorse-enterprises/littlehorse)** [![GitHub Stars](https://img.shields.io/github/stars/littlehorse-enterprises/littlehorse?style=social&color=white)](https://github.com/littlehorse-enterprises/littlehorse/stargazers)  
  High-performance open-source microservice and workflow orchestration engine built on Apache Kafka and RocksDB featuring visual DAG inspection, human tasks, and multi-language SDKs.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Durable-Edge-Workflow-Orchestration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Durable-Edge-Workflow-Orchestration&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome Durable Edge Workflow Orchestration**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects via Pull Requests
- 📢 **Sharing** it with fellow distributed systems, serverless, and AI engineers

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)
