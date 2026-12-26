# Docker Multi-Stage Builds

**Date:** 2026-12-13 · **Category:** DevOps

## What it is
A Dockerfile with several `FROM` stages. You build in a heavy stage (compilers, dev
dependencies) and copy only the finished output into a small final stage.

## Why it matters
- **Smaller images**: often hundreds of MB smaller, so pulls and deploys are faster.
- **Smaller attack surface**: no compilers, package managers or source code in production.
- **One Dockerfile**: no separate "build" and "runtime" scripts to keep in sync.

## Example: Node.js app
```dockerfile
# ---- build stage ----
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# ---- runtime stage ----
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

## Example: Go to a near-empty image
```dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app .

FROM gcr.io/distroless/static
COPY --from=build /app /app
ENTRYPOINT ["/app"]
```

## Tips
- Copy dependency manifests **before** the source code so the `npm ci` layer stays cached.
- Use `docker build --target build .` to stop at one stage, which is handy for running tests in CI.
- Add a `.dockerignore` (`node_modules`, `.git`, `.env`) to keep the build context small and secrets out.
- Run as a non-root `USER` in the final stage.

## Takeaway
Build fat, ship thin. The final image should contain only what the app needs to run.

## Common mistakes
- **Copying the whole build stage.** `COPY --from=build /app /app` drags source code, dev dependencies and caches into the final image, cancelling the benefit. Copy only the built output and runtime dependencies.
- **Using `ARG`/`ENV` for secrets in the build stage and assuming they disappear.** Values passed as build args can still show up in image history or metadata. Use BuildKit secret mounts (`RUN --mount=type=secret,id=npmrc ...`) for tokens.
- **Mismatched base images.** Building native modules or a binary on a glibc image (e.g. `node:22`) and running it on `alpine` (musl) can fail at runtime with confusing "not found" errors. Use the same libc family in both stages, or build static binaries.
- **Copying source before dependency manifests.** Any code change then invalidates the `npm ci` / `pip install` layer, so every build reinstalls everything.
- **Forgetting the final stage still needs runtime files.** CA certificates, timezone data or config files present in the build image may be missing in `distroless`/`scratch`, causing TLS or time errors. Copy them explicitly or pick a base that includes them.
