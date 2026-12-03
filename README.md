# shea — Shawn Hartsock’s Experimental Agent

![Shea logo](docs/logo/shea_logo_banner_large.png)

**Status:** private · v0.0.1 · experimental

`shea` is a Python host that assembles selected `newt-agent` and `newtui`
crates through PyO3. The harness, goals, evaluations, and fleet orchestration
are being developed in Python while the reusable Rust components stay sourced
from the projects’ `main` branches.

The crate-backed extension does **not** require a standalone `newt` binary.
The optional `shea` launcher is a separate compatibility path and currently
delegates to an installed `newt`; see the [branding and CLI notes](docs/branding.md).

## Start

```bash
source ~/venv/bin/activate
pip install pytest ruff black maturin
just build
just check
```

See [development](docs/development.md) for setup, local crate patches, and
validation details.

## Read next

- [Architecture and scope](docs/architecture.md)
- [Branding and optional CLI](docs/branding.md)
- [Logo asset palette](docs/logo/README.md)
- [Roadmap](ROADMAP.md)

## License

Apache-2.0
