# Branding and the optional CLI

`python/shea/brand.py` applies the `NEWT_BRAND_NAME` and
`NEWT_BRAND_TAGLINE` variables before launching the compatibility CLI.

The Python extension and harness modules use the crates directly and do not
need a `newt` executable. The `shea` console command is different: today it
looks up `newt` on `PATH` and delegates to it so the existing TUI can run under
the Shea brand.

That delegation is temporary. `newt-cli` already exposes `parse_with_help()`
and `dispatch()` as a Rust library, so a future PyO3 bridge can run the CLI
in-process and remove the binary requirement from the console path too. Until
that bridge exists, invoke the crate-backed Python APIs directly or install
`newt` only when you want the optional TUI launcher.

The logo assets live in [`docs/logo`](logo/README.md). Runtime logo override
(`NEWT_BRAND_LOGO_DIR` / `NEWT_BRAND_LOGO_PREFIX`) remains separately
unexercised.
