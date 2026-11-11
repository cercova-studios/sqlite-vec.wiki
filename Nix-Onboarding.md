# Optional pinned native tools with Nix

The contributor flake supplies a pinned native development environment while Make
and the existing bootstrap retain the build and verification contract. Nix is
optional: ordinary host tools and dependency bundles remain supported. The C core
does not acquire a Nix runtime dependency.

## Scope and rationale

`flake.nix` provides a compiler, Make, Git, Python, gettext, curl and unzip through
Nixpkgs `ac588ef1c914865dad517b337ea0eb9694a4021c`, with its NAR hash committed
in `flake.lock`. It declares Linux and macOS shells on aarch64 and x86_64.
Keep the lock unchanged during onboarding; maintainers update and verify it explicitly.

The shell addresses tool identity and repeatable commands. It does not promise
faster startup, hermetic project builds or isolation from dirty sources. SQLite
vendor acquisition stays explicit; CPU/SIMD selection and HTTPS trust remain host
inputs. Rust/Lance, models and Python test packages are outside this native shell.
The stable 26.05 pin preserves Intel macOS evaluation; future pin updates need
platform review.

## Use the environment

Use an isolated checkout when another contributor has dirty files. Nix must already
be installed with `nix-command` and `flakes` enabled; the project bootstrap does
not install it or modify host configuration. First entry may download toolchains.

From a fresh checkout without vendor inputs:

```sh
nix develop --no-update-lock-file --command bash scripts/vendor.sh
nix develop --no-update-lock-file --command python3 scripts/bootstrap.py
nix develop --no-update-lock-file --command python3 scripts/bootstrap.py dev --output /tmp/sqlite-vec-dev
```

Use a new output directory for every bootstrap attempt. For interactive work, run
`nix develop --no-update-lock-file` and use the existing Make targets. Before runtime
qualification, evaluate all declarations with
`nix flake check --all-systems --no-build --no-update-lock-file`.
The [maintained onboarding guide](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/docs/agent-onboarding.md#optional-pinned-tools-with-nix)
includes prerequisites and the ordinary host-tool route.

## What the original comparison showed

Two agents without prior chat context used separate Debian trixie Linux arm64
containers and the same native source revision. Both passed C-unit, KNN and FTS5
checks and independent SQL fixtures. These are single trials on an existing
macOS-hosted Podman VM, not fresh operating-system or general productivity results.

| Phase | Ordinary host tools | Nix |
| --- | ---: | ---: |
| Acquisition plus first entry/doctor | 40.523 s | 43.247 s |
| Warm doctor median, three samples | 0.195 s | 0.169 s |
| First native bootstrap | 53.881 s | 79.520 s |

There is no demonstrated speed advantage. Compiler versions differ; network,
transport and cache conditions were uncontrolled. Cold means empty container
package/Nix caches, not a cold VM, image or host. Warm entry is not a native build.
Keep Nix optional for pinned tools, without turning this timing sample into an SLA.

The comparison repaired missing vendor-tool guidance and replaced an unstable pin
that failed Intel macOS evaluation. Make and native sources were unchanged.
The [report and reproduction protocol](https://github.com/cercova-studios/sqlite-vec/blob/c8b8e2edcfe486ed008364c1ab435aa7aa9bc846/benchmarks-ann/experiments/2026-11-11-nix-onboarding/README.md)
retain inputs, exact commands, timing boundaries, failures and teardown limits.

## Independent publication review

The review integrated the six owned paths onto the published BlitzRank history in
an isolated checkout. The index conflict preserved both result rows and the newer
cleanup history. The flake and lock bytes match the original candidate.

Fresh checks passed: ten host bootstrap boundary tests, four-platform flake
evaluation and the full Linux arm64 native bootstrap. The first doctor correctly
reported only the four absent vendor files; explicit vendor setup then passed.
An independent SQL fixture checked exact distances 0, 5 and 10 and FTS membership.
All four vendor hashes matched the report, the lock hash stayed unchanged, tracked
sources stayed clean and an intentional command exit 7 propagated unchanged.

These checks validate the integrated route; they do not repeat the historical
paired timing comparison or fresh-agent trials. Runtime checking used a disposable
container without installing Nix on the Mac. The root-container fixture's disabled
Nix sandbox/build-user settings are local test configuration, not host setup advice.
The review container and newly pulled image were removed after checking; all six
original images were preserved, and the initially stopped VM was stopped again.

Actual Nix runtime qualification remains Linux arm64. Evaluation of four platform
derivations does not establish successful native builds on the other three.
Repeated onboarding trials, macOS Nix execution and full Rust/Lance/packaging
regressions remain separate work. Main, CI and ranking defaults are unchanged.

## Later CLI build repair

The timing comparison above used the old Make recipes, which built the CLI twice
and rebuilt it on incremental checks. The [native CLI repair](Native-CLI-Build)
now uses one output target and reuses unchanged CLI inputs; C-unit checks still
compile and execute. It preserves the old final binary's compiler/linker flags.
Use a fresh output directory after changing compiler flags or feature profiles.

The repair passed macOS arm64 packaging/bootstrap and native KNN/FTS checks.
It does not repeat the paired Nix timing experiment or qualify post-repair Nix
runtime on Linux. Keep the original measurements as historical results.
