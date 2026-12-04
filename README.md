# Codegraph

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%E2%89%A520-brightgreen.svg)](.nvmrc)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6.svg)](tsconfig.json)
[![Status: Phase 1](https://img.shields.io/badge/status-Phase%201%20(pre--alpha)-orange.svg)](docs/ROADMAP.md)

**Codegraph is an AI engineering team for your codebase.** AI agents review pull requests,
respond to production incidents and migrate legacy code. They work from a knowledge graph of
your code, your running system and your team's history. Safety gates make sure no agent can
change anything until its work has been independently checked.

> [!NOTE]
> **Pre-alpha.** This repo contains the full architecture design and a typed, tested
> TypeScript foundation. You can run these today:
>
> - **CodeReview, end to end**, on built-in sample data: `pnpm demo`
> - **The Code Graph**: parse a TypeScript project with tree-sitter into Neo4j and query it
> - **The safety rules** that decide which agent may do what, as tested code
>
> Connectors (GitHub, Datadog…), model calls and durable execution are the next phases. See
> [Project status](#project-status) and the [Roadmap](#roadmap).

---

## Contents

- [The idea in one minute](#the-idea-in-one-minute)
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Using the real Code Graph (Neo4j)](#using-the-real-code-graph-neo4j)
- [Workflows](#workflows)
- [Project status](#project-status)
- [Project layout](#project-layout)
- [Commands](#commands)
- [Configuration](#configuration)
- [Tips](#tips)
- [Documentation map](#documentation-map)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

---

## The idea in one minute

Most AI coding tools only see the files in front of them. A senior engineer on your team knows
much more:

- **What the code is:** what calls what, what imports what
- **What it does in production:** latency and error rates, and which deploy changed them
- **Why it is that way:** the PR, design doc or postmortem behind it
- **Who knows about it:** owners, reviewers, who was paged last time

Codegraph builds that knowledge once per customer, as four linked graphs it calls the
**substrate**, and keeps it up to date. Every product runs on the same substrate, and each
product's work makes the substrate richer for the others:

| Product | Triggered by | What it does |
|---|---|---|
| **CodeReview** | a PR is opened | Five specialist agents review correctness, security, performance, architecture and tests. Only findings that survive an adversarial check are posted as inline comments. |
| **OnCall** | an alert fires | Diagnoses the incident, links it to the change that most likely caused it, proposes a mitigation (rollback, scale, restart, flag off) and writes the postmortem. |
| **Migrator** | a migration is requested | Ports a codebase (e.g. Java 8 → 17, Python 2 → 3) one module at a time, leaf modules first. Current behavior is locked with tests before any rewrite, and every rewrite is checked against replayed production inputs. |

The same machinery also powers smaller tasks: fix a bug, build a feature, suggest tests, find
edge cases, explain an incident and analyze a repo.

All of these are also offered through an **MCP server** (`engineer-mcp`). That lets an editor or
agent such as Claude Code, Cursor or a CI bot call tools like `review_pr` or `fix_bug`. The docs
call the MCP server **Product A**, the quick way in. The always-on per-customer substrate is
**Product B**.

---

## Quick start

You need **Node ≥ 20** and **pnpm**. Running `corepack enable` installs the pnpm version pinned
in `package.json`. You don't need a database, Docker or any API keys.

```bash
git clone https://github.com/Krishna-529/Codegraph.git
cd Codegraph
corepack enable
pnpm install
pnpm demo
```

You should see:

```
CodeReview demo — PR acme/payments#4471

Findings posted (survived the Critic gate): 3

  • payments/charge.go:42  [review] finding from Reviewer
  • payments/charge.go:42  [security] finding from SecAuditor
  • payments/charge.go:42  [architecture] finding from Architect

(Two low-confidence findings — perf, tests — were refuted and not posted.)
```

**What just happened:**

1. The CodeReview workflow asked the substrate for context about the PR. In the demo, a seeded
   in-memory substrate answers with a sample payments function, `chargeCustomer`, plus its
   callers, runtime metrics, past PRs and owner.
2. Five specialist agents reviewed the PR in parallel, one for each dimension.
3. The **Verifier** checked the work, then the **Critic** tried to refute each finding. In the
   demo the Critic drops anything with confidence below 0.7, so the `perf` and `tests` findings
   were rejected.
4. The **Executor**, the only role allowed to write, posted the three surviving findings.

The sample agents live in
[`src/runtime/in-memory-activities.ts`](src/runtime/in-memory-activities.ts). Edit them to
experiment.

Then run the same checks CI runs:

```bash
pnpm typecheck   # TypeScript, strict mode
pnpm check       # Biome lint + format
pnpm test        # Vitest (the Neo4j integration tests are opt-in, see below)
```

---

## How it works

### One task, end to end

Every task, whether a PR review, an incident or a migration, follows the same pattern:

```mermaid
flowchart LR
  T["Trigger<br/>webhook or MCP call"] --> W["Workflow"]
  W --> R["Retrieve context<br/>from the four graphs"]
  R --> S["Specialist agents<br/>in parallel, propose only"]
  S --> V{"Verifier<br/>tests, types, lint"}
  V -- fail --> X["Re-plan or<br/>escalate to a human"]
  V -- pass --> C{"Critic<br/>try to break it"}
  C -- refuted --> X
  C -- survives --> E["Executor<br/>the only role that writes"]
  E --> P{"Policy gate"}
  P -- allow --> O["PR comment, PR,<br/>ticket, rollback…"]
  P -- needs approval --> H["Human one-click<br/>approval"]
```

1. A **trigger** (a GitHub webhook, an alert or an MCP tool call) starts a **workflow** in
   [`src/workflows/`](src/workflows/).
2. The workflow **retrieves context**: one query across all four graphs, folded together with
   the team's learned preferences.
3. **Specialist agents** (Coder, Reviewer, Tester, Debugger, Architect, SecAuditor) do the work.
   They propose findings, diffs or hypotheses, but never write anything themselves.
4. The **Verifier** checks that the work holds up: tests pass, types check, claims are true.
5. The **Critic** tries to break it. A result survives only if it can't be refuted.
6. The **Executor** carries out the write, and every write goes through the **policy gate**.

### The substrate: four linked graphs

| Graph | Question it answers | Store |
|---|---|---|
| **Code Graph** | What is the code? Files, functions, classes, calls, imports | Neo4j |
| **Behavioral Graph** | What does it do at runtime? Latency, errors and throughput per deploy | TimescaleDB |
| **Decision Graph** | Why is it like this? PRs, issues, RFCs, postmortems, Slack threads, with embeddings for semantic search | Postgres + pgvector |
| **Team Graph** | Who owns it, reviews it, gets paged for it? | Postgres |

Every node across all four stores shares one ID format, so a PR in the Decision Graph can point
at a function in the Code Graph without a cross-database join:

```
<tenant>:<graph>:<kind>:<stableKey>
acme:code:function:payments/charge.go#chargeCustomer
```

The key is built from the file path and symbol name, not line numbers, so it stays stable when
code is reformatted. The types are in [`src/substrate/graphs.ts`](src/substrate/graphs.ts).

### Agent roles

| Role | Job | Can write? |
|---|---|---|
| **Planner** | Breaks the task down, picks specialists, sets budgets | No |
| **Coder · Reviewer · Tester · Debugger · Architect · SecAuditor** | Specialists. Each proposes work in its own area | No |
| **Verifier** | Runs tests, type checks and linters; checks claims | No |
| **Critic** | Adversarial. Assumes the work is wrong until it can't break it | No |
| **Executor** | Posts comments, opens PRs, files tickets, sends messages, runs cloud actions | **Yes, the only one** |

Each role has a fixed set of tools it may use, defined in
[`src/agents/roles.ts`](src/agents/roles.ts). Each tenant's policy can narrow that set further.

### The policy gate

Every tool call is classified by [`src/policy/policy-engine.ts`](src/policy/policy-engine.ts):

| Tool call | Decision |
|---|---|
| A tool the tenant has forbidden | **deny** |
| Read-only: `code.read`, `code.search`, `tests.run`, `tests.coverage`, `git.read`, `obs.read`, `tickets.read` | **allow** (still audited) |
| A write (`code.edit`, `git.write`, `tickets.write`, `comms.write`) from any role except Executor | **deny** |
| A write before **both** the Verifier and the Critic have passed | **deny** |
| An Executor write after both have passed | **allow** |
| `cloud.write` (rollback, scale, exec) after both have passed | **require human approval**, unless the tenant opted into full autonomy |
| Any tool it doesn't recognize | **deny** (fails closed) |

Every decision can be recorded in a per-tenant, append-only audit log
([`src/policy/audit-log.ts`](src/policy/audit-log.ts)).

### OnCall's autonomy ladder

Each tenant chooses how far OnCall may act on its own:

| Rung | Setting | What OnCall does |
|---|---|---|
| 1 | `draft_postmortem` | Diagnoses and writes a draft postmortem. Takes no action. |
| 2 | `propose_fix` | Posts a proposed mitigation to the on-call channel for a human to carry out. |
| 3 | `execute_with_approval` *(default)* | Asks for one-click approval, waits, then applies the mitigation. |
| 4 | `autonomous` | Applies the mitigation within agreed limits and notifies people afterwards. |

### Activities and fakes

Workflows contain only decision logic. Every side effect lives in
[`src/activities/index.ts`](src/activities/index.ts) as an **activity**: calling a model, running
tests, opening a PR, reading logs or rolling back a deploy. This is how durable workflow engines
such as Temporal work, and it means a workflow can be retried or replayed safely.

Each workflow takes an optional last argument that replaces any of its activities. The demo and
tests use it to run with no external systems
([ADR-0003](docs/adr/0003-activities-injection-seam.md)):

```ts
import { codeReviewWorkflow } from "./src/workflows/codereview.workflow";

const result = await codeReviewWorkflow(
  { prId: 1, repo: "acme/payments", tenantId: "acme", headSha: "abc123" },
  {
    retrieveContext: async (ref) => mySubstrate.queryContext(ref),
    runSpecialist: async () => [/* ReviewFinding[] */],
    verify: async () => ({ pass: true, evidence: {} }),
    critique: async ({ proposedWork }) => ({
      pass: true,
      survivingFindings: proposedWork as unknown[],
      refuted: [],
    }),
    gitPrComment: async (pr, comment) => console.log(pr, comment),
  },
);
```

### The tenancy wall

Each customer's graphs, preferences and sandboxes are physically isolated in their own stores
and keys. Nothing crosses into the shared layer except through the **anonymizer**
([`src/security/anonymizer.ts`](src/security/anonymizer.ts)), and it only ever moves abstract
patterns, never code or facts. Four conditions must all hold:

- the customer has opted in
- at least 5 different tenants support the pattern (k-anonymity)
- the extraction stays within a differential-privacy budget
- a human reviewer has approved it

See [ADR-0006](docs/adr/0006-physical-tenancy-wall.md) and
[docs/architecture/12-anonymizer.md](docs/architecture/12-anonymizer.md).

### The seven layers

The design docs organize the system into seven layers plus three cross-cutting concerns. This
table maps each layer to its doc and its code:

| Layer | Responsibility | Design doc | Code |
|---|---|---|---|
| **L1** Ingestion / MCP | Connectors to GitHub, GitLab, Datadog, Sentry, Linear, Slack, AWS | [01](docs/architecture/01-ingestion-mcp.md) | Phase 1–2 |
| **L2** Indexing & CDC | Turn code changes and events into graph updates | [02](docs/architecture/02-indexing-cdc.md) | [`src/indexer/`](src/indexer/), [`src/cli/`](src/cli/) |
| **L3** Reasoning substrate | The four graphs | [03](docs/architecture/03-reasoning-substrate.md) | [`src/substrate/`](src/substrate/) |
| **L4** Execution sandbox | Short-lived microVMs where agents run code | [04](docs/architecture/04-execution-sandbox.md) | [`src/sandbox/`](src/sandbox/) |
| **L5** Tool layer | Typed tools plus the policy gate | [05](docs/architecture/05-tool-layer.md) | [`src/activities/`](src/activities/), [`src/policy/`](src/policy/) |
| **L6** Agent orchestration | Roles and durable workflows | [06](docs/architecture/06-agent-orchestration.md) | [`src/agents/`](src/agents/), [`src/workflows/`](src/workflows/) |
| **L7** Product surfaces | CodeReview, OnCall, Migrator, the MCP server | [07](docs/architecture/07-product-surfaces.md) | [`src/mcp/`](src/mcp/), [`src/demo/`](src/demo/) |
| Learning *(cross-cutting)* | How the system improves (modes M1–M4, below) | [08](docs/architecture/08-learning-architecture.md), [11](docs/architecture/11-retrieval-orchestrator.md) | [`src/substrate/retrieval.ts`](src/substrate/retrieval.ts), [`preferences.ts`](src/substrate/preferences.ts) |
| Tenancy & security *(cross-cutting)* | Isolation, keys, audit, the anonymizer | [09](docs/architecture/09-tenancy-security.md), [12](docs/architecture/12-anonymizer.md) | [`src/security/`](src/security/) |
| Data model *(cross-cutting)* | Concrete store schemas | [10](docs/architecture/10-data-model.md) | [`infra/init/`](infra/init/) |

The learning modes are:

- **M1, substrate growth:** knowledge accumulates in the graphs
- **M2, in-context retrieval:** pack the right slice of the graphs into the model's context
- **M3, preference learning:** learn each team's rules from accepted and rejected suggestions
- **M4, fine-tuning:** used rarely, e.g. a dedicated migration model

---

## Using the real Code Graph (Neo4j)

This path needs **Docker**. It indexes real TypeScript into Neo4j and queries it with the same
`SubstrateClient` interface the workflows use.

```bash
cp .env.example .env            # local connection strings (the defaults work as-is)
pnpm db:up                      # start Neo4j, TimescaleDB and Postgres/pgvector
pnpm index src                  # parse ./src into the Neo4j Code Graph
pnpm graph codeReviewWorkflow   # show a symbol and its neighbors
```

**`pnpm index [dir]`** (default `src`) walks every `.ts`/`.tsx` file, skipping `.d.ts`,
`node_modules`, `dist` and `coverage`. It extracts:

- **nodes:** files, functions, classes, class methods (as `Class.method`) and arrow functions
  assigned to constants
- **`CALLS` edges:** from each function to the functions it calls
- **`IMPORTS` edges:** between files, for relative imports

Writes are idempotent `MERGE`s, so re-running is safe. The command prints how many files,
symbols and edges it wrote. Calls are matched by name: a match in the same file wins, otherwise
the name must be unique in the repo. Calls into external packages, or to names that appear more
than once, are counted as *unresolved* rather than guessed.

**`pnpm graph [symbol]`** (default `extractFromSource`) accepts:

- a bare name, e.g. `verify`
- a method name, e.g. `indexFiles` (this finds `Neo4jCodeGraphWriter.indexFiles`)
- a full NodeId

**Explore it in the browser.** Open <http://localhost:7474> and log in as `neo4j` with password
`codegraph-dev-neo4j`, then run:

```cypher
MATCH (a:Code)-[:CALLS]->(b:Code) RETURN a, b LIMIT 50
```

**Load the sample payments data (optional).** This seeds the `chargeCustomer` example the docs
use throughout:

```bash
# bash / zsh
docker compose exec -T neo4j cypher-shell -u neo4j -p codegraph-dev-neo4j < infra/init/neo4j/code.cypher
```

```powershell
# PowerShell
Get-Content infra/init/neo4j/code.cypher | docker compose exec -T neo4j cypher-shell -u neo4j -p codegraph-dev-neo4j
```

```
$ pnpm graph chargeCustomer
Code Graph context for "chargeCustomer" (tenant: acme)

Nodes (3):
  • [function] chargeCustomer  (payments/charge.go)
  • [function] validateCard  (payments/charge.go)
  • [function] placeOrder  (checkout/order.go)

Edges (2):
  • chargeCustomer --calls--> validateCard
  • placeOrder --calls--> chargeCustomer
```

The two Postgres-based stores create their schema and sample data from
[`infra/init/`](infra/init/) the first time they start.

**Run the Neo4j integration tests.** They use a separate tenant, `codegraph-itest`, so they
never touch data you've indexed:

```bash
CODEGRAPH_TEST_NEO4J=1 pnpm test            # bash / zsh
$env:CODEGRAPH_TEST_NEO4J=1; pnpm test      # PowerShell
```

**Shut down** with `pnpm db:down`. This **also deletes the data volumes**. To stop the
containers but keep your graph, use `docker compose stop`.

---

## Workflows

There are nine workflows, one per task type, all in [`src/workflows/`](src/workflows/). Each one
has a step-by-step design doc in [`docs/workflows/`](docs/workflows/).

| Workflow | MCP tool | What it does | Output |
|---|---|---|---|
| [`codeReviewWorkflow`](src/workflows/codereview.workflow.ts) | `review_pr` | Five specialists review the PR; the Critic filters; the Executor posts survivors as inline comments. Reviewer feedback is fed into the team's preferences. | PR comments |
| [`onCallWorkflow`](src/workflows/oncall.workflow.ts) | — (alert webhook) | Reads logs and metrics, diagnoses, proposes a mitigation, then climbs the autonomy ladder | Mitigation + postmortem |
| [`migratorWorkflow`](src/workflows/migrator.workflow.ts) | `migrate` | Plans modules leaf-first. For each module: characterization tests, rewrite, shadow-diff, PR. Escalates a module to a human after 3 failed attempts while the rest continue. | One PR per module |
| [`bugFixWorkflow`](src/workflows/bugfix.workflow.ts) | `fix_bug` | Reproduces the bug with a failing test first, then fixes it and keeps the test as a regression test | PR |
| [`featureBuildWorkflow`](src/workflows/featurebuild.workflow.ts) | `add_feature` | Architect breaks the spec down; Coder implements; Tester adds tests | PR (a human merges) |
| [`testGenWorkflow`](src/workflows/testgen.workflow.ts) | `suggest_tests` | Proposes tests for coverage gaps in a path | PR |
| [`findEdgeCasesWorkflow`](src/workflows/findedgecases.workflow.ts) | `find_edge_cases` | Runs the Critic on its own to list risky inputs | List of edge cases (read-only) |
| [`explainIncidentWorkflow`](src/workflows/explainincident.workflow.ts) | `explain_incident` | Reconstructs the timeline, suspect change and related discussion | Explanation (read-only) |
| [`analyzeRepoWorkflow`](src/workflows/analyzerepo.workflow.ts) | `analyze_repo` | Summarizes services, hotspots, owners and risk areas | Summary (read-only) |

[`src/mcp/engineer-mcp.ts`](src/mcp/engineer-mcp.ts) maps each MCP tool to its workflow. Because
real engineering tasks can run for hours, each tool returns a `taskId` straight away. Hosts can
then poll with `get_task` or stream progress.

---

## Project status

| Area | Status |
|---|---|
| Executor-only write rule ([`roles.ts`](src/agents/roles.ts)) | ✅ Implemented and tested |
| Policy gate ([`policy-engine.ts`](src/policy/policy-engine.ts)) | ✅ Implemented and tested |
| Audit log ([`audit-log.ts`](src/policy/audit-log.ts)) | ✅ In-memory implementation |
| TypeScript indexer with tree-sitter ([`extract.ts`](src/indexer/extract.ts)) | ✅ Implemented and tested |
| Neo4j Code Graph writer and client | ✅ Implemented, with integration tests |
| In-memory substrate with sample data | ✅ Used by the demo and tests |
| CodeReview workflow | ✅ Runs end to end on sample data (`pnpm demo`) |
| OnCall autonomy ladder | ✅ All four rungs tested on sample data |
| Migrator module ordering | ✅ Tested |
| Other workflows | 🧩 Flow defined and typed |
| Behavioral, Decision and Team graph schemas | ✅ In [`infra/init/`](infra/init/); querying from code is Phase 2 |
| Retrieval orchestrator, preference layer, sandbox, MCP transport | 🧩 Interfaces defined |
| Anonymizer | ✅ Opt-in, k-anonymity and human-approval checks; 🧩 pattern extraction |
| GitHub / Datadog / Slack connectors, model calls, Temporal | 🗓️ Phases 1–3 (see [Roadmap](#roadmap)) |

✅ implemented · 🧩 typed interface, implementation planned · 🗓️ scheduled

---

## Project layout

```
src/
├── workflows/     nine workflows, one per task type
├── activities/    every side effect a workflow can perform
├── agents/        agent roles and the write rule
├── policy/        policy gate + audit log
├── substrate/     graph types, in-memory sample substrate, retrieval & preference interfaces
│   └── stores/    Neo4j-backed Code Graph client
├── indexer/       tree-sitter extractor + Neo4j writer
├── cli/           `pnpm index` and `pnpm graph`
├── runtime/       sample activities used by the demo and tests
├── demo/          `pnpm demo`
├── mcp/           engineer-mcp server (Product A)
├── sandbox/       microVM sandbox interface
└── security/      the anonymizer
tests/             Vitest suites
infra/init/        schemas + sample data for Neo4j, TimescaleDB and pgvector
docs/
├── architecture/  one design doc per layer (00–12)
├── workflows/     step-by-step flow for each task, including failure handling
├── adr/           architecture decision records
├── diagrams/      Mermaid source for shared diagrams
└── ROADMAP.md · RISKS.md · GLOSSARY.md
```

---

## Commands

| Command | What it does |
|---|---|
| `pnpm demo` | Run CodeReview end to end on sample data |
| `pnpm test` | Run all tests once (`pnpm test:watch` to re-run on save) |
| `pnpm typecheck` | Type-check with `tsc --noEmit` (strict mode) |
| `pnpm check` | Biome lint + format check |
| `pnpm lint:fix` | Apply Biome lint and format fixes |
| `pnpm format` | Format only |
| `pnpm db:up` | Start Neo4j, TimescaleDB and Postgres/pgvector in Docker |
| `pnpm db:down` | Stop them **and delete their data** |
| `pnpm index [dir]` | Index a TypeScript folder into Neo4j (default `src`) |
| `pnpm graph [symbol]` | Show a symbol's neighborhood in the Code Graph (default `extractFromSource`) |

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs install → `typecheck` →
`check` → `test` → `demo` on every push to `main` and on every pull request.

---

## Configuration

Copy `.env.example` to `.env`. The `pnpm index` and `pnpm graph` commands load `.env`
automatically, and Docker Compose reads it too. Every default matches the local Docker setup,
so most people won't need to change anything.

| Variable | Default | Used for |
|---|---|---|
| `NEO4J_URI` | `bolt://localhost:7687` | Connecting to Neo4j |
| `NEO4J_USER` | `neo4j` | Neo4j user |
| `NEO4J_PASSWORD` | `codegraph-dev-neo4j` | Neo4j password |
| `NEO4J_AUTH` | `neo4j/codegraph-dev-neo4j` | Initial Neo4j password set by Docker Compose |
| `CODEGRAPH_TENANT` | `acme` | Tenant prefix for every node written or queried |
| `TIMESCALE_URL` | `postgres://…@localhost:5433/codegraph_behavior` | Behavioral Graph store |
| `PGVECTOR_URL` | `postgres://…@localhost:5432/codegraph_decision` | Decision + Team Graph store |
| `CODEGRAPH_TEST_NEO4J` | *(unset)* | Set to `1` to run the Neo4j integration tests |

**Ports used by `pnpm db:up`:** 7474 (Neo4j browser), 7687 (Neo4j Bolt), 5433 (TimescaleDB),
5432 (Postgres/pgvector).

---

## Tips

- **Neo4j takes about 30 seconds to start.** If `pnpm index` can't connect, wait until
  `docker compose ps` shows the `neo4j` container as healthy.
- **Port 5432 is already in use?** You probably have a local Postgres running. Stop it, or
  change the host port in `docker-compose.yml` and update `PGVECTOR_URL` to match.
- **Changing the Neo4j password.** Neo4j only applies `NEO4J_AUTH` the first time it creates
  its data volume. Run `pnpm db:down` and then `pnpm db:up` to apply a new one.
- **`pnpm graph` finds nothing?** Run `pnpm index` first, and make sure `CODEGRAPH_TENANT` is
  the same tenant you indexed with.

---

## Documentation map

| If you want to… | Read |
|---|---|
| Understand the overall design | [`ARCHITECTURE.md`](ARCHITECTURE.md), then [`docs/architecture/00-overview.md`](docs/architecture/00-overview.md) |
| Follow one task step by step | [`docs/workflows/`](docs/workflows/), starting with [`codereview-e2e.md`](docs/workflows/codereview-e2e.md) |
| Know why a decision was made | [`docs/adr/`](docs/adr/) |
| Look up a term | [`docs/GLOSSARY.md`](docs/GLOSSARY.md) |
| See open questions and how they're handled | [`docs/RISKS.md`](docs/RISKS.md) |
| See what's coming next | [`docs/ROADMAP.md`](docs/ROADMAP.md) |
| Set up the dev loop and learn the conventions | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

---

## Roadmap

| Phase | Goal | Status |
|---|---|---|
| **0 · Foundation** | Typed skeleton, safety logic, CodeReview on sample data, local stores | ✅ Done |
| **1 · Code Graph + CodeReview on a real repo** | tree-sitter → Neo4j ✅ · Neo4j client ✅ · GitHub connector · incremental re-indexing · Temporal · model calls · PR webhook | 🚧 In progress |
| **2 · Behavioral Graph + OnCall** | Datadog/Sentry connectors, runtime metrics tied to deploys, incident ↔ PR correlation | Planned |
| **3 · Sandbox + Migrator** | Firecracker/gVisor sandbox, shadow-diff harness, long-running migrations | Planned |
| **4 · Platform** | Shared pattern library through the anonymizer; TestGen, Refactor and Docs; in-VPC deployment | Planned |

Details and exit criteria for each phase are in [`docs/ROADMAP.md`](docs/ROADMAP.md).

---

## Contributing

A change is done when all four checks pass. CI runs the same four:

```bash
pnpm typecheck && pnpm check && pnpm test && pnpm demo
```

Every PR must keep three rules:

1. **Only the Executor writes**, and only after both the Verifier and the Critic pass. Never give
   another role `canWrite: true`
   ([ADR-0005](docs/adr/0005-executor-only-write-gate.md)).
2. **Per-tenant data crosses the tenancy wall only through the anonymizer**
   ([ADR-0006](docs/adr/0006-physical-tenancy-wall.md)).
3. **Workflows reach side effects only through injected activities**
   ([ADR-0003](docs/adr/0003-activities-injection-seam.md)).

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for conventions and where things live.

---

## Security

Please report vulnerabilities privately through GitHub's **Security → Report a vulnerability**,
not in public issues. See [`SECURITY.md`](SECURITY.md).

The passwords in `.env.example`, `docker-compose.yml` and `infra/init/` (such as
`codegraph-dev-neo4j`) are local development defaults bound to `localhost`. Real deployments get
their credentials from a KMS-backed secret store, as described in
[docs/architecture/09-tenancy-security.md](docs/architecture/09-tenancy-security.md).

---

## License

[MIT](LICENSE) © 2026 Kurakula Balaji
