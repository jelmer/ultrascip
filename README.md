# ultrascip

Generate [SCIP](https://github.com/sourcegraph/scip) indexes for a Debian
source package.

## Supported build systems

| Build system            | Indexer                                                             | Language   |
|-------------------------|---------------------------------------------------------------------|------------|
| cargo                   | [rust-analyzer](https://github.com/rust-lang/rust-analyzer)         | rust       |
| setup.py                | [pyrefly](https://pyrefly.org/)                                     | python     |
| golang                  | [scip-go](https://github.com/sourcegraph/scip-go)                   | go         |
| maven / gradle          | [scip-java](https://github.com/sourcegraph/scip-java)               | java       |
| node                    | [scip-typescript](https://github.com/sourcegraph/scip-typescript)   | typescript |
| gem                     | [scip-ruby](https://github.com/sourcegraph/scip-ruby)               | ruby       |
| cmake                   | [scip-clang](https://github.com/sourcegraph/scip-clang)             | cpp        |
| meson (C/C++)           | [scip-clang](https://github.com/sourcegraph/scip-clang)             | cpp        |
| meson (Vala)            | [scip-vala](https://github.com/jelmer/scip-vala)                    | vala       |
| make                    | [scip-clang](https://github.com/sourcegraph/scip-clang)             | cpp        |
| Makefile.PL             | [scip-perl](https://github.com/jelmer/scip-perl)                    | perl       |
| Dist::Zilla / M::B::Tiny| [scip-perl](https://github.com/jelmer/scip-perl)                    | perl       |

When two build systems in a project map to the same language, the output file
is disambiguated by appending the build system name (e.g. `cpp-meson.scip`
alongside `cpp.scip`).

Cargo projects are indexed with all cargo features enabled (rust-analyzer's
`cargo.features = "all"`), so feature-gated code is covered rather than left
to the tree-sitter pass.

Python indexing is driven by a type-checker (pyrefly), not an AST walker,
so files pyrefly cannot resolve as part of the project (test fixtures,
scripts with import errors, optional back-ends) are omitted from `python.scip`
and picked up by the tree-sitter pass instead.

## FFI companions

Where a project exposes symbols across a language boundary, an extra SCIP
index is written alongside the main one, carrying the foreign-side symbols
linked back to the native definitions. Supported bindings:

- Rust C ABI (`#[no_mangle]`, `pub extern "C" fn`) -> `rust-c-abi.scip`.
- Rust PyO3 (`#[pyfunction]`, `#[pymodule]`, `#[pyclass]`,
  `#[pymethods]`) -> `python-pyo3.scip`.
- C/C++ CPython extensions (`PyMethodDef`, `PyModuleDef`, `PyInit_*`)
  -> `python-cpython.scip`.
- C/C++ Node.js native addons (`NAPI_MODULE`, `NODE_MODULE`,
  `Nan::SetMethod`, `napi_property_descriptor`) -> `js-node-addon.scip`.
- C/C++ Ruby extensions (`rb_define_module`, `rb_define_class`,
  `rb_define_method` and friends) -> `ruby-cext.scip`.
- C/C++ JNI libraries (mangled `Java_*` exports, `JNINativeMethod`
  tables registered via `RegisterNatives`) -> `java-jni.scip`.

Each companion is produced by a standalone workspace binary
(`scip-c-abi-augment`, `scip-pyo3-augment`, `scip-c-python-augment`,
`scip-node-addon-augment`, `scip-c-ruby-augment`, `scip-jni-augment`) and
skipped silently when the source has no matching bindings.

Gradle indexing currently fails on Debian: `scip-java`'s init script uses
Gradle 4.9+ APIs but Debian ships 4.4.1. Maven works.

## Post-indexing passes

After the language indexers, several host-side tools run against the source tree:

- `debian-lsp scip` (from [debian-lsp](https://github.com/jelmer/debian-lsp))
  writes `debian.scip` covering the Debian packaging files
  (`debian/control`, `debian/rules`, ...). Skipped for trees with no
  `debian/` subdirectory. Disable with `--no-debian-lsp`.
- `makefile-lsp scip` (from
  [makefile-lsp](https://github.com/jelmer/makefile-lsp)) writes
  `makefile.scip` covering `debian/rules` plus every `Makefile`,
  `GNUmakefile`, `makefile` and `*.mk` in the tree. Skipped when none are
  found. Disable with `--no-makefile-lsp`.
- [`scip-po`](https://crates.io/crates/scip-po) writes `po.scip` covering
  GNU gettext `.po`/`.pot` translation catalogs. Skipped for trees with no
  such files. Disable with `--no-po`.
- `scip-tree-sitter` (from
  [scip-tools](https://github.com/jelmer/scip-tools)) writes
  `tree-sitter.scip` with syntax-highlighting tokens for files no language
  indexer covered, deferring to every other `.scip` in the output directory
  via `--exclude-scip`. Disable with `--no-tree-sitter`.

If a pass' tool is missing on `PATH` or exits non-zero, the run fails. Pass
the matching `--no-*` flag to skip a pass on purpose.

## Manifest

A `manifest.json` is written into the output directory alongside the indexes.
It records, per index file, what kind of producer wrote it (language indexer,
FFI companion or post-pass), the build system and indexer it came from, and
the indexer's release tag when one was downloaded during the run. Build
systems whose indexer failed are listed under `failures`; the successful
indexes are kept and the process exits non-zero. The manifest is written even
when a pass fails, describing whatever did land in the output directory.

## Usage

```
ultrascip --output-all OUT_DIR --session SESSION [--directory DIR]
          [--apt-build-deps] [--offline] [--no-debian-lsp]
          [--no-po] [--no-tree-sitter] [--debug]
```

Options:

- `--directory`, `-d` - source directory to index (default: `.`).
- `--output-all` - directory to write one `<language>.scip` per build system
  into. Created if missing.
- `--session` - session backend, e.g. `plain` or `unshare:sid`.
- `--apt-build-deps` - install the Debian source package's `Build-Depends`
  from `debian/control` via apt before indexing. Useful for indexers that
  need the build environment present (e.g. `pyrefly` reading `pyproject.toml`
  metadata and resolving imports to installed packages).
- `--offline` - isolate the session from the network. Off by default; most
  indexers need the network to install build deps, download release binaries,
  or resolve package registries.
- `--no-debian-lsp` - skip the `debian-lsp scip` pass.
- `--no-makefile-lsp` - skip the `makefile-lsp scip` pass.
- `--no-po` - skip the `scip-po` pass.
- `--no-tree-sitter` - skip the `scip-tree-sitter` pass.
- `--debug` - verbose logging.

Indexing is best-effort: a failure for one build system does not discard the
indexes already written for the others, but if any indexer fails the process
exits non-zero.

## Release-binary indexers

`scip-clang`, `scip-go`, `scip-java` and `pyrefly` are not packaged for
apt/npm/gem, so they are downloaded on demand from their GitHub releases
into the session's `/usr/local/bin`. The release tag is resolved from the
GitHub API at run time rather than pinned; set `GITHUB_TOKEN` in the
environment to raise the API rate limit from 60 to 5000 requests/hour.
