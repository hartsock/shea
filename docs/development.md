# Development

Shea’s normal development path is the Python extension and its tests. It does
not require `newt` on `PATH`.

```bash
source ~/venv/bin/activate
pip install pytest ruff black maturin
just install-hooks
just build
just check
```

`just build` runs `maturin develop`; the first build compiles the selected Rust
dependencies from source. `just check` runs Black, Ruff, Cargo formatting,
Clippy, and pytest.

To use local, uncommitted sibling checkouts, create the git-ignored
`.cargo/config.toml` patch below and adjust paths as needed:

```toml
[patch."https://github.com/Gilamonster-Foundation/newt-agent"]
newt-core = { path = "../newt-agent/newt-core" }
newt-data = { path = "../newt-agent/newt-data" }

[patch."https://github.com/Gilamonster-Foundation/newtui"]
newtui = { path = "../newtui" }
```

Keep changes on a feature branch. Do not push directly to `main`; run the
local gate before publishing a branch.
