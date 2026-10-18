# Contributing

Issues and PRs are welcome. Tooling is Go 1.25+ and make.

```bash
make build     # go build -o bin/chimera ./cmd/chimera
make test      # go test ./...
make vet
make fmt       # gofmt -w
make verify    # scripts/verify.sh: gofmt check, tests, vet, build, dashboard JS syntax check (needs node)
```

CI (`.github/workflows/ci.yml`) runs gofmt, `go test ./...`, `go vet ./...` and `go build ./cmd/chimera` on Go 1.25.x. Run `make verify` before opening a PR. Test acceptance lives in `docs/TEST_MATRIX.md` and `integration/`. Source files carry an Apache-2.0 SPDX header.
