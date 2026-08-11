# Docker AI Governance — Hardened by Default

Software supply-chain attacks and ungoverned AI agents are two of the fastest-growing
risks in modern delivery. This lab shows how Docker's platform answers both — turning a
convenient-but-vulnerable community image into a **signed, policy-gated, hardened**
workload, and then letting an **AI agent** work on it *inside guardrails it can't escape*.

## The application: a product catalog service

The workload you'll harden is [`catalog-service-node`](https://github.com/dockersamples/catalog-service-node) —
a realistic microservice with the kind of dependency surface that makes supply-chain and
AI governance actually matter. A React client talks to a Node.js/Express API, which persists
products in **PostgreSQL**, stores product images in an **S3 bucket** (LocalStack in dev),
publishes product-update events to **Kafka**, and reads stock levels from an **external
inventory API** (mocked with WireMock in dev).

```mermaid no-run-button
flowchart LR
    client["React client"] -->|REST| api

    subgraph svc["catalog-service (Node.js · Express)"]
        api["Catalog API"]
    end

    api -->|products| db[("PostgreSQL")]
    api -->|product images| s3[("S3 bucket<br/>LocalStack in dev")]
    api -->|publish product events| kafka{{"Kafka"}}
    api -->|stock levels| inv["Inventory API<br/>WireMock in dev"]

    pgadmin["pgAdmin"] -.->|inspect| db
    kafbat["kafbat UI"] -.->|monitor| kafka
```

Every one of those boxes ships as a container image — which is exactly why the base image you
choose, the CVEs it carries, and the tools an AI agent is allowed to touch all matter. Over the
next four modules you'll take this service from convenient-but-vulnerable to signed, scanned,
and governed.

You'll drive the real `catalog-service-node` sample through four moves:

| Module | Tool | The move |
|---|---|---|
| **1 · Hardened Images** | Docker Hardened Images (DHI) | Swap a Debian base full of CVEs for a distroless, non-root base |
| **2 · Scout & Policy** | Docker Scout | Scan, compare, attest, and gate on policy in CI |
| **3 · Sandboxes** | Docker Sandbox (`sbx`) | Run the agent with default-deny network + dropped capabilities |
| **3 · AI Governance** | MCP Gateway | Allow/deny/approve every tool the agent calls — and audit it |

**Runtime:** ~35 minutes · **Audience:** developer leads, DevOps admins.

## Your org name

Everywhere you see `$$org$$` — image names, registries, CI logs — it stands in for your
Docker organization. The default is **`$$org$$`**. You can change it here and it updates
throughout the instructions:

:variabledefinition[org]{prompt="Your Docker org (e.g. acme)"}

## How this works

There are two terminals in the right-hand panel:

- **Terminal** — a normal shell. The **Run** buttons below each command type it in and
  execute it.
- **Agent** — an AI agent REPL you'll open in Module 3.

Every command is a deterministic simulation — same input, same output, no network — so the
lab behaves identically for everyone. Try one now:

```bash terminal-id=host
help
```

There's also a **CI** tab (you'll trigger a pipeline in Module 2) and a **Settings** panel
with a toggle you'll use to fix a failing build.

> Stuck or want to start over? Run `demo reset` at any time to reset all lab state.

When you're ready, open **1 · Docker Hardened Images**.
