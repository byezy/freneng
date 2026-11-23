# freneng

[All projects](../../../WORKSPACE.md)

Project record for this tree, reviewed 19 November 2026. Git facts are from this machine at review time, taken before this file was added.

| | |
|---|---|
| Path | `~/development/tools/fren/freneng` |
| Kind | Rename toolkit |
| Stack | Rust |
| Repo | byezy/freneng |
| State | clean, in sync, 2026-01-03 |

## What it is

A file renaming engine for batch file renaming.

A file renaming engine for batch file renaming. This library provides a robust, safe, and powerful DSL for batch file renaming, suitable for use in CLI tools, GUI applications, or web backends.

Source of the description: `README.md`.

## Repository and code state

This folder is its own git repository.

- Branch: `main`
- Upstream: `origin/main`
- Remote: https://github.com/byezy/freneng.git
- Ahead / behind: 0 ahead, 0 behind
- Commits: 9
- Latest commit: 2026-01-03 `0f4cf73` Release v0.1.2: Fix ParentNotWritable false positives
- Working tree: clean

## Review

Second pass on 16 November 2026. How this was judged, and how to refresh it, is in [_workspace/review/README.md](../../../_workspace/review/README.md).

Depth for this pass: a file census, the test filenames, the README, and the git snapshot. Tests were not executed. There is no coverage percentage.

**Tests.** First-party source census: 8 source files, 8 test-like files. The count skips `node_modules`, build output, `.svelte-kit`, `third_party`, and rustdoc dumps. Shell, Markdown, and YAML are not in the source count. Runners seen: Cargo.toml. Sample test files: `audit_tests.rs`, `fs_ops_tests.rs`, `history_tests.rs`, `integration_tests.rs`.

**Code quality.** Test files are present (8 beside 8 source files). That ratio is not a coverage figure: UI and platform files inflate the source count, and a few focused tests can still cover the domain. Eight source files and eight test files. The rename engine is the tested core of the toolkit.

**Risks.** Git snapshot shows nothing more urgent than the test notes above.
