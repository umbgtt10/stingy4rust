# stingy4rust

## Meaning

`stingy4rust` is a `cargo` subcommand that holds a Rust codebase to budgets of
heap, peak heap, storage and wire bytes, measured under fixed, deterministic
load profiles the codebase writes, and checked in CI: growth fails, a saving
passes and is reported.

The repository is a workspace. `core/` publishes as `stingy4rust-core`, library
`stingy4rust`: the counting, the figures, the report, the budgets and the
comparison -- `no_std`, safe, free of every technology. `host/` publishes as
`stingy4rust-host`: the host's counting allocator, the only `unsafe` code, and
the profile target's `main`. `cli/` publishes as `cargo-stingy4rust`, library
`stingy4rust_cli`: the command line and the adapters. `validation/` runs the
built subcommand against the corpus in `fixture/`, a workspace of its own
outside this one; `xtask/` runs the gates.

`docs/DESIGN.md` is the design, decided on 2026-11-21; `docs/ADRs/` holds the
decisions and what forced them; `docs/IMPLEMENTATION-PLAN.md` is how it is
built, slice by slice, for a reader who knows nothing of it. Read the design
and the plan's sections 1 to 4 before changing anything.

## Boundary Rule

This repository is **SELF-CONTAINED**.

The LLM **SHALL NOT cross its boundaries without asking**.

That means:
- do not inspect, edit, or rely on files outside `stingy4rust/` unless the user
  explicitly asks
- do not pull assumptions from sibling repositories or crates
- do not propose cross-repository changes by default

There is no standing exception. Slice 0 copied its scaffolding from
`../dry4rust`, read-only, as `docs/IMPLEMENTATION-PLAN.md` section 5 lists;
the gates it copied now come from serge4rust, a dependency like any other.

## Quality Gates

### Mandatory after every change

Run:

`just stage1`
`just stage2`

If either gate is not green, the work is not complete.

Both run identically on Windows, Linux and macOS, and CI runs the same two
commands -- there is no second definition of the gates to drift out of step.

Stage 1 is formatting, clippy over every target with warnings as errors, the
core's check for `thumbv7em-none-eabihf` -- it is `no_std` for microcontrollers,
and a host build proves nothing about them -- and the tests. Cargo built-ins
only. It moves no lock file: `just ripe` plans each compatible move, and the
round applies it under both stages, where a `cargo update` would move more
than the upgrade being checked.

Stage 2 is `cargo xtask stage2`, a crate under `xtask/` gated like any other
code, each gate a `Gate`: over a `CommandRunner` where it runs a program, or a
`DirectoryRunner` where it runs one in a directory of its own, over
`SourceFiles` where it reads the sources. The gates, the stage, the runners,
the failures, the crap report and the commit scoring come from serge4rust, from
crates.io (`serge4rust = "0.3.7"`). xtask keeps `main.rs`, which says which
gates run, in what order, with this repository's constants, and the gates only
this repository runs: unsafe confined, and own budget, which runs the
subcommand in the fixture's workspace. A gate that needs a change is changed in
serge4rust and released, never patched in place. In this order:

| gate | asks |
|---|---|
| technology-free core | does `core` name only `spin`, carry `#![no_std]` and `#![forbid(unsafe_code)]`, reach no `std` |
| unsafe confined | is `unsafe` -- a block, a fn, an impl, a trait, an extern block, an attribute -- nowhere but `host/src/stingy.rs` and `board/src/board_stingy.rs` |
| `cargo stern4rust` | do the house coding rules hold |
| `cargo grout4rust` | do the house design rules hold |
| `cargo shuck4rust` | do the house test rules hold |
| `cargo shear` | is every declared dependency used, in the section that uses it |
| `cargo octopus4rust` | does any struct holding injected collaborators write two of them on one path in too many methods, or tangle them too much |
| `cargo mudball4rust` | does every dependency, between files and between crates, follow the folder tree as one DAG, and has no crate grown more entangled than `mudball4rust-baseline.json` |
| `cargo dry4rust` | did this change add duplicated code (floor 25, zero ceilings against `dry4rust-baseline.json`) |
| `cargo crap4rust` | is any function complex and untested |
| `cargo twin4rust` | does every source file have a mirrored test file |
| `cargo iceberg4rust` | is any file's private implementation risk too high |
| `cargo deny` | do the dependencies carry an advisory, a refused licence or a foreign source |
| own budget | does this checkout's subcommand, built from source, find the fixture within `fixture/stingy4rust-budget.json` |

The technology-free gate runs first because its fix moves code between crates,
which changes what every gate behind it measures, and the unsafe gate, as
cheap, second; stern third, because its corrections are renames and moves,
with grout and shuck, its siblings since it split at 0.28, right behind it;
mudball behind cargo-shear, for stern's reason -- its corrections move files
between folders -- and because the dependencies the shear drops are ones it
reads; octopus right before mudball, for the same reason -- its corrections
move methods and create files, which the folder rule then measures;
cargo-deny next to last, because its advisories change without the code
changing; the tool's own budget last, because it builds the fixture in release.

mudball4rust holds every import between a crate's files, and every dependency
between the workspace's crates -- dev-dependencies included -- to one DAG that
follows the folder tree, and ranks each crate and the workspace by NCCD against
`mudball4rust-baseline.json`. The workspace reached zero offences when the gate
arrived (2026-12-25), so the baseline holds only the figures; it was recorded,
and the change merged into `main`, at the owner's word. Re-record it only to
record figures lower, at the owner's word: `cargo mudball4rust
--write-baseline`.

octopus4rust measures each struct that holds injected collaborators -- its
arms -- and refuses one whose crossings, the methods writing two arms on one
path, or whose knot, how far they tangle them, reaches a threshold. No struct
reached one when the gate arrived (2026-12-25), so there is no
`octopus4rust-baseline.json`.

dry4rust checks the published crates' sources at floor 25 against
`dry4rust-baseline.json`, the duplication accepted with a reason, so it fails
on what a change adds. It holds one group, at the owner's word: `Ledger`'s
`allocated` and `freed`, each one call handing the allocator's three arguments
to the tables -- alike because `alloc` and `dealloc` take the same arguments,
not because one was copied. Re-record it only at the owner's word, with the
gate's exclusions and floor:
`cargo dry4rust --path "$PWD" --exclude "$PWD/board/tests" --exclude "$PWD/cli/tests" --exclude "$PWD/core/tests" --exclude "$PWD/host/tests" --exclude "$PWD/fixture" --exclude "$PWD/validation" --exclude "$PWD/xtask" --min-nodes 25 --baseline "$PWD/dry4rust-baseline.json" baseline`.

`cargo install just`
`cargo install --locked cargo-llvm-cov`
`cargo install --locked cargo-stern4rust`
`cargo install --locked cargo-grout4rust`
`cargo install --locked cargo-shuck4rust`
`cargo install --locked cargo-octopus4rust`
`cargo install --locked cargo-mudball4rust`
`cargo install --locked cargo-dry4rust`
`cargo install --locked cargo-crap4rust`
`cargo install --locked cargo-twin4rust`
`cargo install --locked cargo-iceberg4rust`
`cargo install --locked cargo-shear --version 1.14.0`
`cargo install --locked cargo-deny --version 0.20.2`

### Every commit carries core's scores

Every commit message carries the grip and braintax of `core`, and their ratio,
scored as the commit stages it: `.githooks/commit-msg` runs
`cargo xtask grip-braintax` on the message. `just hooks`, once a clone, on each
machine. Never `--no-verify`.

`cargo install cargo-grip4rust`
`cargo install cargo-braintax4rust`

### ripe4rust plans the moves

The root `Cargo.toml` names the gates a move must pass, in
`[workspace.metadata.ripe4rust]`: `just stage1` and `just stage2`; and, in
`published`, the crates others depend on as libraries, `stingy4rust-core` and
`stingy4rust-host`, so a breaking dependency in their public API is asked
about as a breaking change of theirs. `cargo-stingy4rust` is published as a
subcommand: no one depends on its library, so it is not named. `just ripe`
runs `cargo ripe4rust plan`, which says which moves of the toolchain and the
dependencies are ripe, and applies none.

`cargo install --locked cargo-ripe4rust`

## Technology-free core

`core` touches no technology, so mutation testing needs nothing but its own
tests. What it needs from the machine is a trait -- `Recorder`, `Measuring` --
implemented by `host` (and, later, `board`); the formats it writes are its own
(the report's JSON, keys in a fixed order); the formats it reads are `cli`'s,
over records of its own, converted at the edge. The counting path never
allocates and never panics (ADR-CountingNeverAllocates).

## Strict Rules

### Test preservation

**NEVER remove a test without explicitly asking the user first.**

If a code change causes a test to fail, the correct response is to update the
test assertion to reflect the new correct behavior — not to delete the test. A
test documents a contract. Deleting it silently removes coverage and hides
regressions.

### Assertion integrity

**NEVER relax a test assertion without explicitly asking the user first.**

Relaxing means changing a specific assertion to a weaker one. If a code change
makes a previous assertion wrong, understand why, then update the assertion to
the new correct specific value — not to a weaker form that would pass
regardless of correctness.

### Test first

Every change starts with a test seen failing for the reason expected.

### No ignored tests, no regression files

No `#[ignore]`. `*.proptest-regressions` files are never committed; a case a
property test finds becomes a named test.

### Figures are not edited to pass

A fixture figure, a budget or a tolerance is never changed to make a gate pass.
A figure that differs is investigated; a budget is re-recorded only in the
slice that introduces its figures, or at the owner's word.

### Visibility is not an escape hatch

`tested-public-api` asks for a test, not a smaller surface. Do not drop `pub`
to `pub(crate)` to silence it.

### What only the owner does

Merging into `main`, publishing, tagging, re-recording a budget or a baseline,
changing an ADR, adding a dependency to `core`, reserving a crate name.

## User coding standards

- one object per file; a record -- public fields and derives, no behaviour --
  is a file of its own and has no test of its own
- do not use fully qualified paths; use `use` imports instead
- no re-export modules: every `use` names the module that defines the item
- unit tests are not allowed; integration tests only, under each crate's
  `tests/`, or `validation/tests/` when the subject is the whole tool -- a
  scenario, paired with its `validation/src/<scenario>_scenario.rs`
- no unnecessary comments in code
- no `&mut` input parameters; prefer return values (`&mut self` is allowed in
  traits and impl blocks)
- all dependencies injected through the single constructor, as traits where a
  test needs a fake
- only use `pub mod` in `mod.rs` and `lib.rs`
- split test files so there is one test file per source file, named
  `<source file name>_tests.rs`
- in `all_tests.rs`, reference test files one by one without `#[path = ...]`
- apply AAA (`Arrange`, `Act`, `Assert`) structure to tests, with blank-line
  separation between the sections
- use `// Arrange & Act` if there is no separate `Arrange`
- use `// Act & Assert` if there is no separate `Act`
- add the repository copyright and license header (`docs/header.txt`) to every
  Rust source file
- **test naming**: `<method>_<description>_<outcome>` where `<method>` is the
  function called in the Act section
