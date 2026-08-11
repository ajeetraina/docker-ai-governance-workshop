# 2 · Scout & Policy

Hardening only counts if you can **prove** it and **enforce** it. Docker Scout gives you
the evidence (CVEs, SBOM, provenance) and the gate (policy). This module is the "before →
after" story, ending with a CI pipeline that blocks anything that regresses.

## Step 1 — Scan the community image (the "before")

```bash terminal-id=host
docker scout cves node:22-slim
```

This is real output from `node:22-slim`: **3 critical, 9 high, 16 medium, 29 low** —
**63 vulnerabilities across 20 packages**. Some are in the OS (`perl`, `tar`, `glibc`),
some in bundled npm packages (`brace-expansion`, `ip-address`). Many are *not fixable*
without changing the base image — which is exactly what we did.

## Step 2 — Scan the hardened image (the "after")

If you pulled `$$org$$/dhi-node:22` in Module 1, the same command now targets the hardened
base:

```bash terminal-id=host
docker scout cves node:22-slim
```

**0 / 0 / 0 / 0.** Nothing to patch, because there's almost nothing installed. See it
side-by-side:

```bash terminal-id=host
docker scout compare $$org$$/dhi-node:22 --to node:22-slim
```

> **63 fewer vulnerabilities · 271 fewer packages · 78% smaller.** That's the DHI value
> proposition in one line.

## Step 3 — Verify the attestations

A hardened image isn't just fewer CVEs — it's **verifiable**. Scout reads the image's
signed SBOM and provenance so you know exactly what's inside and where it came from:

```bash terminal-id=host
docker scout sbom --format list $$org$$/dhi-node:22
```

## Step 4 — The policy gate

Evidence is nice; **enforcement** is the point. The repo ships a policy at
:filelink[.docker/scout-policy.yaml]{path=".docker/scout-policy.yaml"} — no criticals, no
highs, no fixable criticals/highs, base image not outdated.

Run it against the **community** image and watch it fail:

```bash terminal-id=host
docker scout policy node:22-slim
```

Now against the **hardened** image (assuming you've pulled the DHI base) — it passes:

```bash terminal-id=host
docker scout policy $$org$$/dhi-node:22
```

## Step 5 — Enforce it in CI

The same gate belongs in your pipeline, next to a signing step. Push to trigger the
**Build · Sign · Push** workflow — watch it in the **CI** tab:

```bash terminal-id=host
git push
```

The build and Scout gate pass, but **Sign & push fails**: no signing credentials are
configured. That's the correct default — you don't ship unsigned images.

**Fix it the governed way:** open the **Settings** panel, turn on **Configure
image-signing credentials**, then hit **Re-run** on the failed CI job. With a keyless
`cosign` identity available, the signature is created and pushed:

```bash terminal-id=host
git push
```

You now have a hardened, scanned, policy-gated, **signed** image. Next: let an AI agent
work on this repo — safely. Open **3 · AI Governance**.
