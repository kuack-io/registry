# Kuack Registry

Go 1.25 stateless microservice that resolves OCI container images, extracts WASM artifacts, and caches metadata and blobs in Redis for `kuack-node` and `kuack-agent`.

## Architecture and Key Paths

- `main.go` - Service entrypoint.
- `pkg/config/` - Env-var configuration: `PORT` (default `8080`), `REDIS_ADDR` (`localhost:6379`), `REDIS_PASSWORD` (empty), `REDIS_DB` (`0`), `KLOG_VERBOSITY` (`2`).
- `pkg/redis/` - Redis client and caching layer (tested with `miniredis`).
- `pkg/registry/` - OCI manifest pulling, layer scanning, and WASM artifact extraction (`go-containerregistry`).
- `pkg/server/` - HTTP handlers for `/resolve` and `/registry`.

## API and Integration Status

- `GET /resolve?image=<ref>` - Returns JSON config (`type`, `path`, `variant`, `env`, `entrypoint`, `cmd`) describing how to run the WASM workload.
- `GET /registry?image=<ref>&path=<abs-path>&variant=<arch>` - Streams the extracted artifact (`application/wasm` or `application/octet-stream`), defaulting `variant` to `wasm32/wasi`.
- Integration status: this standalone service is extracted to replace the embedded `../node/pkg/registry` proxy, but `../node`, `../helm`, and `../devspace` do not deploy or call it yet.
- Caching design: stores both metadata and WASM blobs in Redis with `allkeys-lru` eviction (suited to ~10-100 images under 50 MB each); larger catalogs should offload blobs to object storage and put a CDN in front of `/registry`.

## Development and Verification

- `make check` - Runs `fmt`, `vet`, `lint` (`golangci-lint`), `sec` (`gosec`), and `test`.
- `make build` - Builds static Linux `amd64` binary `kuack-registry`.
- Commits follow Conventional Commits (`commitlint` and `gitleaks` via `.pre-commit-config.yaml`).

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart | `../kuack` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript) | `../agent` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis, this repo) | `.` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` | `../helm` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust) | `../checker` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images | `../c2w-examples` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment | `../devspace` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite | `../e2e` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`) | `../docs` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
