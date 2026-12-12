# AGENTS.md

Canonical header-only C++ runtime for lmscript bytecode (DSLB v6), its standard library catalog and language-neutral conformance fixtures.

- Start with `durable-memory/index.md`: purpose, architecture, build/test, gotchas, open items.
- Build and test: `make test`, `make conformance`, `make test-rest`; Python checks run in CI (`.github/workflows/ci.yml`), for example `python3 scripts/test-merge-std.py` and `python3 tests/test_std_docs.py`.
- When the std schema or `stdlib/*.schema-fragment.json` change, regenerate `docs/std.md` and `std/lmcode-std.docs.json` with `scripts/gen-std-docs.py`, and update the signature counts in `scripts/test-merge-std.py` and `tests/test_std_docs.py`.
- Never commit secrets. Do not force-push.

## Relationships

```repo-map
repo: lmctl-ai/lmcode-cpp
depends_on: lmctl-ai/lmcode
tests: lmctl-ai/lmcode-c-sample, lmctl-ai/lmcode-cpp-sample, lmctl-ai/lmcode-csharp, lmctl-ai/lmcode-csharp-sample, lmctl-ai/lmcode-go, lmctl-ai/lmcode-go-sample, lmctl-ai/lmcode-java-sample, lmctl-ai/lmcode-kotlin-sample, lmctl-ai/lmcode-rust, lmctl-ai/lmcode-rust-sample, lmctl-ai/lmcode-scala-sample
# 48 dependents declare depends_on themselves (not listed)
```

