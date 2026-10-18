# Install

Requirements for building from source: Go 1.25+.

## From source

```bash
go mod tidy
go build -o bin/chimera ./cmd/chimera
./bin/chimera serve -config config.example.json
```

(`make build` runs `go build -o bin/chimera ./cmd/chimera`.)

## Packages

The README states that `.deb` and `.rpm` packages (Linux amd64/arm64) are attached to the latest GitHub release:

```bash
sudo apt install ./chimera_*.deb
sudo dnf install ./chimera-*.rpm
sudo systemctl enable --now chimera
```

They install `/usr/bin/chimera`, a systemd unit, and `/etc/chimera/chimera.env`. Logs go to the journal (`journalctl -u chimera`). The unit uses `DynamicUser=yes` and `ProtectHome=yes`, so fixture paths must not be under `/home` or `/root`. Build packages yourself with `make package` (needs nfpm).

Note: at the time this wiki was written, no release was verified by the author, so check the Releases page on GitHub for what is actually published.

## Remote host

`./scripts/deploy-remote.sh <host> [user]` cross-compiles and installs it as a systemd service over SSH (see `--help`).

## Docker

```bash
docker compose up --build
```

If the client is in another container or host, set `CHIMERA_PUBLIC_HOST` to an address reachable from the client.
