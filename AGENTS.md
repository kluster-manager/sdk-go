# AGENTS.md

This file provides guidance to coding agents (e.g. Claude Code, claude.ai/code) when working with code in this repository.

## Repository purpose

Go module `open-cluster-management.io/sdk-go` — the OCM (Open Cluster Management) Go SDK. A focused, *low-level* library that other OCM components (`ocm`, `clusteradm`, `addon-framework`, `cluster-gateway`, `managed-serviceaccount`, etc.) depend on for:

- Pluggable transport (`kube`, `mqtt`, `kafka`) for shipping OCM resources between hub and managed clusters via [CloudEvents](https://cloudevents.io/) — this is the part that lets OCM operate without a direct kube-API connection to managed clusters.
- API helpers and patchers specific to OCM types (clusters, placements, `ManifestWork`).
- A small client helper for OCM-style discovery.

Library only; no binaries.

Fork is mirrored to `kluster-manager/sdk-go`; **upstream is `open-cluster-management-io/sdk-go`** and this repo tracks it.

## Architecture

- `pkg/apis/` — API helpers built on top of `open-cluster-management.io/api`:
  - `cluster/` — placement/decision helpers (selector compilation, decision diffing).
  - `work/` — `ManifestWork`-side helpers.
- `pkg/cloudevents/` — the CloudEvents transport. **This is the heart of the SDK.**
  - `generic/` — provider-agnostic CloudEvents client/options (codec, transport, message handling). Sub-packages handle each transport flavor.
  - `work/` — specialization for shipping `ManifestWork` over CloudEvents.
  - `README.md` — design notes; treat as the authoritative spec for the transport.
- `pkg/helpers/client.go` — small client helper for OCM-aware discovery.
- `pkg/patcher/` — generic `MergePatch`/`StrategicMergePatch` helper used by OCM controllers to update status/spec without read-modify-write loops. `patcher_test.go` is the contract; keep tests current.
- `pkg/testing/` — test helpers shared by downstream OCM repos. Anything exported from here is part of the SDK contract.
- `pkg/dependencymagnet/` — Go-only side-effect imports.
- `test/integration/`, `test/integration-test.mk` — integration suite (probably hits a real broker for the cloudevents transports).
- `Makefile` — thin wrapper that pulls in OpenShift's `build-machinery-go` Makefile fragments from `vendor/`.
- `vendor/` — checked-in deps; **load-bearing** because the Makefile `include`s `.mk` files from it.

## Common commands

The Makefile inherits standard targets from OpenShift's `build-machinery-go`.

- `make build` (alias `make all`) — Go build.
- `make test` — Go tests.
- `make verify` (alias `verify-gocilint`) — golangci-lint.

Integration tests live in `test/integration-test.mk` (`include`d by the main Makefile or invoked directly). Read `test/integration-test.mk` for the targets it exposes.

Run a single Go test:

```
go test ./pkg/cloudevents/generic/... -run TestName -v
```

## Conventions

- Module path is `open-cluster-management.io/sdk-go` (**upstream**); imports must use that.
- **Upstream-tracking** fork (mirrored as `kluster-manager/sdk-go`). Prefer rebasing onto upstream over diverging.
- License: Apache-2.0 (`LICENSE`, `OWNERS`, `SECURITY.md`).
- Sign off commits (`git commit -s`); contributions follow the DCO (`DCO`, `CONTRIBUTING.md`).
- Vendor directory is checked in **and load-bearing** — Makefile `include`s `.mk` files from `vendor/github.com/openshift/build-machinery-go/make/`. Don't break it with a careless `go mod vendor`.
- This is a **library**: every exported symbol is API. Treat `pkg/cloudevents/generic`'s interfaces (codec, transport, message handler) as stable contracts — bumping any would ripple through every OCM component.
- New transport flavor: add a subdirectory under `pkg/cloudevents/generic/` that implements the transport interface; do not branch on the transport type inside the generic client.
- `pkg/testing/` is exported test support; keep it minimal and stable.
- Bumping `go.mod` upstream is coordinated across all OCM components — don't change the Go version line independently.
