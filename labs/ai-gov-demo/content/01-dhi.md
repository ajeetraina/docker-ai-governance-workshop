# 1 · Docker Hardened Images

## The problem: convenience ships CVEs

`catalog-service-node` builds `FROM node:22-slim` — a fine developer default. But "slim"
still means a full Debian userland: a shell, a package manager, `perl`, `tar`, dozens of
system libraries. Every one of those is attack surface, and every one carries its own CVE
history.

Look at the base the app inherits:

```bash terminal-id=host
cat Dockerfile
```

## Step 1 — Pull the community image and size it up

```bash terminal-id=host
docker pull node:22-slim
```

```bash terminal-id=host
docker image ls
```

**349 MB** on disk, and — critically — it runs as **root** unless you add a `USER` line:

```bash terminal-id=host
docker inspect --format '{{.Config.User}}' node:22-slim
```

`root` + a full shell + a package manager is exactly what an attacker wants after a
breakout. We'll fix all three at once.

## Step 2 — Pull the Docker Hardened Image

A **Docker Hardened Image (DHI)** is a minimal, **distroless**, **non-root** base that
ships with a signed SBOM and provenance attestation — and near-zero CVEs. Pull the
hardened Node base for your org:

```bash terminal-id=host
docker pull $$org$$/dhi-node:22
```

Notice it **verifies a signature** on pull and reports that it runs as **UID 1000
(nonroot)**. That single pull flips this lab into its "hardened" state.

## Step 3 — Compare

```bash terminal-id=host
docker image ls
```

**18 MB vs 349 MB.** No shell, no apt, no perl — there's simply nothing there to exploit.

## Step 4 — The hardened Dockerfile

Here's the only change the app needs — swap the base image. Everything else (the non-root
user, the production install) the DHI base gives you for free, so you can even drop the
`useradd`/`USER` lines. Hit **Save** to write it over the current `Dockerfile`:

```dockerfile save-as=Dockerfile
FROM $$org$$/dhi-node:22 AS base
WORKDIR /usr/local/app
COPY package.json package-lock.json ./

FROM base AS final
ENV NODE_ENV=production
RUN npm ci --omit=dev --ignore-scripts && npm cache clean --force
COPY ./src ./src
EXPOSE 3000
CMD ["node", "src/index.js"]
```

Compare it against the seeded hardened file if you like:
:filelink[Dockerfile.hardened]{path="Dockerfile.hardened"}

Now let's **prove** the security win with Docker Scout → open **2 · Scout & Policy**.
