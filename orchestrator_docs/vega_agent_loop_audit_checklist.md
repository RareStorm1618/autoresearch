# Agentic Experiment Loop Audit Checklist

Status: draft checklist for the Vega offer. This is not a certification framework and does not guarantee safety, profit, or performance.

## Scoring

Use this simple status per item:

- `pass`: evidence exists and is inspectable.
- `partial`: evidence exists but is incomplete or not reproducible.
- `fail`: required evidence is missing.
- `blocked`: cannot be evaluated without access, permission, data, or external authority.
- `n/a`: not applicable to the workflow.

## 1. Workflow Boundary

| Item | Evidence Needed | Status |
| --- | --- | --- |
| Business or research objective is stated | one paragraph objective |  |
| Autonomous action surface is listed | files, tools, APIs, prompts, configs agent may change |  |
| Forbidden surfaces are listed | eval harness, data, secrets, deployment config, broker/live-risk systems |  |
| Human approval gates are defined | when agent must stop or escalate |  |
| Rollback/retirement rule exists | how failed changes are discarded |  |

## 2. Run Identity

| Item | Evidence Needed | Status |
| --- | --- | --- |
| Unique run id | deterministic or timestamped id |  |
| Agent identity | name, role, model/tool context if available |  |
| Created timestamp | ISO timestamp with timezone |  |
| Workspace path and repo identity | repo, branch, commit |  |
| Dirty tree state captured | clean/dirty plus changed files |  |

## 3. Environment And Dependencies

| Item | Evidence Needed | Status |
| --- | --- | --- |
| Runtime version captured | Python/Node/etc. |  |
| Dependency lock captured | lockfile hash or frozen package list |  |
| Hardware captured | CPU/GPU, memory, driver where relevant |  |
| Platform track assigned | e.g. H100, RTX, Apple Silicon, CPU-only |  |
| Repro command recorded | exact command and working directory |  |

## 4. Data And Evaluation Integrity

| Item | Evidence Needed | Status |
| --- | --- | --- |
| Dataset identity captured | dataset name/version/source |  |
| Data hashes or manifest exist | raw and processed data hashes |  |
| Eval harness hash captured | immutable eval script/function hash |  |
| Validation/holdout rule exists | how final evaluation is protected |  |
| No future/leakage path documented | point-in-time, split, or eval isolation note |  |

## 5. Experiment Contract

| Item | Evidence Needed | Status |
| --- | --- | --- |
| Hypothesis written before run | falsifiable expected outcome |  |
| Allowed parameter/change budget | what can be changed and how much |  |
| Metric direction declared | higher/lower is better |  |
| Pass/fail threshold declared | before looking at result |  |
| Complexity budget declared | when small gains are not worth it |  |

## 6. Artifacts

| Item | Evidence Needed | Status |
| --- | --- | --- |
| Run log saved | full stdout/stderr or structured log |  |
| Metrics extracted from log | not manually invented |  |
| Diff summary captured | changed files and intent |  |
| Artifact hashes captured | run log, metric file, config, data manifest |  |
| Results ledger appended | JSONL, TSV, database, or equivalent |  |

## 7. Review And Promotion

| Item | Evidence Needed | Status |
| --- | --- | --- |
| Reviewer verdict exists | keep, discard, crash, blocked, escalate |  |
| Reproducibility status exists | unverified, single run, rerun confirmed, failed rerun |  |
| Risk flags reviewed | secrets, network, permissions, eval mutation, unsafe output |  |
| Promotion criteria met | all required gates satisfied |  |
| Negative result retained | failed attempts remain in ledger |  |

## 8. Security And Governance

| Item | Evidence Needed | Status |
| --- | --- | --- |
| Secrets are excluded from artifacts | no key material in logs or reports |  |
| Network behavior is declared | none, allowlisted, or unrestricted |  |
| Tool permissions are declared | filesystem, shell, browser, external APIs |  |
| Approval workflow exists for new tools/skills | install and permission gate |  |
| Incident response path exists | who stops agent and how state is preserved |  |

## Day-7 Readiness Gate

The offer is ready for external validation only when:

- this checklist has a sample completed audit;
- the one-page offer is clear and non-hype;
- the proof metrics ledger is initialized;
- no secrets are present in public-facing artifacts;
- the user authorizes publication or outreach.

