# ZeroMTTR — Demo Target Repository

This repository is the **sandbox target** used by the live demo of
[ZeroMTTR — Autonomous Incident Remediation & Human-in-the-Loop Governance](https://github.com/AdmilsonGoncalves/zeromttr).

When someone runs the public demo at **https://zeromttr.agjworks.com** in Live mode, ZeroMTTR diagnoses a real
connection-pool regression in the sample payment service and opens a **hotfix pull request here**, instead of in the
main project repository. The main repository stays untouched; this one absorbs every automated branch, commit and PR.

> Source code, documentation and issues live in the main repository:
> **https://github.com/AdmilsonGoncalves/zeromttr** · User manual: **https://docs-zeromttr.agjworks.com**

## What is in here

| Ref                         | Purpose                                                                                          |
| :-------------------------- | :----------------------------------------------------------------------------------------------- |
| `v2.14.7`                   | Healthy baseline release of `api-pagamentos-core` (`apps/target-app-demo`).                       |
| `v2.14.8`                   | Regressed release: pool reduced from 10 to 2 connections and `client.release()` removed.          |
| `release/target-v2.14.8`    | Default branch and base of every hotfix PR opened by ZeroMTTR.                                    |
| `hotfix/zeromttr-<incident>` | One branch per remediated incident, created automatically by the ZeroMTTR MCP server.           |

The regression that the pipeline finds is exactly:

```bash
git diff v2.14.7 v2.14.8 -- apps/target-app-demo/src/repositories/payment.repository.ts
```

## How a hotfix PR is produced

1. Grafana fires an alert for `api-pagamentos-core`.
2. The ZeroMTTR orchestrator correlates Prometheus, Tempo, Loki and this repository's `v2.14.7...v2.14.8` diff through
   MCP tools, with personal data masked before anything reaches the AI.
3. The MCP server creates `hotfix/zeromttr-<incident>` from `release/target-v2.14.8`, commits the patch and opens a PR.
4. **`hotfix-verify`** (GitHub Actions) installs the workspace and runs the `target-app-demo` build, typecheck and tests
   on the PR, so every hotfix arrives CI-verified.
5. The on-call engineer approves or rejects through an HMAC-signed email link. **ZeroMTTR never merges a PR on its
   own**; PRs here are left open as an audit trail of each demo run.

## Notes

- This is a demonstration repository. Its PRs are generated automatically and are not reviewed or merged.
- Only the `hotfix-verify` workflow is enabled here; the main project's CI/CD workflows are disabled.
- The content of `release/target-v2.14.8` mirrors the main repository at the time the demo scenario was created, so
  the hotfix CI can run the sample service tests.

---

Engineered by [AGJ Works](https://agjworks.com) · Licensed under the MIT License (see [LICENSE](LICENSE)).
