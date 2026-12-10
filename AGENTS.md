# Agent Instructions

wasmlight is a WebAssembly runtime written in FreePascal, built and
released through [lwpt](https://github.com/frostney/lwpt). Read
[VISION.md](VISION.md) for direction and [CONTEXT.md](CONTEXT.md) for the
canonical vocabulary before planning anything.

## Hard Constraints

- **FreePascal only.** FPC 3.2.2, Delphi mode, flags centralised in
  `source/units/Shared.inc`. Do not introduce another compiled language or
  repeat compiler directives per unit. JIT and AOT backends emit machine
  code at run time; that is not an exception to this rule, it is the
  reason the rule matters.
- **lwpt is the only toolchain entry point** — install, build, test,
  format all go through it. Do not add another build system (no
  Make/CMake for builds) and do not invoke `fpc` directly except as
  `fpc @lwpt.cfg`.
- **`lwpt.cfg` and `lwpt.lock` are generated** by `lwpt install`; never
  hand-edit them. `lwpt.toml` is the manifest you edit.
- **`source/units/Version.inc` is generated** by
  `scripts/stamp-version.pas` from `[package].version` in `lwpt.toml`.
  It is committed so a fresh clone compiles, but never hand-edit it —
  change the manifest and let the `prebuild`/`pretest` hook restamp.
- **Names are UTF-8, and that is a DECODE rule.** The side condition is
  in the binary grammar, so a bad name is malformed, not invalid — it
  fails in `Wasm.Binary`, never reaching the validator. Overlong forms,
  surrogates, and anything above U+10FFFF are all excluded.
- **The conformance target is the 3.0 draft at a pinned commit**
  ([ADR-0004](docs/adr/0004-conformance-target-is-the-3-0-draft.md)).
  Never write "conformant to the latest spec" — a draft moves, and an
  unpinned claim is uncheckable. GC, exception handling, and tail calls
  are v1 scope, not future work.
- **Check the spec; do not recall it.** Two shipped bugs came from
  remembering: section ids are not the encoding order, and value types are
  signed LEB128 small negatives rather than raw bytes. Use the `wasm`
  MCP server (below) and cite the anchor.
- **Validation happens once, before any tier**, and emits the register-
  based IR every tier consumes
  ([ADR-0007](docs/adr/0007-validation-emits-the-lowered-ir.md),
  [ADR-0012](docs/adr/0012-the-ir-is-register-based.md)). No execution
  tier may re-derive or enforce a spec rule, no tier reads the raw binary,
  and there is no mode that skips validation for "trusted" modules.
- **Memory access goes through one chokepoint.** The strategy is chosen
  per memory by address type: guard pages for i32 memories on 64-bit
  hosts, guard-assisted explicit checks for i64 memories, explicit
  checks on 32-bit targets
  ([ADR-0005](docs/adr/0005-guard-page-linear-memory.md),
  [ADR-0010](docs/adr/0010-32-bit-targets-are-supported-on-bounds-checks.md),
  [ADR-0013](docs/adr/0013-i64-memories-take-guard-assisted-bounds-checks.md)).
  That is a platform-and-address-type difference, never a tier
  difference, and all must trap identically. A new caller that bypasses
  the chokepoint is the failure mode this design is most exposed to.
- **Every backend emits the epoch check and can produce a stack map** at
  loop back-edges and function entries
  ([ADR-0006](docs/adr/0006-epoch-interruption-not-fuel.md),
  [ADR-0011](docs/adr/0011-precise-gc-from-ir-derived-stack-maps.md)).
  These are the same safepoints, deliberately.
- **Traps unwind to the invocation trampoline**, never out of a signal
  handler or SEH filter
  ([ADR-0009](docs/adr/0009-traps-unwind-to-a-per-invocation-trampoline.md)).
  A WebAssembly host has no `longjmp`, so there a trap raises and unwinds to
  `WasmInvoke` instead
  ([ADR-0020](docs/adr/0020-a-webassembly-host-raises-traps-directly.md)).
- **Tiers must be observationally identical.** Any divergence between
  interpreter, baseline JIT, and AOT for the same module — including
  which trap fires and when — is a bug, not a tier characteristic. All
  three tiers are shipped, and this is **enforced in CI**: `wasmspec
  --tier=interp|jit|aot` over the pinned corpus must produce a
  byte-identical pinned-core tally (65,188 pass, 0 fail, 0 skip), and the
  JIT/AOT legs assert that identity against the interpreter. The JIT and
  AOT are a 64-bit-UNIX acceleration (`WASM_JIT_EXEC`, backends
  `Wasm.Jit.Arm64` / `Wasm.Jit.X64`); on Windows and 32-bit targets the
  runtime is interpreter-only — the tier of record, fully conformant, just
  unaccelerated. AOT never bypasses validation: `run --aot` always
  re-decodes and re-validates, and the `.waot` artifact is a per-module
  perf cache bound by hash, not a trust boundary.
- **The error hierarchy is load-bearing.** `EWasmDecodeError`,
  `EWasmValidationError`, `EWasmLinkError`, and `EWasmTrap` mean different
  things to a host; never collapse them or raise a bare `EWasmError` where
  a specific one applies. `EWasmException` — an uncaught wasm `throw` —
  is a **sibling of `EWasmTrap`, not a subclass**: it is the exception
  route, distinct from the trap route, and reaches the trampoline on its
  own path ([ADR-0009](docs/adr/0009-traps-unwind-to-a-per-invocation-trampoline.md)).
  A caught throw never surfaces as either. `EWasmExit` — a clean,
  guest-requested exit raised by WASI `proc_exit` — is a further sibling
  under `EWasmError`, declared in `Wasm.Engine`: it is neither a fault nor
  a `throw`, so never fold it into `EWasmTrap` or `EWasmException`; `run`
  maps it to the process exit code. `EWasmConnectorError` — a connector-
  contract failure (stale opaque handle, retained or live scoped borrow,
  nil host buffer) declared in `Wasm.Connector.Memory` — is another
  sibling: not a guest memory fault and not a clean exit, so never fold
  it into `EWasmTrap`, `EWasmException`, or `EWasmExit`. Out-of-range
  connector copies and borrows still raise `EWasmTrap` with
  `out of bounds memory access`. Internal invariant defects — the
  `"internal: ..."` sites on paths the validator's proof makes unreachable —
  raise `EWasmInternal`, a leaf under `EWasmError`: never on a
  module-facing path, and never in place of one of the classes above.
- **A store belongs to one thread**
  ([ADR-0008](docs/adr/0008-a-store-is-confined-to-one-thread.md)). Do not
  add synchronisation to runtime structures "just in case" — that cost is
  paid on every access forever and is the thing this ADR exists to avoid.
- **Host capability is deny-by-default** — and now enforced, not just
  intended. Nothing reaches the host filesystem, clock, environment, or
  network except through an import the embedder explicitly granted. The
  boundary lives in `Wasm.Engine`'s `TWasmLinker` (an undefined import is
  absent, so instantiation fails with `EWasmLinkError` — no ambient
  fallback) and in `Wasm.Wasi`: a bare config grants stdio + clock +
  random only, **preopened directories are the sole route to the
  filesystem**, and every path is contained to its preopen — an absolute
  path, a `..` escape, or an escaping symlink is `ENOTCAPABLE` before any
  OS call. The wave-3 long tail (`sock_*`, `poll_oneoff`, the link/rename
  family) is not defined at all, so importing one fails to link.
- **Programs parse flags via lwpt's `cli` package** (`CLI.Options`,
  `CLI.Parser`, `CLI.Subcommands`) — no hand-rolled `ParamStr` loops in
  `source/apps/`. Three documented exceptions:
  1. `wasmlight` renders its own top-level help and unknown-command path,
     because the package's `PrintTopLevelHelp` hardcodes lwpt's tagline
     with no override. The command list is still read from the live
     registry.
  2. `wasmlight run` pre-scans `ParamStr` itself (`ParseRunArgs`) to split
     its own flags from the guest's argv, because `CLI.Parser` has no `--`
     terminator and raises on any unknown long flag — so a flag-shaped
     guest token (`app.wasm --verbose`) can't go through the registry
     parser. The scan owns only the `--`/positional/guest-argv split; the
     `--dir`/`--env` *values* are still applied through the cli package's
     `TRepeatableOption` objects, so the registry stays the single source of
     truth and `run --help` renders from it. The clean upstream fix is a
     `--` terminator in lwpt's `cli`; until it lands this pre-scan is the
     sanctioned workaround (`ParseRunArgs` in `source/apps/wasmlight.pas`).
  3. `wasmlight-shell` has no Wasmlight runtime flags. It pre-scans
     `ParamStr` only to split an optional template payload path from the
     guest argv: an empty embedded image takes the first token as the
     `.wshl` attach seam and the rest as guest argv; a non-empty embed
     (the packaged executable) forwards every token to the guest.
- **Layout is fixed:** library units in `source/units/` (namespaced
  `Wasm.*.pas`, tests co-located as `Wasm.*.Test.pas`), program entry
  points in `source/apps/`, one-off automation in `scripts/` (add `tools/`
  when a non-Pascal harness needs a home), external corpora under
  `tests/`.
- **`build/` is generated** — never commit it.
- **No new dependencies** beyond lwpt's `testing` and `cli` packages
  without explicit maintainer approval.
- **Hot paths avoid the RTL/FCL.** Performance rivals C/Rust by design:
  prefer direct primitives on hot paths when a `wasmbench` measurement
  justifies it — see the RTL policy in
  [docs/code-style.md](docs/code-style.md).

## Runtime / Commands

lwpt is the **released binary on PATH**, installed from the maintainer's
Homebrew tap (`brew install frostney/tap/lwpt`) or from the checksum-
verified release tarball — see [docs/quick-start.md](docs/quick-start.md).
No sibling checkout, no bootstrap. Dependencies resolve from the same
release tag.

```bash
lwpt install           # resolve deps, regenerate lwpt.cfg + lwpt.lock
lwpt install --frozen  # CI mode: verify lockfile + committed modules, no network
lwpt format --check    # formatter gate (no flag = rewrite in place)
lwpt build             # all four programs (Linux, macOS, Windows)
lwpt test              # co-located unit suites
./build/wasmlight inspect <module.wasm>   # decode + report sections and entity counts
./build/wasmlight validate <module.wasm>  # decode + validate, report the lowered IR
./build/wasmlight run [--dir G=H] [--env K=V] [--aot <art.waot>] [--no-aot] [--] <module.wasm> [args...]  # run a WASI preview1 command to a process exit code (--aot loads a precompiled artifact for instant startup, falling back to interpret)
./build/wasmlight aot <module.wasm> [-o <artifact.waot>]  # compile ahead of time to a .waot artifact (64-bit UNIX)
./build/wasmlight compile <module.wasm> -o <executable> [--target <triple>] [--connector <file.wlc>]... [--dir GUEST=HOST]... [--env KEY=VALUE]...  # native WASI executable (ADR-0015); catalog or sibling wasmlight-shell; never a `.waot`/JIT/interpreter fallback; --dir/--env embed an immutable capability set (env values are visible, not secrets)
./build/wasmlight-shell [<payload.wshl> [guest-args...]]  # interpreter-free runtime-shell template
./build/wasmspec [--tier=interp|jit|aot] <script.wast|dir>...  # run .wast conformance scripts (assemble, validate, execute) in a chosen tier
./build/wasmbench                          # component benchmarks (measurement only)
instantfpc -Fusource/units -Fisource/units scripts/pack-release.pas --compiler ./build/wasmlight --out dist (--shell TRIPLE=PATH... | --catalog DIR | --synthesize-catalog)  # pack one host archive (host-arch Linux + macOS shells) + checksums line
instantfpc -Fusource/units -Fisource/units scripts/verify-archive.pas --archive FILE --checksums FILE [--require-compile] [--complete-set]  # verify layout, checksums, packed compiler; on its own host, native compile+run and cross-OS emission structure
```

## Checking the spec

`.mcp.json` wires up [wasm-mcp](https://github.com/xyzzylabs/wasm-mcp), a
read-only MCP server serving the WebAssembly core, js-api, and web-api
specs from a pinned upstream commit. **Use it instead of recalling spec
behaviour** — [DEFINITION_OF_READY.md](DEFINITION_OF_READY.md) requires
claimed WebAssembly behaviour to be checked against the spec text and the
section cited, and this is how you do that without leaving the repo.

- `spec_version` first when you are going to cite something — it reports
  the pinned commit, which is what makes a citation reproducible.
- `instruction_get` / `instruction_search` for opcodes, stack signatures,
  and trap conditions; `type_get` for value types and type forms;
  `section_get` / `spec_search` for clause prose and anchors;
  `proposal_list` for proposal phases.

It never executes WebAssembly and never reaches the network at request
time, so its answers are data, not a second implementation to trust —
they still belong in a test.

## Code Organization

| Path | Role |
| --- | --- |
| `source/units/` | Library units, grouped by layer in [Library units by layer](#library-units-by-layer) below |
| `source/apps/` | Programs: `wasmlight` (CLI — `inspect` / `validate` / `run` [+ `--aot` / `--no-aot`] / `aot` / `compile`), `wasmlight-shell` (interpreter-free runtime-shell template), `wasmbench` (benchmarks), `wasmspec` (.wast conformance harness, `--tier=interp, jit, or aot`) |
| `scripts/` | InstantFPC automation (`stamp-version.pas`, `pack-release.pas`, `verify-archive.pas`) |
| `tests/fixtures/` | Real toolchain-compiled `.wasm` cross-check corpus (committed; regenerate with `regenerate.sh`) |
| `tests/spec/` | The upstream conformance harness lands here |
| `docs/` | Architecture, quick start, tooling, code style, build system, testing, deployment, roadmap, ADRs, design contracts (`docs/design/`) |

### Library units by layer

- **Decode and validation:** `Wasm.Core` (vocabulary + errors), `Wasm.Target` (host-independent 64-bit Unix triples and ABI descriptors), `Wasm.Binary` (bounds-checked reader, LEB128), `Wasm.Module` (decoded model), `Wasm.Decoder` + `Wasm.Decoder.*` (Common/Types/Entities/Segments/Expr — binary → model, all section bodies), `Wasm.Ir` (register IR data structures + disassembler; depends on `Wasm.Core` alone), `Wasm.Validator` (`ValidateModule`: module-shape rules, phase order, IR assembly) + `Wasm.Validator.Types` (type-section validity, canonicalisation, matching), `Wasm.Validator.Const` (constant expressions), `Wasm.Validator.Body` (the fused decode/type-check/emit body walk)
- **Runtime:** `Wasm.Runtime.Values` (the untagged value slot + reference encoding), `Wasm.Runtime.Traps` (trap vocabulary, fault handler, per-invocation trampoline), `Wasm.Runtime.Memory` (linear memory + the access chokepoint), `Wasm.Runtime.Store` (engine type table, store, instances), `Wasm.Runtime.Instantiate` (const-expr evaluator + instantiation sequence), `Wasm.Runtime.Gc` (precise non-moving mark-sweep collector, including GC-managed `exn` exception objects with a traced payload)
- **Interpreter tier:** interpreter tier `Wasm.Interp` (explicit-frame dispatch over the IR, including `throw` / `throw_ref` / `try_table` by explicit activation-stack unwind) + `Wasm.Interp.Numeric` (bit-exact numeric leaf functions) + `Wasm.Interp.Vector` (bit-exact `v128` vector leaf functions)
- **Compiling tiers and AOT:** two compiling tiers over the same seam (64-bit UNIX only) — the baseline JIT `Wasm.Jit` (the driver + per-store code cache + the `JitCanCompile` scope fence) over `Wasm.Jit.CodeBuffer` (W^X exec memory, emission, label/patch map) and the two backends `Wasm.Jit.Arm64` + `Wasm.Jit.X64` (per-op native codegen, position-independent; x64 compile-time planning the driver hands off — the xmm cache plan and inline `struct.new` shapes — lives in `Wasm.Jit.X64.Plan`, and the native-leaf ABI planning — which functions take the lightweight leaf entry, which call sites use it, and their operand forwarding — in `Wasm.Jit.X64.Leaf`), which share memory/GC instruction bodies in `Wasm.Jit.Runtime` and vector bodies in `Wasm.Jit.Vector`, and the AOT layer `Wasm.Aot` (`AotCompileModule` over every function → serialize → re-validate-and-wire on load) + `Wasm.Aot.Artifact` (`.waot` read/write, module hash, self-checksum, the arch/IR-version/ABI-fingerprint guards), and `Wasm.Native.Payload` (the embedded native-executable payload: versioned header, section directory, checksums, and required module/code/connector-plan/capability-set records)
- **Runtime-shell packaging:** Linux ELF runtime-shell packager `Wasm.Package.Elf` (append an opaque payload and a trailer onto an `aarch64-linux` or `x86_64-linux` template with no host linker); Mach-O runtime-shell packager `Wasm.MachO` (thin `aarch64-darwin` / `x86_64-darwin` templates, `__WSHL,__payload` placement, linker-style ad-hoc signatures) + `Wasm.Sha256` (FIPS 180-4 page hashes for that CodeDirectory; FPC 3.2.2 has no SHA-256 unit)
- **Text format:** wat text-format assembler `Wasm.Wat.Numbers` (numeric-literal text → exact bits), `Wasm.Wat.Lexer` (strict classified tokenizer for module text), `Wasm.Wat.Emit` (binary emitter: canonical LEB128, encoders, section backpatching), `Wasm.Wat.Opcodes` (mnemonic → opcode/immediate/alignment table), `Wasm.Wat.Names` (identifier/label resolution, implicit-typeuse dedup), `Wasm.Wat.Assembler` (module text + `(module quote …)` → bytes into the shipped decode/validate path)
- **Conformance harness:** conformance harness `Wasm.Wast` (.wast lexer/parser/classifier), `Wasm.Wast.Values` (assertion argument/result parser + matcher), `Wasm.Wast.Runner` (assembles text modules, decodes, validates, instantiates, and executes assertions through the interpreter)
- **Embedding and WASI host:** `Wasm.Engine` (the host-facing facade over the runtime: load/link/instantiate/call, guest-memory read/write through the chokepoint, host-root registration for HOST-1, the typed `TWasmLinker`, and the `EWasmExit` clean-exit class), `Wasm.Connector.Memory` (connector copy-in/out/inout, scoped borrows through the chokepoint, and opaque-handle tables), `Wasm.Connector.Callbacks` (target-ABI cdecl thunks with retained/scoped/queued lifetimes; guest failures stay at the thunk and rethrow on Pascal ground; bind/off-thread rejects are `EWasmCallbackError`), `Wasm.Wasi` (the deny-by-default WASI preview1 host module — args/env/clock/CSPRNG-random/stdio + wave-2 filesystem behind preopen containment) + `Wasm.Wasi.Types` (errno/filetype/rights/oflags/fdflags/clockid/whence witx constants) + `Wasm.Wasi.Memory` (bounds-checked guest-memory marshalling for the host functions), and `Wasm.Run` (the testable core of `wasmlight run`: decode/validate → link deny-by-default → run `_start` → map the outcome to a process exit code)
- **Compile:** `Wasm.Compile.Capabilities` (the immutable compiled WASI capability set: directories, environment, and guest-argv policy; relative host paths resolve from the executable directory; the versioned capability-set section encoding with a strict decoder; `CompiledGuestArgv`, the one argv builder `run` and compiled executables share), `Wasm.Compile.Catalog` (installed runtime-shell discovery and deterministic target selection), `Wasm.Distro` (the release-archive contract: host/target names, archive layout, MANIFEST, checksum-file syntax, and ELF/Mach-O structural recognition for same-architecture shells), and `Wasm.Compile` (the testable core of `wasmlight compile`: `--target` / `--connector` / `--dir` / `--env` / `-o`, WASI as a built-in, strict AOT, native-executable payload, ELF/Mach-O packaging onto a catalog or host-sibling shell; never a `.waot`/JIT/interpreter fallback)
- **Compile-time connectors:** `Wasm.Connector` (`ParseConnector` and the declaration model) + `Wasm.Connector.Lexer` / `Wasm.Connector.Parser` (`.wlc` source) + `Wasm.Connector.Resolve` (unique, deny-by-default import matching, `EntryPoint` native-symbol aliasing, unused stripping) + `Wasm.Connector.Plan` (the versioned connector-plan section codec and startup re-resolve check) + `Wasm.Connector.Host` (fixed-marshalling connector host functions: scalars, buffers and borrows, opaque handles, table-0 callbacks)
- **Native C ABI and runtime shell:** 64-bit Unix C-ABI surface `Wasm.Abi` (AAPCS64 / SysV x86-64 call plans) + `Wasm.Native.Load` (application-local `.dylib`/`.so` load) + `Wasm.Native.Call` (precompiled call gates), plus the interpreter-free runtime shell `Wasm.Shell.Payload` (temporary attach/embed envelope; product format is `Wasm.Native.Payload`), `Wasm.Native` (complete-image load and trampoline invoke, no interpreter fallback), and `Wasm.Shell` (startup re-decode + re-validate + apply the embedded capability set over deny-by-default WASI + the embedded connector plan + native `_start`)

Layering is strictly bottom-up — see
[docs/architecture.md](docs/architecture.md). What is shipped today is the
decode layer, the validation layer that emits the IR, the runtime state
below the tier seam (store, instances, the memory chokepoint, the trap
path, instantiation, and the precise collector), the interpreter tier that
executes the IR, the wat text-format assembler, the `.wast` runner that
assembles, decodes, validates, instantiates, and executes over the whole
corpus, and the embedding API and WASI preview1 host surface that run that
core as real programs — `wasmlight run` executes a WASI command to a
process exit code under deny-by-default capabilities (Track F) — `wasmlight
compile` emits an interpreter-free WASI native executable for the host's
architecture on both 64-bit UNIX operating systems (emitting every target
from every host is [#148](https://github.com/frostney/wasmlight/issues/148),
[ADR-0019](docs/adr/0019-cross-architecture-emission-follows-0-2-0.md)) — and both
compiling tiers behind the seam: the baseline JIT (Track I) and the AOT
compiler (Track J), two backends (aarch64 + x86-64) on a 64-bit UNIX host,
each proven byte-identical to the interpreter over the corpus. **The whole
roadmap A–J is delivered**; nothing in v1 is staged. What
[docs/roadmap.md](docs/roadmap.md) still lists as future is *beyond* v1
(threads, the Component Model), broader optimizing-compiler work, or
cross-platform CI validation — never a missing behaviour. Do not document
an unbuilt layer as if it exists, and do not re-describe a shipped one as
staged. `$FD` vector support is shipped end to end
(Track G): the validator types the `$FD` space, the assembler emits the
vector text forms, the interpreter's `Wasm.Interp.Vector` executes them,
and the harness judges SIMD per lane. **Exception handling is shipped end
to end (Track H):** the validator emits `try_table`'s handler tables and
the interpreter executes `throw` / `throw_ref` / `try_table` by an
explicit unwind over the activation stack, matching handlers by tag
store-address; `assert_exception` is judged and the harness's `STAGED`
column is now **0**. With Track H the interpreter executes **all of core
wasm 3.0** — nothing is staged. The one exception encoding out of scope is
the legacy `try`/`catch`/`delegate`/`rethrow` form (`testsuite/legacy/`,
not in 3.0); do not describe it as a gap to close. And the error-message
prefixes: those reachable through decode, validation, the assembler, and
the interpreter's traps are corpus-confirmed by `wasmspec`, while any
prefix no shipped path reaches yet still carries an `UNCONFIRMED` marker.

## Testing

- `lwpt test` discovers `source/units/*.Test.pas`; tests are co-located
  with the unit they cover and must keep providing regression value.
- Malformed-input cases are spelled as literal bytes next to the
  assertion, not loaded from fixtures — the defect should be readable in
  the test.
- The upstream WebAssembly spec testsuite is the external conformance net
  and is wired up through `build/wasmspec` (Track C's runner): it assembles
  text modules, decodes, validates, instantiates, and executes
  `assert_return` / `assert_trap` / `invoke` / `assert_exhaustion` /
  `assert_exception` through the interpreter — SIMD judged per lane (Track
  G) and exception-handling throwing judged (Track H), so the `staged`
  column is 0. The 257 pinned core scripts have no failures or skips;
  `assert_unlinkable`, the standard `spectest` host, module definitions /
  instances, and inline-module bodies are judged. Recursive residue belongs
  only to post-3.0 proposals, testsuite-local custom directives, and the
  explicitly out-of-scope legacy exception encoding. See
  [docs/testing.md](docs/testing.md) for the measured tallies.
- Two framework gotchas, both already worked around in the existing
  suites: FPC will not parse a generic call (`Expect<T>(...)`) as the lone
  statement of an `on ... do`, and the runner fails any test that records
  no assertion — so assert the outcome rather than only calling `Fail` on
  the bad path.
- Nothing in the test stack touches the external network.

## Safety / Boundaries

- Never commit generated state: `build/`, `.lwpt/tmp/`,
  `.lwpt/install.lock`.
- Benchmarks (`wasmbench`) are measurement tools; never wire their numbers
  into CI assertions.
- Edit shared instructions in `AGENTS.md`; `CLAUDE.md` contains only `@AGENTS.md`.

<!-- lwpt:agents:begin -->

## `lwpt` command reference

Generated by `lwpt agents` from the toolkit's command registry and this project's manifest. Everything between the `lwpt:agents` markers is machine-written: edit outside the markers only, regenerate with `lwpt agents`, verify with `lwpt agents --check`. Run `lwpt <command> --help` for the same reference in a terminal.

### Subcommands

- `lwpt install [--frozen] [--offline] [--accept-moved-tags] [--silent]` — Resolve and fetch dependencies
  - `--frozen` — Verify the lockfile and committed state without network access; never update them
  - `--offline` — Restore locked dependency state without network access
  - `--accept-moved-tags` — Re-pin locked tags that now point at a different commit (after review)
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt add <source[@version]> [--name <name>] [--silent]` — Add a dependency to the manifest and install it
  - `--name=<value>` — Dependency name in the manifest (default: the source's last path segment)
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt remove <name> [<name>...] [--silent]` — Remove dependencies from the manifest and prune their modules
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt outdated [--json] [--silent]` — Compare locked git-host dependencies to advertised tags
  - `--json` — Emit a machine-readable report of each compared dependency
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt update [name ...] [--silent]` — Bump constraints and reinstall newer git-host dependencies
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt build [entry...] [--mode dev|release] [--clean] [--jobs N] [--verbose] [--no-cache] [--silent]` — Compile manifest build entries
  - `--mode=<value>` — Build mode: dev (default) or release
  - `--clean` — Force a full rebuild in fresh private staging
  - `--jobs=<N>` — Maximum concurrent build entries (default: machine budget)
  - `--verbose` — Replay successful build-entry logs
  - `--no-cache` — Compile without reading or writing reusable build results
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt format [--check] [--silent]` — Format uses-clauses and identifiers
  - `--check` — Report files needing formatting without rewriting; exit 1 if any
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt duplication [--json] [--silent]` — Report manifest-scoped Pascal token clones
  - `--json` — Emit the deterministic machine-readable analysis envelope
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt test [selector...] [--jobs N] [--bail N] [--verbose] [--inventory] [--no-cache] [--silent]` — Discover and run *.Test.pas files
  - `--jobs=<N>` — Maximum concurrent test programs (default: shared machine budget)
  - `--bail=<N>` — Stop after N compile or runtime failures; 0 runs the full queue
  - `--verbose` — Replay successful test logs
  - `--inventory` — Emit registered suites and cases as deterministic JSON without running tests
  - `--no-cache` — Compile without reading or writing reusable test executables
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt repair [--silent]` — Recover project and shared-cache residue and upgrade a v3 lockfile to v4
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt registry <init|sync|verify|rotate-key|publish|issue-token|revoke-token|serve> [<archive>] [--data-dir <path>] [configuration options] [--silent]` — Initialize, synchronize, verify, rotate keys, publish, manage publication tokens or serve a self-hosted registry
  - `--data-dir=<value>` — Registry data directory (default: .lwpt/registry)
  - `--identity=<value>` — Stable canonical HTTPS origin identity (init only)
  - `--base-url=<value>` — Canonical public base URL (init only; default: http://localhost:8080)
  - `--listen=<value>` — Listen address (init only; default: localhost)
  - `--port=<N>` — Listen port (init only; default: 8080)
  - `--tls-pkcs12=<value>` — PKCS#12 identity path required by HTTPS (init only)
  - `--tls-password-env=<value>` — Environment variable containing the PKCS#12 password (init only)
  - `--role=<value>` — Registry role: origin (default) or mirror (init only)
  - `--upstream=<value>` — Canonical upstream base URL (required for mirror init)
  - `--key-id=<value>` — Pinned origin root Ed25519 key ID (required for mirror init and publish)
  - `--public-key=<value>` — Pinned origin root public key in hex: encoding (required for mirror init and publish)
  - `--from-key=<value>` — Expected current signing key ID (required for rotate-key; guards retries)
  - `--max-store-bytes=<value>` — Mirror data-directory byte budget (mirror init only; default: 34359738368)
  - `--max-sync-bytes=<value>` — Bytes one mirror synchronization may add (mirror init only; default: 8589934592)
  - `--packages=<value>` — Comma-separated package names, `name*` prefixes, or `*` the token may use (issue-token only)
  - `--actions=<value>` — Token actions: publish, yank, or publish,yank (issue-token only; default: publish)
  - `--expires-days=<value>` — Token lifetime in days, 1 to 365 (issue-token only; default: 90)
  - `--label=<value>` — Printable token label shown by verify (issue-token only)
  - `--token-id=<value>` — ID of the token to revoke (revoke-token only)
  - `--origin=<value>` — Origin contact base URL to publish to (publish only; the archive path follows publish)
  - `--token-env=<value>` — Environment variable holding the publication token (publish only; default: LWPT_REGISTRY_TOKEN)
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt init [--yes] [--force] [--adopt] [--silent]` — Scaffold a new LWPT project or adopt an existing manifest
  - `--yes` — Skip prompts and use defaults derived from the directory name
  - `--force` — Overwrite an existing lwpt.toml without asking
  - `--adopt` — Fill in missing scaffold around an existing manifest without modifying it
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt run <task-name> | <subcommand> [subcommand-args...] [--silent]` — Invoke a user-declared run task (or a built-in subcommand by name)
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt health [--json] [--hotspots] [--silent]` — Report Pascal complexity and optional Git hotspots
  - `--json` — Write the deterministic machine-readable report
  - `--hotspots` — Enrich complexity with the latest 100 commits of local Git churn
  - `--silent` — Suppress ordinary output and emit only the final command result
- `lwpt agents [--check] [--silent]` — Write or verify the agent-facing command reference in AGENTS.md
  - `--check` — Verify the AGENTS.md block matches the current command surface; exit 1 when stale
  - `--silent` — Suppress ordinary output and emit only the final command result

### Run tasks

- `lwpt run wasi-testsuite` — command: `python3`; args: [0]=`tools/wasi-testsuite/run.py`

### Manifest schema

Generated from the same immutable structural registry used by manifest validation. Domain-specific syntax and cross-field rules remain in the parser; see the project documentation for those details.

- `[package]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Package identity and Pascal unit roots.
  - `name`: string; optional; default: `unnamed`; invalid values are ignored as absent. Package name; the legacy root name fallback still warns.
  - `version`: string; optional; default: `0.0.0`; invalid values are ignored as absent. Package version.
  - `units`: array of strings; optional; default: `empty`; invalid values and items are skipped. Pascal unit-root paths.
- `[dependencies]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Named dependency declarations.
  - `<name>`: string or table; optional; other values retain legacy handling. Bare `<source>@<version>` shorthand or an inline table.
- `[dependencies].<name>` — string or inline table; all manifests; other values retain legacy handling; unknown keys are ignored. A source shorthand or expanded dependency declaration.
  - `source`: string; required; invalid values are errors. `owner/repo` (GitHub), `<host>:owner/repo` (built-in or custom host), an HTTPS tarball, a local path, `workspace:<version>`, or `registry:[<alias>/]<package>`.
  - `version`: string; optional; default: `none`; invalid values are ignored as absent. Version range, exact version, SHA, or tag.
  - `include`: array of strings; optional; default: `all files`; invalid values and items are skipped. Post-extraction include globs.
  - `exclude`: array of strings; optional; default: `none`; invalid values and items are skipped. Post-extraction exclude globs.
  - `repo`: retired; optional; invalid values are errors. Retired; any declaration is an error.
  - `ref`: retired; optional; invalid values are errors. Retired; any declaration is an error.
  - `tag`: retired; optional; invalid values are errors. Retired; any declaration is an error.
  - `asset`: retired; optional; invalid values are errors. Retired; any declaration is an error.
  - `path`: retired; optional; invalid values are errors. Retired; any declaration is an error.
  - `subdir`: retired; optional; invalid values are errors. Retired; use include globs.
- `[sources]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Named custom Git-host URL templates.
  - `<name>`: table; optional; invalid values are ignored as absent. One custom source declaration.
- `[sources].<name>` — inline table; all manifests; invalid values are ignored as absent; unknown keys are ignored. One custom Git-host source.
  - `archive`: string; required; invalid values are errors. HTTPS archive template containing {user}, {repository}, and {ref}.
  - `git`: string; required; invalid values are errors. HTTPS smart-HTTP template containing {user} and {repository}.
- `[registries]` — table; root manifest only; invalid values are errors; unknown keys are ignored. Registry origins that `registry:` dependencies resolve through (ADR-0051).
  - `default`: string; optional; default: `the only declared registry`; invalid values are errors. Alias used by `registry:<package>`; the alias `default` is reserved.
  - `<alias>`: table; optional; invalid values are errors. One registry declaration.
- `[registries].<alias>` — table; root manifest only; invalid values are errors; unknown keys are errors. One registry origin: identity, pinned root key, and ordered contacts.
  - `identity`: string; optional; default: `advertised by the contacts, then locked`; invalid values are errors. Canonical HTTPS origin identity.
  - `key-id`: string; required; invalid values are errors. Pinned Ed25519 root key ID (`ed25519:<sha256 of the key>`).
  - `public-key`: string; required; invalid values are errors. Pinned Ed25519 root public key (`hex:<64 hex digits>`).
  - `origin`: string; conditional; default: `identity`; invalid values are errors. Origin contact URL; required when identity is omitted.
  - `mirrors`: array of strings; optional; default: `empty`; invalid values are errors. Mirror contact URLs, tried in order before the origin.
- `[workspaces]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Workspace discovery globs.
  - `include`: array of strings; optional; default: `empty`; invalid values and items are skipped. Workspace discovery globs.
  - `exclude`: array of strings; optional; default: `empty`; invalid values and items are skipped. Workspace exclusion globs.
- `[build]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Single-entry shorthand or named build entries.
  - `<name>`: string or table; optional; other values retain legacy handling. Named entry; build.source enables single-entry shorthand.
- `[build].<name>` — string or table; all manifests; other values retain legacy handling; unknown keys are ignored. One compiler-neutral build entry.
  - `source`: string; conditional; invalid values are ignored as absent. Compiler entry-point path.
  - `output`: string; optional; default: `source path without extension; shorthand: build/<package name>`; invalid values are ignored as absent. Published executable path.
  - `depends`: array of strings; optional; default: `empty`; invalid values are errors. Prerequisite build-entry names.
  - `flags`: array of strings; optional; default: `empty`; root manifest only; invalid values are errors. Ordered compiler-driver arguments.
  - `compiler`: string; optional; default: `[compiler].default`; root manifest only; invalid values are errors. Named compiler-profile override.
  - `target`: table; optional; default: `compiler native target`; root manifest only; invalid values are errors. Explicit target tuple.
  - `prebuild`: table; optional; default: `empty`; invalid values are ignored as absent. Per-entry prebuild command map.
  - `postbuild`: table; optional; default: `empty`; invalid values are ignored as absent. Per-entry postbuild command map.
- `[build].<name>.target` — table; root manifest only; invalid values are errors; unknown keys are errors. An explicit complete compiler target tuple.
  - `os`: string; required; invalid values are errors. Target operating system.
  - `architecture`: string; required; invalid values are errors. Target architecture.
  - `abi`: string; optional; default: `empty`; invalid values are errors. Optional target ABI.
  - `environment`: string; optional; default: `empty`; invalid values are errors. Optional target execution environment.
- `[compiler]` — table; root manifest only; invalid values are errors; unknown keys are ignored. Root-owned compiler profile selection.
  - `default`: string; optional; default: `host default`; invalid values are errors. Default profile name.
  - `profiles`: table; optional; default: `empty`; invalid values are errors. Named compiler-profile map.
- `[compiler.profiles].<name>` — table; root manifest only; invalid values are errors; unknown keys are ignored. One built-in or external compiler profile.
  - `driver`: string; required; invalid values are errors. Built-in or external driver identity.
  - `command`: string; optional; default: `driver default`; invalid values are errors. Direct compiler command.
  - `args`: array of strings; optional; default: `empty`; invalid values are errors. Ordered command arguments.
  - `version`: string; optional; default: `*`; invalid values are errors. Compiler version constraint.
  - `executable`: retired; optional; invalid values are errors. Retired; use command and args.
  - `script`: retired; optional; invalid values are errors. Retired; use command and args.
- `[version]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Generated version-include settings.
  - `output`: string; optional; default: `empty`; invalid values are ignored as absent. Generated include path.
  - `prefix`: string; optional; default: `BAKED`; invalid values are ignored as absent. Generated constant prefix.
- `[lwpt]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Toolkit-state path overrides.
  - `modules-dir`: string; optional; default: `toolkit default`; invalid values are ignored as absent. Installed-module directory override.
  - `archives-dir`: string; optional; default: `toolkit default`; invalid values are ignored as absent. Archive-cache directory override.
  - `tmp-dir`: string; optional; default: `toolkit default`; invalid values are ignored as absent. Private temporary directory override.
  - `sessions-dir`: string; optional; default: `toolkit default`; invalid values are ignored as absent. Private compiler-session directory override.
  - `cfg-file`: string; optional; default: `toolkit default`; invalid values are ignored as absent. Compiler response-file override.
- `[format]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Formatter scope additions and subtractions.
  - `include`: array of strings; optional; default: `empty`; invalid values and items are skipped. Formatter-scope additions.
  - `exclude`: array of strings; optional; default: `empty`; invalid values and items are skipped. Formatter-scope subtraction.
- `[analysis]` — table; all manifests; invalid values are errors; unknown keys are ignored. Shared Pascal analysis source scope.
  - `include`: array of strings; optional; default: `empty`; invalid values are errors. Analysis-scope additions.
  - `exclude`: array of strings; optional; default: `empty`; invalid values are errors. Analysis-scope subtraction.
- `[health]` — table; all manifests; invalid values are errors; unknown keys are errors. Optional complexity and hotspot limits.
  - `max-routine-cyclomatic`: integer; optional; default: `unset`; invalid values are errors. Non-negative routine cyclomatic limit.
  - `max-routine-cognitive`: integer; optional; default: `unset`; invalid values are errors. Non-negative routine cognitive limit.
  - `max-file-cyclomatic`: integer; optional; default: `unset`; invalid values are errors. Non-negative file cyclomatic limit.
  - `max-file-cognitive`: integer; optional; default: `unset`; invalid values are errors. Non-negative file cognitive limit.
  - `max-hotspot-score`: integer; optional; default: `unset`; invalid values are errors. Integer hotspot limit from 0 to 100.
- `[duplication]` — table; all manifests; invalid values are errors; unknown keys are ignored. Token-clone floor and optional percentage limit.
  - `minimum-tokens`: integer; optional; default: `100`; invalid values are errors. Clone floor; minimum accepted value is 25.
  - `maximum-percent`: integer; optional; default: `unset`; invalid values are errors. Integer duplication limit from 0 to 100.
- `[test]` — table; all manifests; invalid values are ignored as absent; unknown keys are ignored. Test compiler and scheduler policy.
  - `bail`: integer; optional; default: `0`; invalid values are errors. Non-negative failure count; zero runs the full queue.
  - `flags`: array of strings; optional; default: `empty`; root manifest only; invalid values are errors. Ordered test compiler arguments.
- `[preinstall] / [postinstall] / [prebuild] / [postbuild] / [pretest] / [posttest]` — table; root manifest only; invalid values are ignored as absent; unknown keys are ignored. Root lifecycle command maps.
  - `<name>`: string or table; optional; invalid values are errors. One lifecycle hook.
- `<hook entry>` — string or inline table; all manifests; invalid values are errors; unknown keys are errors. A direct command with optional staleness gating.
  - `command`: string; required; invalid values are errors. Direct child-process command.
  - `args`: array of strings; optional; default: `empty`; invalid values are errors. Ordered command arguments.
  - `inputs`: array of strings; conditional; default: `empty`; invalid values are errors. Non-empty staleness input globs.
  - `output`: string; conditional; default: `empty`; invalid values are errors. Staleness output, paired with inputs.
  - `script`: retired; optional; invalid values are errors. Retired; use command and args.
- `[<task-name>]` — table; root manifest only; invalid values are errors; unknown keys are errors. An otherwise-unknown top-level section carrying command.
  - `command`: string; required; invalid values are errors. Direct child-process command.
  - `args`: array of strings; optional; default: `empty`; invalid values are errors. Ordered command arguments.
  - `inputs`: array of strings; conditional; default: `empty`; invalid values are errors. Non-empty staleness input globs.
  - `output`: string; conditional; default: `empty`; invalid values are errors. Staleness output, paired with inputs.
  - `script`: retired; optional; invalid values are errors. Retired; use command and args.

<!-- lwpt:agents:end -->

<!-- known-good-route:agents:begin -->

## Agent skills

Generated from the `metadata.agents-role` and `metadata.agents-text` of the skills installed in `.agents/skills`. Edit outside the `known-good-route:agents` markers only.

Delivery (`ORCHESTRATION.md`): entry points that develop, review, test or publish a change continue through `/deliver` to the `merged` endpoint. A defaulted setting gives way to a default stated in the person's standing global agent instructions.

- Always apply `agent-writing`: Write replies, reports, PR and issue text, and docs that give the answer first, in plain words, define or drop any label the reader has not seen, and keep the evidence; a correction re-runs its check first.
- Start with `/code-review`: Review a PR, branch, or worktree for evidence-backed findings.
- Start with `/codebase-audit`: Audit a repository or subsystem for systemic engineering risks.
- Start with `/create-issue`: File a project-aligned GitHub issue from a short description.
- Start with `/create-pr`: Publish the current change as a pull request and bring it to ready for review.
- Start with `/create-release`: Prepare or publish a release through the repository's release workflow.
- Start with `/deliver`: Carry one feature, bug, issue, branch, or PR to its verified delivery endpoint.
- Start with `/implement`: Develop an issue or idea until its requirements are verified.
- Start with `/milestone-rush`: Complete one confirmed milestone, from its work items to its release.
- Start with `/roadmap-review`: Turn current project evidence into a verified version plan.
- Start with `/run-retro`: Review a workstream and agree process improvements.
- Start with `/test-against-spec`: Test a change against its requirements through the real interface.
- Start with `/update-pr`: Push new changes to an existing pull request and refresh its metadata.

<!-- known-good-route:agents:end -->
