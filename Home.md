# NoETL APT repository

`noetl/apt` hosts the apt package repository for distributing
the NoETL CLI and related binaries on Debian / Ubuntu systems.

For installation as an end-user, the
[in-repo README](https://github.com/noetl/apt/blob/main/README.md)
is the source of truth for `apt-get` usage.

## What lives here

- Signed `.deb` packages for the
  [`noetl` CLI](https://github.com/noetl/cli) per supported
  architecture and Debian-family release.
- Repository metadata (`Packages.gz`, `Release`, signing
  keys).
- The publish pipeline that turns a CLI release into a
  repository update.

## End-user install (typical)

```bash
curl -fsSL https://apt.noetl.io/key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/noetl-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/noetl-archive-keyring.gpg] https://apt.noetl.io stable main" \
  | sudo tee /etc/apt/sources.list.d/noetl.list

sudo apt update
sudo apt install noetl
```

Exact URL and channel names may vary by release; check the
[in-repo README](https://github.com/noetl/apt/blob/main/README.md).

## Pages

- **[Repository integrity](repository-integrity)** — the eight
  checks `ci/check-repo.py` runs on every PR, how the indexes are
  generated, and the three details in `release.yml` that are easy
  to undo by accident.

Further pages (release cadence, channel layout, signing rotation)
will land as the surface grows. Start with the
[in-repo README](https://github.com/noetl/apt/blob/main/README.md).

## Cross-references

- [cli wiki](https://github.com/noetl/cli/wiki) — the binary
  this repository distributes.
- [noetl wiki](https://github.com/noetl/noetl/wiki) — the
  runtime the CLI controls.
