# Architecture

Shea is a Python host over reusable Rust components. `shea._native` is a PyO3
extension assembled from selected `newt-agent` modules plus `newtui`; the
Python package contains the harness loops, workers, logs, and experiments.

The project is exploring:

- inner/outer agent loops, where an outer harness observes trial history;
- configurable goals, evaluations, and verification;
- data-science, reporting, and open-source EDA workflows; and
- fleets of interacting inner and outer agents.

The dependency policy is “source, not shelves”: `newt-agent` and `newtui` are
Git dependencies tracking `main`, and `Cargo.lock` records the commits used by
a build. A local sibling checkout can be selected with a git-ignored
`.cargo/config.toml` patch; see [development](development.md).

Shea uses ambient authority and is intended to run inside a confinement layer
such as [OpenShell](https://github.com/NVIDIA/OpenShell). It does not add a
second OCAP policy of its own.
