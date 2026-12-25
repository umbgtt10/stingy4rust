# Changelog

All notable changes to `cargo-stingy4rust` and its crates are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Changed

- Stage 2 runs grout4rust and shuck4rust right behind stern4rust, on
  serge4rust 0.3.5: the design rules and the test rules, stern4rust's own
  until it split into three tools at 0.28. Every member holds them, with no
  baseline. CI installs both.
- **Breaking, for `stingy4rust-core`:** `Bookkeeping` and `RunStatus`, two of
  the parts of a `Tally`, sit beside it in `figures/`, so that `figures/`,
  `ledger/` and `run/` no longer import one another in a loop; nothing else
  changes. The paths a dependent imports change:
  - `stingy4rust::ledger::bookkeeping` -> `stingy4rust::figures::bookkeeping`
  - `stingy4rust::ledger::run_status` -> `stingy4rust::figures::run_status`
- `cargo-stingy4rust`'s library moves six of its modules, so that no file in a
  subfolder imports a file of the folder above it; nothing else changes.
  `Unable`, the error the `CommandRunner` port returns, sits beside the ports,
  and the ports beside the system they stand for, since `src/` and `tests/`
  already hold the five subfolders stern4rust allows a directory. The paths
  change:
  - `stingy4rust_cli::unable` -> `stingy4rust_cli::system::ports::unable`
  - `stingy4rust_cli::ports::command_output` -> `stingy4rust_cli::system::ports::command_output`
  - `stingy4rust_cli::ports::command_runner` -> `stingy4rust_cli::system::ports::command_runner`
  - `stingy4rust_cli::ports::file_store` -> `stingy4rust_cli::system::ports::file_store`
  - `stingy4rust_cli::ports::invocation` -> `stingy4rust_cli::system::ports::invocation`
  - `stingy4rust_cli::ports::store_failure` -> `stingy4rust_cli::system::ports::store_failure`
- Stage 2 runs cargo-mudball4rust right behind cargo-shear, on serge4rust
  0.3.6: every import between a crate's files, and every dependency between
  the workspace's crates, follows the folder tree as one DAG, and no crate's
  figure rises above `mudball4rust-baseline.json`, which holds no offence.
  CI installs the tool.
- Stage 2 runs cargo-octopus4rust right before mudball4rust, on serge4rust
  0.3.7: no struct holding injected collaborators writes two of them on one
  path in too many methods, or tangles them too much. No struct reaches a
  threshold, so there is no baseline. CI installs the tool.

### Removed

- `just sync` and `cargo xtask sync`: stage 1 no longer starts with
  `cargo update`. `just ripe` plans each compatible move and the round applies
  it under both stages; a blind sync inside them moved more than the upgrade
  being checked.

## [0.1.1] - 2026-11-28

A maintenance release: nothing a project relies on changes. The API, the
subcommand, its exit codes and the figures it reports are as in 0.1.0.
`stingy4rust-board` is still not published, its name reserved at 0.0.1.

### Changed

- `stingy4rust-core`'s crate documentation says all the crate holds: the
  ledger's heap, wire, stores and operations, never allocating while it
  counts; the runs and profiles that reach it; the figures, the report they
  are written as and the budgets they are held to -- not the ledger alone.
- `stingy4rust-host`: `ProfileMain::run` no longer carries a `#[must_use]` of
  its own. It returns an `ExitCode`, which is `#[must_use]` already, so a
  result left unused warns as before; clippy from Rust 1.100 flags the
  attribute as doubled (`clippy::double_must_use`).
- `cargo-stingy4rust`'s lock takes clap and clap_builder 4.6.10, which
  `cargo install --locked` builds it with.

## [0.1.0] - 2026-11-22

The host tool: a project's load profiles run under a counting allocator, their
heap, peaks, storage and wire figures reported, held to a budget and recorded
as one, from `cargo stingy4rust`. Microcontrollers come later:
`stingy4rust-board` is not published in this release, its name reserved at
0.0.1.

### Added

- The ledger (`stingy4rust::ledger`): a run's heap counted by scope in fixed
  tables behind a `spin` lock -- allocations, reallocations, bytes allocated,
  freed and live, the peak of the run and of each scope, and the largest rise
  inside one entry of a scope -- never allocating while it counts. A block
  freed in another scope is credited back to the scope that allocated it; a
  table that fills, a frame too deep, another thread's call, a name with a dot
  or a guard left out of order is the run's status instead of a figure.
- Runs and profiles (`stingy4rust::run`): a profile is a plain function in a
  registry, handed a `Run` whose scopes, operations, wire meter and storage
  meters reach a `Recorder`.
- The report (`stingy4rust::report`): every figure as a dotted path, written as
  JSON by the core's own writer, keys in a fixed order.
- `stingy4rust-host`: `Stingy`, the counting `GlobalAlloc` over any allocator,
  and `HostStingy` over the system's; `ProfileMain`, a profile target's `main`,
  which runs each profile on one thread and writes the report to the file
  `STINGY4RUST_REPORT` names, exiting 2 if a run could not be measured.
- Budgets (`stingy4rust::budget`): a run's figures compared with a target's
  budget -- within, a gain, over, unbudgeted or missing -- with zero tolerance
  unless a figure carries one, and recorded as it.
- The wire, storage and operations: `WireMeter::sent`, `StorageMeter`'s
  `written`, `transaction`, `at_rest` and `on_disk`, and `Run::operation`,
  counted in the ledger's table of names -- kinds, stores and operations
  together, bounded by `NAMES` -- and reported as `wire.<kind>.*`,
  `storage.<store>.*` and `operations.<name>.*`. `docs/DECORATORS.md` shows
  how a project meters its ports with one decorator each.
- `cargo stingy4rust report|check|record`: finds the package whose `stingy`
  test target holds the profiles, runs it in release, and prints a table or
  JSON; exits 0 within budget, 1 over it, 2 unable to measure. The budget file
  is written with sorted keys, so a change reads as a diff.

## [0.0.1] - 2026-11-22

The names reserved: `stingy4rust-core` and `cargo-stingy4rust` on 2026-11-20,
`stingy4rust-host` and `stingy4rust-board` on 2026-11-22. Nothing measures yet;
the subcommand exits with an error rather than pass a gate it does not check.
