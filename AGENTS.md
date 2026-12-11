# AGENTS.md

Canonical header-only C++ runtime for lmscript bytecode (DSLB v6), its standard library catalog and language-neutral conformance fixtures.

- Start with `durable-memory/index.md`: purpose, architecture, build/test, gotchas, open items.
- Build and test: `make test`, `make conformance`, `make test-rest`; Python checks run in CI (`.github/workflows/ci.yml`), for example `python3 scripts/test-merge-std.py` and `python3 tests/test_std_docs.py`.
- When the std schema or `stdlib/*.schema-fragment.json` change, regenerate `docs/std.md` and `std/lmcode-std.docs.json` with `scripts/gen-std-docs.py`, and update the signature counts in `scripts/test-merge-std.py` and `tests/test_std_docs.py`.
- Never commit secrets. Do not force-push.
