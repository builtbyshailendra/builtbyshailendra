# Shailendra Singh

**Forward deployed engineer** · AI evaluation · Platform reliability · Python · TypeScript · AWS · Kubernetes<br>
Certified Kubernetes Administrator (CKA) · Red Hat Certified System Administrator (RHCSA)

I build AI tools for operations teams. My favorite test starts with a customer who did everything right and still got the wrong result.

## Two experiments you can try without installing anything

| Question | Try it | Inspect the work |
| --- | --- | --- |
| Why did an assistant cite a £5 fare when the passenger owed £9? | [Change the travel date](https://builtbyshailendra.github.io/policy-replay/) | [Policy Replay](https://github.com/builtbyshailendra/policy-replay) compares two retrieval strategies on 24 synthetic cases. |
| Why did a retry create a second ticket after a database restore? | [Compare eight outcomes](https://builtbyshailendra.github.io/write-witness/lab.html) | [Write Witness](https://github.com/builtbyshailendra/write-witness) checks ticket identity across restores, mixed versions and simultaneous requests. |

For a live cluster experiment, [the rollback drill](https://github.com/builtbyshailendra/deploy-baseline/actions/runs/52896258868) kept one ticket and one creation event through 33 retries in a disposable Kubernetes cluster.

[![My desk: the lines of the Outage Museum and a receipt from an LLM server](https://raw.githubusercontent.com/builtbyshailendra/builtbyshailendra.github.io/main/desk.png)](https://builtbyshailendra.github.io/)

## ⭐ Featured projects

Six more browser demos are on my [interactive workbench](https://builtbyshailendra.github.io/).

<table>
<tr>
<td width="50%" valign="top">

### 🏛️ [outage-museum](https://github.com/builtbyshailendra/outage-museum)

Twelve real outages, from Facebook 2010 to RIPE NCC 2026, rebuilt with real servers and small enough to run on a laptop. **[Visit it](https://builtbyshailendra.github.io/outage-museum/)**

- Twelve safeguards tried on each. Four of them together stop all twelve
- The automatic undo stopped none by itself, and made one worse
- Get paged and repair one, or let an AI agent work the shift

<sub>Go · PostgreSQL · DNS · MCP</sub>

</td>
<td width="50%" valign="top">

### 📅 [renewal-desk](https://github.com/builtbyshailendra/renewal-desk)

A whole customer engagement, from discovery to handover. It finds the last day to stop a contract from renewing itself, and shows the sentence that proves it. Real public contracts, fictional customer. **[Try it](https://builtbyshailendra.github.io/renewal-desk/)**

- 195 contracts it had never seen: the renewal clause was in its top three all 64 times there was one
- When it was sure of a deadline, it was right only 10 times out of 15, so a person confirms every one

<sub>Python · FastAPI · PostgreSQL · React · Docker · Kubernetes</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎯 [200-but-wrong](https://github.com/builtbyshailendra/200-but-wrong)

A new prompt or model can answer every request with 200 OK and still be wrong. This releases it with a budget for wrong answers, and ends the release by itself. **[Try it](https://builtbyshailendra.github.io/200-but-wrong/)**

- 17,100 releases of real models: it shipped 0.1% of the bad ones, and sent back 0.3% of the good ones
- A quarter of the extra wrong answers that a planned A/B test costs
- The same rules in Go, JavaScript and Python, checked against each other

<sub>Go · sequential statistics · OpenAI API · Prometheus</sub>

</td>
<td width="50%" valign="top">

### 🧾 [receipt-please](https://github.com/builtbyshailendra/receipt-please)

An LLM server, written from scratch without any library. Every answer comes with a receipt: where the time went, who made you wait, and what would have changed that. **[Try it](https://builtbyshailendra.github.io/receipt-please/)**

- The blame was tested by taking the accused out: it missed 6 of 132 cases, the obvious way 76
- 120 tokens a second on 2 CPUs, where llama.cpp writes 135
- The same code runs a real model in your browser

<sub>Go · SIMD on x86 and ARM · WebAssembly · scheduling</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📦 [drop-test](https://github.com/builtbyshailendra/drop-test)

Does your Kubernetes rollout drop requests? This counts them, explains each one, writes the fix, and proves it on a copy. **[Try it](https://builtbyshailendra.github.io/drop-test/)**

- A deployment from a tutorial drops 271 of 1,055 requests. Change its settings, and watch a real rollout with exactly those
- 11 planted mistakes, and it named every one
- The blame is checked against the kernel's own records

<sub>Go · Kubernetes · GitHub Action</sub>

</td>
<td width="50%" valign="top">

### 🔏 [approve-once](https://github.com/builtbyshailendra/approve-once)

An exam for coding agents, made from a real bug of mine: in a test, six people approved a rollback at the same moment, and it ran six times. On the page, you're the reviewer: nine repairs pass the tests, and not all of them work. **[Try it](https://builtbyshailendra.github.io/approve-once/)**

- The grader sets up each race on purpose, so broken code is caught every time
- 21 checks on the grader itself: 4 correct designs that must pass, 17 wrong answers that must fail

<sub>Harbor · Python · PostgreSQL · FastAPI · Docker</sub>

</td>
</tr>
</table>

## More projects

#### 🤖 AI and agents

| Project | What it does |
|---|---|
| 🤖 [field-copilot](https://github.com/builtbyshailendra/field-copilot) | One AI copilot platform deployed for two fictional customers: an on-call copilot and a policy copilot for nurses. Releases go out as canaries that need a passing quality check |
| 🏥 [prior-auth-workbench](https://github.com/builtbyshailendra/prior-auth-workbench) | Prior-authorization intake for a fictional health plan: FHIR R4, X12 278, fax and CRM become one queue sorted by deadline. AI has to quote its source, and only people decide |
| 🛡️ [mcp-gate](https://github.com/builtbyshailendra/mcp-gate) | A policy gateway between AI agents and their tools (MCP), deny by default, 8–20 µs per decision. Differential fuzzing found 2 real bugs, both fixed |
| 🔌 [gateway-contract](https://github.com/builtbyshailendra/gateway-contract) | Runs four client libraries against "OpenAI-compatible" servers and shows which calls break. vLLM, Ollama, LiteLLM and llama.cpp only differ where a request should fail: Ollama kept 2,050 of a prompt's 300,030 tokens, and the client never hears about it |

#### ☁️ Cloud, infrastructure as code and cost

| Project | What it does |
|---|---|
| 🌊 [driftwatch](https://github.com/builtbyshailendra/driftwatch) | Terraform drift detection from plan JSON in Go, with Markdown and JSON reports, GitHub issue and Slack outputs, and a GitHub Action |
| 🧪 [iac-check-kit](https://github.com/builtbyshailendra/iac-check-kit) | A fair grader for Terraform: flags S3 buckets that can go public and SSH open to the internet, accepts every safe way of writing it, and says "can't tell" instead of guessing |
| 💸 [aws-cost-sentinel](https://github.com/builtbyshailendra/aws-cost-sentinel) | Finds AWS cost waste (idle, oversized and orphaned resources) with dollar estimates, from a Cost Explorer CSV or a read-only scan tested against moto |

#### ⚙️ Platform, reliability and agents

| Project | What it does |
|---|---|
| 🚀 [deploy-baseline](https://github.com/builtbyshailendra/deploy-baseline) | A full-stack app in Docker, Compose and Kubernetes with Prometheus and Grafana. CI deploys a release that crashes on startup, and it's rolled back with 331 calls and 0 failures |
| 🧯 [drill-operator](https://github.com/builtbyshailendra/drill-operator) | A Kubernetes operator that runs chaos drills safely: validated custom resource, crash-safe steps, puts back what it changed |
| 🔭 [otel-pipeline](https://github.com/builtbyshailendra/otel-pipeline) | OpenTelemetry end to end: a custom Collector that scrubs card numbers and tokens, and tail sampling that keeps every error trace |
| 🏷️ [span-budget](https://github.com/builtbyshailendra/span-budget) | Fails a build when a change puts IDs into span names or metric labels. Tried on OpenTelemetry's own packages: from 50 requests, the ASGI middleware alone makes 100 different span names, the FastAPI instrumentation 2 |
| 🔁 [durable-agent](https://github.com/builtbyshailendra/durable-agent) | An incident-remediation agent run that survives crashes and waits for a human's approval, on DBOS durable workflows |
| 🧩 [wasm-sandbox](https://github.com/builtbyshailendra/wasm-sandbox) | Runs untrusted WebAssembly plugins with no file, network or clock access by default, and hard limits on time and memory |

#### 🗃️ Distributed systems and data

| Project | What it does |
|---|---|
| 🗳️ [raft-kv](https://github.com/builtbyshailendra/raft-kv) | A replicated key-value store on etcd's Raft library: 470,326 operations across 1,250 fault-injected runs, all linearizable, and any failure replays from its seed |
| 🗄️ [lakehouse](https://github.com/builtbyshailendra/lakehouse) | Apache Iceberg tables with a PostgreSQL catalog, read by DuckDB: 30 random kills and six racing writers, and never a partial or doubled day |
| 📒 [event-ledger](https://github.com/builtbyshailendra/event-ledger) | Transfers with a transactional outbox and NATS JetStream: every event published once and applied once, even with processes killed mid-way |
| ⏱️ [minitsdb](https://github.com/builtbyshailendra/minitsdb) | A small Prometheus-style time-series database: compression, write-ahead log, compaction, and PromQL answers checked against Prometheus's own engine |
| 🐘 [sql-performance-lab](https://github.com/builtbyshailendra/sql-performance-lab) | PostgreSQL on 25 million rows: slow queries made fast with the right index or rewrite, and two production incidents reproduced |
| 🧳 [fde-data-migration-kit](https://github.com/builtbyshailendra/fde-data-migration-kit) | Onboards a customer's legacy CSV and Excel data: profile, map in one YAML file, validate, deduplicate, dry-run diff, load idempotently and reconcile |

#### 🖥️ Full-stack and automation

| Project | What it does |
|---|---|
| 🛠️ [serviceops-workbench](https://github.com/builtbyshailendra/serviceops-workbench) | Next.js + FastAPI + PostgreSQL. A service request goes from intake to a human-approved action, with an audit trail the database won't let anyone edit |
| 🖥️ [react-ops-console](https://github.com/builtbyshailendra/react-ops-console) | Incident console: Protobuf API contract, ConnectRPC on Node, React with live updates and safe concurrent edits |
| 📝 [local-first-notes](https://github.com/builtbyshailendra/local-first-notes) | Incident notes that work offline and merge everyone's edits without conflicts (Yjs CRDTs, own sync server) |
| 📄 [doc-intake-pipeline](https://github.com/builtbyshailendra/doc-intake-pipeline) | Emailed PDF invoices in, clean SQL rows and a one-page report out; flags duplicates, impossible dates and totals that don't add up |

#### 🔩 Engineering simulation (BTech, Electrical Engineering)

| Project | What it does |
|---|---|
| 🔩 [cad-to-fea](https://github.com/builtbyshailendra/cad-to-fea) | A bracket from CAD to stress: modelled in CadQuery and build123d, meshed with Gmsh, solved in CalculiX and FEniCSx, and checked against beam theory |
| ⚙️ [motor-control-three-ways](https://github.com/builtbyshailendra/motor-control-three-ways) | One motor speed controller designed in python-control, built as an op-amp circuit in ngspice and as a physical model in OpenModelica; all three agree within 0.002% |
| 🔥 [flame-to-flow](https://github.com/builtbyshailendra/flame-to-flow) | Methane flames in Cantera, then the hot exhaust through a duct in OpenFOAM, checked against published data and channel-flow theory |

## How I work

Every repo says what I built, what broke, and what I measured and how.
Customers are fictional, and data is synthetic or public.
I build with AI coding agents and hold the output to the bar of a teammate's pull request: tests, CI on every push, and numbers I can reproduce.

## Stack

- **AI evaluation:** Harbor tasks, hidden graders, self-tested verifiers, RAG and agent evaluation suites
- **AI in production:** releases of prompts and models with a budget for wrong answers, LLM serving and scheduling
- **Cloud:** AWS, Azure
- **Containers and delivery:** Docker, Kubernetes, Helm, Argo CD, Argo Rollouts, GitHub Actions
- **Infrastructure as code:** Terraform
- **Observability:** Prometheus, Grafana, OpenTelemetry
- **Languages:** Python, Go, TypeScript, SQL
- **Data:** PostgreSQL, DuckDB, Apache Iceberg, NATS JetStream
- **Healthcare data:** HL7 FHIR R4, X12 278

## Find me

Website: [builtbyshailendra.github.io](https://builtbyshailendra.github.io/)<br>
LinkedIn: [shailendra-singh-devops](https://www.linkedin.com/in/shailendra-singh-devops/)
