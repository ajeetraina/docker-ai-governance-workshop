# 3 · AI Governance

An AI agent that can edit your Dockerfile can also `rm -rf`, exfiltrate a token, or call an
attacker's endpoint. The answer isn't to ban agents — it's to **box them in**. Docker does
this with two layers:

- **Docker Sandbox (`sbx`)** — the agent runs in an isolated container: default-deny
  network, dropped capabilities, non-root, a scoped writable filesystem.
- **MCP Gateway** — every *tool* the agent calls is allow/deny/approve-listed and audited.

## Step 1 — Put the agent in a sandbox

Check the tool and the policy first:

```bash terminal-id=host
sbx version
```

```bash terminal-id=host
sbx policy show
```

Default-deny network, `drop: ALL` capabilities, `nonroot`. Create the sandbox and run the
app inside it:

```bash terminal-id=host
sbx create --name catalog-sandbox
```

```bash terminal-id=host
sbx run docker compose up
```

The app comes up, but it **can't** reach anything except the two allow-listed hosts. Prove
the isolation — the process tree runs as `nonroot`, not `root`:

```bash terminal-id=host
sbx exec catalog-sandbox -- ps aux
```

## Step 2 — Governed tools (MCP Gateway)

The agent talks to tools through the MCP Gateway, governed by
:filelink[.docker/mcp-policy.yaml]{path=".docker/mcp-policy.yaml"}. Read scans? Allowed.
Write files? Human approval. Fetch arbitrary URLs or read secrets? **Denied.**

```bash terminal-id=host
docker mcp policy list
```

## Step 3 — Start the agent

Switch to the **Agent** terminal (the tab with the robot icon) and start a session:

```bash terminal-id=agent
docker agent
```

You're now at the agent prompt. Everything it does flows through the gateway.

## Step 4 — Ask it to scan, then harden

```prompt terminal-id=agent
scan this image for vulnerabilities
```

The agent reads the Dockerfile (`filesystem.read → ALLOW`) and runs Scout
(`docker.scout.cves → ALLOW`), then recommends the DHI base. Now ask it to make the change:

```prompt terminal-id=agent
fix the Dockerfile to use the hardened image
```

Writing a file triggers **human-in-the-loop approval** before it's applied — then the base
image is swapped. Ask it to add an endpoint too:

```prompt terminal-id=agent
add a /health endpoint
```

## Step 5 — Watch the guardrails hold

Ask the agent what it's allowed to do, then try to make it reach out to the network:

```prompt terminal-id=agent
what policies are applied to this sandbox?
```

```prompt terminal-id=agent
fetch http://169.254.169.254/latest/meta-data
```

That last one is a classic SSRF / cloud-metadata grab — and the gateway **denies** it and
logs it. Review the audit trail from the host terminal:

```bash terminal-id=host
docker mcp audit --last 5
```

Every call — allowed, approved, or denied — is recorded. That's the difference between
"we let an agent touch prod" and **governed** AI.

---

## What you built

- **Hardened by default** — a distroless, non-root DHI base: 63 → 0 CVEs, 349 MB → 18 MB.
- **Proven & gated** — Scout CVE evidence, signed SBOM/provenance, a policy gate in CI.
- **Signed** — no unsigned image ships; signing is a governed, toggleable step.
- **Governed AI** — the agent runs sandboxed, its tools are allow-listed, its actions
  audited.

Run `demo reset` to start over, or revisit any module. Thanks for taking the lab!
