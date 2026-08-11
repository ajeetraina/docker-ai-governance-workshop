# Docker AI Governance — Hardened by Default

Software supply-chain attacks and ungoverned AI agents are two of the fastest-growing
risks in modern delivery. This lab shows how Docker's platform answers both — turning a
convenient-but-vulnerable community image into a **signed, policy-gated, hardened**
workload, and then letting an **AI agent** work on it *inside guardrails it can't escape*.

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
