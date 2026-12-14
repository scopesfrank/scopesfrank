# Test evidence

Every automated run below was executed locally with a fixed command unless noted otherwise;
the result is reproducible and bound to a commit. Per repository, the exact command, the
commit SHA, the run timestamp and the **SHA-256 of the raw log** are stored in
`docs/TEST-EVIDENCE.md` inside that repository.

## Public repositories (measured locally)

| Repository | Check | Command | Result |
|---|---|---|---|
| [teaming](https://github.com/scopesfrank/teaming) | unit/integration | `node --test` | **61 passed**, 0 failed |
| [local-rag-rbac](https://github.com/scopesfrank/local-rag-rbac) | pipeline | `pytest` via `run_tests.py` | **22 passed** |
| [hermes-governance-framework](https://github.com/scopesfrank/hermes-governance-framework) | release gates | `python compliance/gates.py` | **3 gates PASS**, 0 block |
| [devsecops-showcase](https://github.com/scopesfrank/devsecops-showcase) | CI security | GitHub Actions: Semgrep, Trivy, Checkov, gitleaks | **merge-blocking gates** |
| [ai-use-case-prioritizer](https://github.com/scopesfrank/ai-use-case-prioritizer) | unit tests | `python -m pytest` | **15 passed** |
| [ai-ops-governance](https://github.com/scopesfrank/ai-ops-governance) | unit/integration | `python -m pytest` | **41 passed** |

## Additional suites

Further automated test suites (**425** green, measured locally on 2026-12-11; 139
tests + 3 release gates in the public repositories above, **567** in total) exist
in **non-public projects** and are
documented with the same method - raw log + SHA-256 + commit SHA. These figures
come from the author's private projects and are not publicly verifiable, so the
suites are not listed here because the code is not public.

## Method / integrity

- **Reproducibility**: the exact command and the commit SHA are recorded.
- **Integrity**: the SHA-256 of the raw output log is recorded.
- **Traceability**: run timestamp + commit timestamp.
- No local paths, secrets or personal data are published (paths are sanitized).

Tool: `gen_evidence.py` - the local, read-only test runner (not part of this repository).
