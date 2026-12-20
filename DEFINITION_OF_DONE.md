# Definition of Done

A change is done only when every applicable requirement below is
satisfied. A requirement may be marked not applicable only with a
recorded reason.

## Implementation

- The delivered behaviour matches its investigated issue or
  user-confirmed mini-spec, including non-goals and failure behaviour.
- The change satisfies the [AGENTS.md](AGENTS.md) hard constraints — in
  particular: validation happens once before any tier, tiers stay
  observationally identical, the error hierarchy is not collapsed, host
  capability stays deny-by-default, and no new dependency arrives without
  explicit maintainer approval.
- Hot-path deviations from the RTL are justified by a `wasmbench`
  measurement per the RTL policy in
  [code-style.md](docs/code-style.md).
- The solution is the smallest complete change; no unrelated refactoring
  rides along.
- Terminology matches [CONTEXT.md](CONTEXT.md).
- An issue closes only when its acceptance criteria are observable end to
  end from a shipped entry point (CLI, embedding API, or packaged
  executable). A unit that exists but cannot yet be reached keeps the issue
  open, or its unreachable part is split into a linked follow-up issue
  before the issue closes.

## Tests and verification

- The universal project gate passes:

  ```sh
  lwpt install --frozen
  lwpt format --check
  lwpt build
  lwpt test
  ```

  PR CI on the exact head satisfies this gate: `pr.yml` runs these
  commands on Linux, macOS, and both Windows targets. Locally, run the
  focused suites for the change, and run the full gate only when CI cannot
  cover it.

- Focused tests covering the changed behaviour pass first, including the
  negative paths: a malformed module must be rejected with the right
  error class, and a trapping module must trap where the spec says.
- Every new test records at least one assertion — the runner fails a test
  that asserts nothing, so a rejection case must assert its outcome, not
  only call `Fail` on the bad path.
- Behaviour changes that affect more than one execution tier are verified
  on every tier they touch, not only the one that was edited.
- No test is silently skipped, disabled, or weakened to obtain a pass.
- Markdown changes pass markdownlint
  (`npx markdownlint-cli2 "**/*.md"`, config `.markdownlint-cli2.jsonc`) —
  the PR `docs` job is blocking.
- Benchmark numbers inform the PR description where relevant but never
  become CI assertions.

## Documentation and decisions

- Documentation describes shipped behaviour only; planned behaviour stays
  in issues and in [roadmap.md](docs/roadmap.md) (current truth beats
  aspiration). An unbuilt layer is never documented as if it exists.
- Durable architecture decisions made (or reversed) by this change are
  recorded as ADRs under [docs/adr/](docs/adr/) in the implementation PR;
  existing ADRs stay immutable except link maintenance.
- New vocabulary lands in [CONTEXT.md](CONTEXT.md) rather than being
  defined differently in three places.

## Review and handoff

- The diff has been self-reviewed against the issue or mini-spec,
  criterion by criterion.
- The pull request is opened ready-for-review (not draft) so external
  review actually runs, and the external review has completed and been
  triaged before merge — a review skipped on a draft does not count.
- Required CI checks pass before the squash-merge; deferred follow-up work
  is explicit, not hidden.
- The PR body reports the validation commands run and their results.

## Live verifier

The live verifier exercises the shipped `wasmlight` and `wasmspec`
binaries end to end across execution tiers and the WASI Preview 1
testsuite. It runs before handoff and, for a `merged` delivery, again on
the merge commit on `main`.

### Before handoff

- **Runtime, tier, CLI, WASI, or compiler changes**:
  - Build the shipped binaries (`lwpt install --frozen && lwpt build`)
    and run real WASI modules (such as `tests/fixtures/wasi/hello.wasm`
    and any module exercising the changed surface) end to end:
    - Interpreter path: `./build/wasmlight run --no-aot <module.wasm>`
      and `./build/wasmlight run <module.wasm>`.
    - AOT path (on 64-bit UNIX hosts with an AOT backend):
      `./build/wasmlight aot <module.wasm> -o <out.waot>` (confirming
      stdout reports the expected compiled/total function count),
      followed by `./build/wasmlight run --aot <out.waot> <module.wasm>`
      (confirming stderr reports `aot: loaded`, not
      `aot: fell back to interpreter`, alongside the expected guest
      output and exit code; also run
      `./build/wasmlight compile <module.wasm> -o <out-bin>` when native
      compilation or `wasmlight-shell` changed).
  - Verify per-tier conformance across every applicable tier with
    `python3 tools/conformance/check.py --runner ./build/wasmspec --corpus tests/spec/testsuite --tier interp --tier jit --tier aot`
    (`--tier interp` only on hosts without JIT/AOT backends).
  - Run the WASI Preview 1 testsuite (`tools/wasi-testsuite/vendor.sh`
    when the corpus is not yet fetched, then `lwpt run wasi-testsuite`)
    and confirm no unexpected regressions against
    `tools/wasi-testsuite/expectations/`.
  - Confirm `.github/workflows/pr.yml` passes on the final PR head,
    checking the `wasi-testsuite` job result explicitly (it is currently
    `continue-on-error: true` in `pr.yml`).
- **Docs- or CI-only changes** that do not alter `source/`, `tests/`, or
  `tools/`: confirm `npx markdownlint-cli2 "**/*.md"` and
  `.github/workflows/pr.yml` pass on the final PR head.

### After merge (`merged` delivery)

- Wait for `.github/workflows/ci.yml` (the 6-target post-merge matrix,
  running `lwpt build`, `lwpt test`, `wasmlight` smoke/compile/shell
  checks, and `tools/conformance/check.py` across every supported tier)
  to pass on the merge commit on `main`.
- **Runtime, tier, CLI, WASI, or compiler changes**: because `ci.yml`
  does not run `wasmlight run --aot` or `lwpt run wasi-testsuite`, when
  concurrent commits landed before merge check out the exact merge
  commit on `main`, rebuild (`lwpt install --frozen && lwpt build`), and
  re-run `./build/wasmlight run --no-aot`, `./build/wasmlight aot`
  (confirming the expected compiled/total function count on stdout) plus
  `./build/wasmlight run --aot` (on a 64-bit UNIX host, confirming
  stderr reports `aot: loaded` alongside expected guest output and exit
  code), and `lwpt run wasi-testsuite` (or confirm the merged tree
  matches the verified PR head verbatim when no concurrent commit
  landed).
- **Docs- or CI-only changes**: confirm the merged files and passing
  `ci.yml` on `main`.

## Release readiness

- [ci.yml](.github/workflows/ci.yml) is green on the release commit — the
  full platform matrix.
- The release goes through `/create-release`: the changelog lands before
  the tag, and the tag is unprefixed SemVer matching `version` in
  `lwpt.toml` (see [deployment.md](docs/deployment.md)).
