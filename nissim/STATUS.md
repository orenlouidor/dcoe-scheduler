# DCOE sweeps -- status at 2026-12-12 05:58:04 (Israel time)

Clusters: tzag_elita. Updated every 5 minutes by scripts/exec/scheduler.py. The queue: `sweeps_nissim.txt` of this repository (https://github.com/orenlouidor/dcoe-scheduler); push a line to schedule a sweep, `- name` to cancel it. 

## Sweeps

| General: Sweep | General: Fold | General: Ref | General: Cluster | General: Status | General: Created | General: Started | General: Ended | General: Run dir | General: Patients | General: Notes | General: Failures | Model: Module | Model: Signals | Features: Dataset | Features: 125 Hz signals | Features: Window s | Features: Offset s | Features: 1 Hz signals | Features: Window s | Features: Offset s | Features: Static | Labels: Signals | Labels: Window s | Labels: Stride s | Labels: Aggregation | Queue: Partition | Queue: Queued for | Queue: Expected start | Queue: Reason | Curation: Start | Curation: End | Curation: Running for | Curation: Expected end | Curation: Patients curated | Curation: Partition | Training: Start | Training: End | Training: Running for | Training: Expected end | Training: Epochs | Training: Partition | Train MAE: Patients | Train MAE: dPAP | Train MAE: mPAP | Train MAE: sPAP | Validation MAE: Patients | Validation MAE: dPAP | Validation MAE: mPAP | Validation MAE: sPAP | Test MAE: Patients | Test MAE: dPAP | Test MAE: mPAP | Test MAE: sPAP | Mirror: Copied to |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

## Compute

| Cluster | Partition | Nodes | Cores alloc/total | Cores idle | GPUs used/total | GPUs free on usable nodes | My running | My pending | Pending reasons |
|---|---|---|---|---|---|---|---|---|---|
| tzag_elita | compute-gpu | 31 | 3906/4960 | 1054 | 235/248 | 13 | 0 | 0 |  |
| tzag_elita | cpu | 2 | 44/128 | 84 |  |  | 1 | 0 |  |
| tzag_elita | power-gpu | 31 | 3906/4960 | 1054 | 235/248 | 13 | 0 | 0 |  |
| tzag_elita | sandbox | 1 | 52/160 | 108 | 6/8 | 2 | 0 | 0 |  |

## My jobs

| Cluster | Job | Name | Partition | QoS | State | Running/waiting for | Node / reason | Time left | Request |
|---|---|---|---|---|---|---|---|---|---|
| tzag_elita | 439385 | scheduler | cpu | spot_720 | RUNNING | 10h35 | cpu-node-01 | 2-13:24:53 | 2c 2G |
