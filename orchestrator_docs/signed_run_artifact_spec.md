# Signed Run Artifact Spec

Status: draft

Purpose: define the proof bundle required before a public leaderboard submission, enterprise pilot claim, or master-orchestrator frontier promotion.

## Required Fields

```json
{
  "schema_version": "0.1",
  "run_id": "YYYYMMDD-agent-track-NNN",
  "created_at": "YYYY-MM-DDTHH:MM:SSZ",
  "agent": {
    "name": "",
    "id": "",
    "role": "worker|reviewer|master"
  },
  "workspace": {
    "repo": "",
    "branch": "",
    "commit": "",
    "dirty_tree": false
  },
  "hardware": {
    "gpu_name": "",
    "gpu_count": 1,
    "vram_gb": 0,
    "driver": "",
    "platform_track": ""
  },
  "software": {
    "python": "",
    "uv_lock_hash": "",
    "torch": "",
    "dependencies_frozen": true
  },
  "data": {
    "dataset_id": "",
    "tokenizer_hash": "",
    "train_shard_hashes": [],
    "val_shard_hashes": [],
    "eval_harness_hash": ""
  },
  "experiment": {
    "hypothesis": "",
    "changed_files": [],
    "diff_hash": "",
    "allowed_surface": ["train.py"],
    "policy_flags": []
  },
  "metrics": {
    "primary": {"name": "val_bpb", "value": 0.0, "direction": "lower_is_better"},
    "training_seconds": 0.0,
    "total_seconds": 0.0,
    "peak_vram_mb": 0.0,
    "mfu_percent": 0.0,
    "total_tokens_M": 0.0,
    "num_steps": 0,
    "num_params_M": 0.0,
    "depth": 0
  },
  "artifacts": {
    "run_log_path": "",
    "run_log_sha256": "",
    "results_tsv_path": "",
    "results_tsv_sha256": ""
  },
  "review": {
    "status": "candidate|keep|discard|crash|blocked",
    "reviewer": "",
    "complexity_score_1_5": 0,
    "reproducibility_status": "unverified|single_run|rerun_confirmed|failed_rerun",
    "notes": ""
  }
}
```

## Promotion Rule

A run can become a promoted frontier only when:

- The run has a valid artifact bundle.
- The evaluation harness and validation data are unchanged.
- The metric is extracted from the run log, not manually typed.
- The diff only touches the allowed surface.
- A reviewer signs off on complexity and reproducibility status.
- Any small metric gain is weighed against complexity cost.
