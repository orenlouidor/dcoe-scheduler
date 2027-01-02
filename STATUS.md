# DCOE sweeps -- status at 2027-01-02 13:10:03 (Israel time)

Clusters: athena, tzag_elita. Updated every 1 minutes by scripts/exec/scheduler.py. The queue: `sweeps.txt` of this repository (https://github.com/orenlouidor/dcoe-scheduler); push a line to schedule a sweep, `- name` to cancel it. 122.3 sandbox GPU-hours used since 2 Nov 2026 (the free 20 are exhausted; the rest is billed)

## Sweeps

| General: Sweep | General: Fold | General: Ref | General: Cluster | General: Status | General: Created | General: Started | General: Ended | General: Run dir | General: Patients | General: Notes | General: Failures | Model: Module | Model: Signals | Features: Dataset | Features: 125 Hz signals | Features: Window s | Features: Offset s | Features: 1 Hz signals | Features: Window s | Features: Offset s | Features: Static | Labels: Signals | Labels: Window s | Labels: Stride s | Labels: Aggregation | Queue: Partition | Queue: Queued for | Queue: Expected start | Queue: Reason | Curation: Start | Curation: End | Curation: Running for | Curation: Expected end | Curation: Patients curated | Curation: Partition | Training: Start | Training: End | Training: Running for | Training: Expected end | Training: Epochs | Training: Partition | Train MAE: Patients | Train MAE: dPAP | Train MAE: mPAP | Train MAE: sPAP | Validation MAE: Patients | Validation MAE: dPAP | Validation MAE: mPAP | Validation MAE: sPAP | Test MAE: Patients | Test MAE: dPAP | Test MAE: mPAP | Test MAE: sPAP | Mirror: Copied to |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

## Compute

| Cluster | Partition | Nodes | Cores alloc/total | Cores idle | GPUs used/total | GPUs free on usable nodes | My running | My pending | Pending reasons |
|---|---|---|---|---|---|---|---|---|---|
| athena | a100-public | 8 | 426/1024 | 598 | 63/64 | 1 | 0 | 0 |  |
| athena | b200-shared | 2 | 174/256 | 82 | 14/16 | 2 | 0 | 0 |  |
| athena | b200-sharir | 2 | 174/256 | 82 | 14/16 | 2 | 0 | 0 |  |
| athena | cpu-amd | 9 | 515/1152 | 637 | 71/72 | 1 | 2 | 1 | Nodes required for job are DOWN, DRAINED or reserved for jobs in higher priority partitions x1 |
| athena | debug | 1 | 14/128 | 114 | 1/8 | 7 | 1 | 1 | Dependency x1 |
| athena | h200-dds | 1 | 22/128 | 106 | 5/8 | 3 | 0 | 0 |  |
| athena | h200-shared | 1 | 22/128 | 106 | 5/8 | 3 | 0 | 0 |  |
| athena | l40s-benisty | 1 | 24/128 | 104 | 3/8 | 5 | 0 | 0 |  |
| athena | l40s-public | 1 | 89/128 | 39 | 8/8 | 0 | 0 | 0 |  |
| athena | l40s-shared | 2 | 113/256 | 143 | 11/16 | 5 | 0 | 0 |  |
| athena | rtx6k-shared | 2 | 198/256 | 58 | 16/16 | 0 | 0 | 0 |  |
| athena | rtx6k-shocher | 2 | 198/256 | 58 | 16/16 | 0 | 0 | 0 |  |
| tzag_elita | compute-gpu | 38 | 3660/6080 | 2420 | 256/304 | 24 | 0 | 0 |  |
| tzag_elita | cpu | 2 | 0/128 | 128 |  |  | 0 | 0 |  |
| tzag_elita | power-gpu | 38 | 3660/6080 | 2420 | 256/304 | 24 | 0 | 0 |  |
| tzag_elita | sandbox | 1 | 28/160 | 132 | 2/8 | 6 | 2 | 0 |  |

## My jobs

| Cluster | Job | Name | Partition | QoS | State | Running/waiting for | Node / reason | Time left | Request |
|---|---|---|---|---|---|---|---|---|---|
| athena | 401403 | scheduler | cpu-amd | 4h_0g | RUNNING | 1h40 | n322 | 2:19:24 | 2c 8G |
| athena | 401487 | viewer_8865 | cpu-amd | 4h_0g | RUNNING | 1h56 | n322 | 2:03:42 | 2c 8G |
| athena | 401413 | rsync_wfall | debug | debug | RUNNING | 36m | n305 | 1:23:35 | 2c 8G |
| athena | 401675 | sched_watch | cpu-amd | 4h_0g | PENDING | 10m | Nodes required for job are DOWN, DRAINED or reserved for jobs in higher priority partitions | 10:00 | 1c 1G |
| athena | 401635 | rsync_wfall | debug | debug | PENDING | 36m | Dependency | 2:00:00 | 2c 8G |
| tzag_elita | 531749 | viewer_8770 | sandbox | sandbox_payg_570 | RUNNING | 13m | sandbox | 3:46:59 | 4c 32G |
| tzag_elita | 531750 | viewer_8765 | sandbox | sandbox_payg_570 | RUNNING | 13m | sandbox | 3:47:01 | 4c 32G |

## Failures

| Time | Cluster | Partition | Sweep | Fold | Type | Try | Job | Reason | Resubmitted to |
|---|---|---|---|---|---|---|---|---|---|
| 12-26 09:42 | tzag_elita | cpu | wpapL_all_abp_cvfix | f4 | Curation | 1 | 497153 | no new patient for 1h15 (memory at the limit) | tzag_elita/cpu |
| 12-26 08:26 | tzag_elita | cpu | wpapL_all_abp_cvfix | f1 | Curation | 1 | 497131 | no new patient for 1h27 (memory at the limit) | tzag_elita/cpu |
| 12-26 08:24 | tzag_elita | cpu | wpapL_all_abp_cvfix | f3 | Curation | 1 | 497143 | no new patient for 1h24 (memory at the limit) | tzag_elita/cpu |
| 12-26 06:56 | tzag_elita | cpu | wpapL_all_abp_cvfix | f2 | Curation | 1 | 497129 | no new patient for 1h20 (memory at the limit) | tzag_elita/cpu |
| 12-26 05:57 | tzag_elita | cpu | wpapL_all_cvfix | f3 | Curation | 1 | 497105 | no new patient for 1h02 (memory at the limit) | tzag_elita/cpu |
| 12-26 05:21 | tzag_elita | cpu | wpapL_all_abp_cvfix | f0 | Curation | 1 | 497109 | no new patient for 1h20 (memory at the limit) | tzag_elita/cpu |
| 12-26 04:51 | tzag_elita | cpu | wpapL_all_cvfix | f2 | Curation | 1 | 497101 | no new patient for 1h01 (memory at the limit) | tzag_elita/cpu |
| 12-26 04:49 | tzag_elita | cpu | wpapL_all_cvfix | f0 | Curation | 1 | 497097 | no new patient for 1h01 (memory at the limit) | tzag_elita/cpu |
| 12-25 16:27 | tzag_elita | cpu | wco_mimic_cvfix | f4 | Curation | 1 | 494355 | TypeError: a string or stream input is required | tzag_elita/cpu |
| 12-25 16:26 | tzag_elita | cpu | wco_mimic_cvfix | f1 | Curation | 1 | 494353 | TypeError: a string or stream input is required | tzag_elita/cpu |
| 12-25 16:26 | tzag_elita | cpu | wco_mimic_cvfix | f3 | Curation | 1 | 494354 | TypeError: a string or stream input is required | tzag_elita/cpu |
| 12-25 16:26 | tzag_elita | cpu | wco_mimic_cvfix | f2 | Curation | 1 | 494352 | TypeError: a string or stream input is required | tzag_elita/cpu |
| 12-25 16:26 | tzag_elita | cpu | wco_mover_cvfix | f0 | Curation | 1 | 494356 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 13:03 | tzag_elita | cpu | co_repro_abp_ecg | f4 | Curation | 4 | 381520 | ended FAILED (exit 1:0) | waits for a slot |
| 11-25 12:53 | tzag_elita | cpu | co_repro_abp_ecg | f4 | Curation | 3 | 381464 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:53 | tzag_elita | cpu | co_repro_abp_ecg | f1 | Curation | 4 | 381483 | ended FAILED (exit 1:0) | waits for a slot |
| 11-25 12:48 | tzag_elita | cpu | co_repro_abp_ecg | f3 | Curation | 4 | 381463 | ended FAILED (exit 1:0) | waits for a slot |
| 11-25 12:45 | tzag_elita | cpu | co_repro_abp_ecg | f1 | Curation | 3 | 381422 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:44 | tzag_elita | cpu | co_repro_demo_only | f0 | Curation | 4 | 381440 | ended FAILED (exit 1:0) | waits for a slot |
| 11-25 12:42 | tzag_elita | cpu | co_repro_abp_ecg | f2 | Curation | 4 | 381439 | ended FAILED (exit 1:0) | waits for a slot |
| 11-25 12:39 | tzag_elita | cpu | co_repro_abp_ecg | f3 | Curation | 3 | 381423 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:38 | tzag_elita | cpu | co_repro_abp_ecg | f0 | Curation | 4 | 381421 | ended FAILED (exit 1:0) | waits for a slot |
| 11-25 12:37 | tzag_elita | cpu | co_repro_abp_ecg | f4 | Curation | 2 | 381389 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:33 | tzag_elita | cpu | co_repro_demo_only | f0 | Curation | 3 | 381413 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:32 | tzag_elita | cpu | co_repro_abp_ecg | f2 | Curation | 3 | 381388 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:29 | tzag_elita | cpu | co_repro_abp_ecg | f3 | Curation | 2 | 381372 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:28 | tzag_elita | cpu | co_repro_abp_ecg | f0 | Curation | 3 | 381387 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:26 | tzag_elita | cpu | co_repro_abp_ecg | f1 | Curation | 2 | 381371 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:23 | tzag_elita | cpu | co_repro_demo_only | f0 | Curation | 2 | 381373 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:20 | tzag_elita | cpu | co_repro_abp_ecg | f2 | Curation | 2 | 381330 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:20 | tzag_elita | cpu | co_repro_abp_ecg | f4 | Curation | 1 | 381288 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:18 | tzag_elita | cpu | co_repro_abp_ecg | f0 | Curation | 2 | 381329 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:17 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f4 | Curation | 4 | 327367 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f4_train_94f428d5584f' | waits for a slot |
| 11-25 12:17 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f1 | Curation | 4 | 327365 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f1_train_1425f78b6268' | waits for a slot |
| 11-25 12:17 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f3 | Curation | 4 | 327366 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f3_train_e9914cdbab4b' | waits for a slot |
| 11-25 12:17 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f2 | Curation | 4 | 327364 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f2_train_dd0bb7f77aca' | waits for a slot |
| 11-25 12:14 | tzag_elita | cpu | co_repro_abp_ecg | f3 | Curation | 1 | 381287 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:13 | tzag_elita | cpu | co_repro_abp_ecg | f1 | Curation | 1 | 381286 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f4 | Curation | 3 | 327362 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f4_train_94f428d5584f' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f3 | Curation | 3 | 327361 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f3_train_e9914cdbab4b' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:13 | tzag_elita | cpu | co_repro_demo_only | f0 | Curation | 1 | 381289 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f1 | Curation | 3 | 327360 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f1_train_1425f78b6268' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:12 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f2 | Curation | 3 | 327359 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f2_train_dd0bb7f77aca' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:08 | tzag_elita | cpu | co_repro_abp_ecg | f2 | Curation | 1 | 381285 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:08 | tzag_elita | cpu | co_repro_abp_ecg | f0 | Curation | 1 | 381284 | ended FAILED (exit 1:0) | tzag_elita/cpu |
| 11-25 12:07 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f4 | Curation | 2 | 327358 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f4_train_94f428d5584f' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:07 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f1 | Curation | 2 | 327356 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f1_train_1425f78b6268' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:07 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f3 | Curation | 2 | 327357 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f3_train_e9914cdbab4b' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:07 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f2 | Curation | 2 | 327355 | ended FAILED (exit 1:0) | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:05 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f4 | Curation | 1 | 327352 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f4_train_94f428d5584f' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:05 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f1 | Curation | 1 | 327350 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f1_train_1425f78b6268' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:05 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f3 | Curation | 1 | 327351 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f3_train_e9914cdbab4b' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 12:04 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | co_repro_demo_only | f2 | Curation | 1 | 327349 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/co_abp-ecg_COcv5_f2_train_dd0bb7f77aca' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:58 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f4 | Curation | 4 | 327166 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f4_train_882cd5dffaa6' | waits for a slot |
| 11-25 06:57 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f1 | Curation | 4 | 327164 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f1_train_78b1377aa56e' | waits for a slot |
| 11-25 06:57 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f3 | Curation | 4 | 327165 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f3_train_f8e5ca860822' | waits for a slot |
| 11-25 06:56 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f2 | Curation | 4 | 327163 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f2_train_3ff1346bf95b' | waits for a slot |
| 11-25 06:53 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f4 | Curation | 3 | 327160 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f4_train_882cd5dffaa6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:53 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f1 | Curation | 3 | 327158 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f1_train_78b1377aa56e' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:53 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f3 | Curation | 3 | 327159 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f3_train_f8e5ca860822' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:52 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f2 | Curation | 3 | 327157 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f2_train_3ff1346bf95b' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:50 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f4 | Curation | 2 | 327156 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f4_train_882cd5dffaa6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:49 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f1 | Curation | 2 | 327154 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f1_train_78b1377aa56e' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:49 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f3 | Curation | 2 | 327155 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f3_train_f8e5ca860822' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:48 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f2 | Curation | 2 | 327153 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f2_train_3ff1346bf95b' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f4 | Curation | 1 | 327152 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f4_train_882cd5dffaa6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f3 | Curation | 1 | 327151 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f3_train_f8e5ca860822' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f1 | Curation | 1 | 327150 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f1_train_78b1377aa56e' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:42 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f4 | Curation | 4 | 327148 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f4_train_1a7dc50c865c' | waits for a slot |
| 11-25 06:42 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er4_physio_vitals | f2 | Curation | 1 | 327149 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp-abp_PAPcv5_f2_train_3ff1346bf95b' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:39 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f4 | Curation | 3 | 327134 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f4_train_1a7dc50c865c' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f1 | Curation | 4 | 327132 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_ab54ecfba2bb' | waits for a slot |
| 11-25 06:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f3 | Curation | 4 | 327133 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_1485de8b8c45' | waits for a slot |
| 11-25 06:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f3 | Curation | 4 | 327138 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_1485de8b8c45' | waits for a slot |
| 11-25 06:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f1 | Curation | 4 | 327137 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_ab54ecfba2bb' | waits for a slot |
| 11-25 06:37 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f2 | Curation | 4 | 327131 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_8b088e2d23bb' | waits for a slot |
| 11-25 06:37 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f2 | Curation | 4 | 327136 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_8b088e2d23bb' | waits for a slot |
| 11-25 06:37 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f0 | Curation | 4 | 327135 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_0605203ba1f6' | waits for a slot |
| 11-25 06:34 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f4 | Curation | 2 | 327125 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f4_train_1a7dc50c865c' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f1 | Curation | 3 | 327123 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_ab54ecfba2bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f3 | Curation | 3 | 327124 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_1485de8b8c45' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f3 | Curation | 3 | 327129 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_1485de8b8c45' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f1 | Curation | 3 | 327128 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_ab54ecfba2bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:32 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f2 | Curation | 3 | 327122 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_8b088e2d23bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:32 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f2 | Curation | 3 | 327127 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_8b088e2d23bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:32 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f0 | Curation | 3 | 327126 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_0605203ba1f6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:27 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f3 | Curation | 2 | 327121 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_1485de8b8c45' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:27 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f1 | Curation | 2 | 327120 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_ab54ecfba2bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:27 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f1 | Curation | 2 | 327116 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_ab54ecfba2bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:27 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f3 | Curation | 2 | 327117 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_1485de8b8c45' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:27 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f2 | Curation | 2 | 327119 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_8b088e2d23bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:27 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f0 | Curation | 2 | 327118 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_0605203ba1f6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:27 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f2 | Curation | 2 | 327115 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_8b088e2d23bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:26 | athena | a100-public | frames_v3_cv5_er1_physio_nohist | f4 | Curation | 1 | 327110 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f4_train_1a7dc50c865c' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:25 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f3 | Curation | 1 | 327114 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_1485de8b8c45' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:25 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f1 | Curation | 1 | 327108 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_ab54ecfba2bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:25 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f3 | Curation | 1 | 327109 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_1485de8b8c45' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:25 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f1 | Curation | 1 | 327113 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_ab54ecfba2bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er1_physio_nohist | f2 | Curation | 1 | 327107 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_8b088e2d23bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f0 | Curation | 1 | 327111 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_0605203ba1f6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-25 06:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_er2_physionet_nohist | f2 | Curation | 1 | 327112 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_8b088e2d23bb' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:52 | tzag_elita | power-gpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f3 | Training | 1 | 366320 | CANCELLED | waits for a slot |
| 11-19 10:52 | tzag_elita | power-gpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f4 | Training | 1 | 366321 | CANCELLED | waits for a slot |
| 11-19 10:41 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f1 | Curation | 4 | 318153 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_f591e8df0bf6' | waits for a slot |
| 11-19 10:39 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f4 | Curation | 4 | 318150 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f4_train_825c796f2a5a' | waits for a slot |
| 11-19 10:39 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f2 | Curation | 4 | 318152 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_df1b2e89950c' | waits for a slot |
| 11-19 10:39 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f0 | Curation | 4 | 318151 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_4cc878a89e15' | waits for a slot |
| 11-19 10:35 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f1 | Curation | 4 | 318136 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_f591e8df0bf6' | waits for a slot |
| 11-19 10:35 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f1 | Curation | 3 | 318140 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_f591e8df0bf6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:35 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f3 | Curation | 4 | 318137 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_52ddc5440f25' | waits for a slot |
| 11-19 10:34 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f0 | Curation | 3 | 318138 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_4cc878a89e15' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:34 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f0 | Curation | 4 | 318134 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_4cc878a89e15' | waits for a slot |
| 11-19 10:34 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f2 | Curation | 3 | 318139 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_df1b2e89950c' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:34 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f2 | Curation | 4 | 318135 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_df1b2e89950c' | waits for a slot |
| 11-19 10:32 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f4 | Curation | 3 | 318122 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f4_train_825c796f2a5a' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:31 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f1 | Curation | 3 | 318120 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_f591e8df0bf6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:31 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f1 | Curation | 2 | 318125 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_f591e8df0bf6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:31 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f3 | Curation | 3 | 318121 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_52ddc5440f25' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:29 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f0 | Curation | 3 | 318118 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_4cc878a89e15' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:29 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f0 | Curation | 2 | 318123 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_4cc878a89e15' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:29 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f2 | Curation | 3 | 318119 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_df1b2e89950c' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:29 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f2 | Curation | 2 | 318124 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_df1b2e89950c' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:26 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f1 | Curation | 1 | 318111 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_f591e8df0bf6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:25 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f2 | Curation | 1 | 318110 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_df1b2e89950c' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:25 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctxecho_q40_wd0p03 | f0 | Curation | 1 | 318109 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_4cc878a89e15' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:24 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f4 | Curation | 2 | 318107 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f4_train_825c796f2a5a' | athena/a100-public |
| 11-19 10:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f1 | Curation | 2 | 318105 | ended FAILED (exit 1:0) | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f3 | Curation | 2 | 318106 | ended FAILED (exit 1:0) | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:22 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f0 | Curation | 2 | 318103 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_4cc878a89e15' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:22 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f2 | Curation | 2 | 318104 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_df1b2e89950c' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:19 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f4 | Curation | 1 | 318099 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f4_train_825c796f2a5a' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:18 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f1 | Curation | 1 | 318097 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f1_train_f591e8df0bf6' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:18 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f3 | Curation | 1 | 318098 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f3_train_52ddc5440f25' | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 10:17 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f0 | Curation | 1 | 318095 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f0_train_4cc878a89e15' | athena/a100-public |
| 11-19 10:17 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_ctx_wd1 | f2 | Curation | 1 | 318096 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/CuratedData/pap_ecg-cvp_PAPcv5_f2_train_df1b2e89950c' | athena/a100-public |
| 11-19 09:20 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f0 | Curation | 2 | 318039 | CANCELLED | waits for a slot |
| 11-19 09:20 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f1 | Curation | 2 | 318041 | CANCELLED | waits for a slot |
| 11-19 09:20 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f2 | Curation | 2 | 318040 | CANCELLED | waits for a slot |
| 11-19 09:20 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f3 | Curation | 2 | 318042 | CANCELLED | waits for a slot |
| 11-19 09:20 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f4 | Curation | 1 | 318043 | CANCELLED | waits for a slot |
| 11-19 09:14 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f1 | Curation | 1 | 318019 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:14 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f3 | Curation | 1 | 318020 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f4 | Curation | 4 | 318015 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 09:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f0 | Curation | 1 | 318017 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune5_q40_wd0p03_ks1 | f2 | Curation | 1 | 318018 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f3 | Curation | 4 | 318014 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 09:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f1 | Curation | 4 | 318013 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 09:13 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f1 | Curation | 4 | 318016 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 09:11 | tzag_elita | power-gpu | mover_ci_mimic_co | f0 | Training | 2 | 366005 | CANCELLED | waits for a slot |
| 11-19 09:11 | tzag_elita | power-gpu | mover_ci_mimic_co | f1 | Training | 2 | 366009 | CANCELLED | waits for a slot |
| 11-19 09:11 | tzag_elita | power-gpu | mover_ci_mimic_co | f2 | Training | 2 | 366008 | CANCELLED | waits for a slot |
| 11-19 09:11 | tzag_elita | power-gpu | mover_ci_mimic_co | f3 | Training | 2 | 366010 | CANCELLED | waits for a slot |
| 11-19 09:11 | tzag_elita | power-gpu | mover_ci_mimic_co | f4 | Training | 2 | 366011 | CANCELLED | waits for a slot |
| 11-19 09:10 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f4 | Curation | 3 | 317992 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:10 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f1 | Curation | 3 | 317995 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:10 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f1 | Curation | 3 | 317990 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:10 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f3 | Curation | 3 | 317991 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f2 | Curation | 4 | 317994 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 09:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f0 | Curation | 4 | 317993 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 09:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f2 | Curation | 4 | 317989 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 09:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f0 | Curation | 4 | 317988 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 09:05 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f4 | Curation | 2 | 317979 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:05 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f1 | Curation | 2 | 317982 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:05 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f1 | Curation | 2 | 317977 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:05 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f3 | Curation | 2 | 317978 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:04 | tzag_elita | power-gpu | mover_ci_mimic_co | f1 | Training | 1 | 365980 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261119_090418_mover_ci_mimic_co_f1/data/train: the demographics this model reads (['age | tzag_elita/power-gpu |
| 11-19 09:04 | tzag_elita | power-gpu | mover_ci_mimic_co | f4 | Training | 1 | 365983 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261119_090418_mover_ci_mimic_co_f4/data/train: the demographics this model reads (['age | tzag_elita/power-gpu |
| 11-19 09:04 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f2 | Curation | 3 | 317981 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:04 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f0 | Curation | 3 | 317980 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:04 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f2 | Curation | 3 | 317976 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:04 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f0 | Curation | 3 | 317975 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:04 | tzag_elita | power-gpu | mover_ci_mimic_co | f3 | Training | 1 | 365982 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261119_090418_mover_ci_mimic_co_f3/data/train: the demographics this model reads (['age | tzag_elita/power-gpu |
| 11-19 09:04 | tzag_elita | power-gpu | mover_ci_mimic_co | f0 | Training | 1 | 365978 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261119_090418_mover_ci_mimic_co_f0/data/train: the demographics this model reads (['age | tzag_elita/power-gpu |
| 11-19 09:04 | tzag_elita | power-gpu | mover_ci_mimic_co | f2 | Training | 1 | 365979 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261119_090418_mover_ci_mimic_co_f2/data/train: the demographics this model reads (['age | tzag_elita/power-gpu |
| 11-19 09:00 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f0 | Curation | 2 | 317970 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:00 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f2 | Curation | 2 | 317971 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:00 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f0 | Curation | 2 | 317968 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 09:00 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f2 | Curation | 2 | 317969 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 08:58 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f4 | Curation | 1 | 317964 | ended FAILED (exit 1:0) | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 08:58 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f1 | Curation | 1 | 317967 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 08:58 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f1 | Curation | 1 | 317962 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 08:58 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f3 | Curation | 1 | 317963 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 08:57 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f0 | Curation | 1 | 317965 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 08:57 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q45_wd0p1 | f2 | Curation | 1 | 317966 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 08:57 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f0 | Curation | 1 | 317960 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 08:57 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p3 | f2 | Curation | 1 | 317961 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:51 | tzag_elita | power-gpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f0 | Training | 1 | 365675 | CANCELLED | waits for a slot |
| 11-19 04:51 | tzag_elita | power-gpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_q40_wd0p1 | f0 | Training | 1 | 365728 | CANCELLED | waits for a slot |
| 11-19 04:51 | tzag_elita | power-gpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_q40_wd0p1 | f1 | Training | 1 | 365731 | CANCELLED | waits for a slot |
| 11-19 04:51 | tzag_elita | power-gpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_q40_wd0p1 | f2 | Training | 1 | 365730 | CANCELLED | waits for a slot |
| 11-19 04:51 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_q40_wd0p1 | f3 | Curation | 2 | 317761 | CANCELLED | waits for a slot |
| 11-19 04:51 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_q40_wd0p1 | f4 | Curation | 2 | 317762 | CANCELLED | waits for a slot |
| 11-19 04:51 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f0 | Curation | 2 | 317763 | CANCELLED | waits for a slot |
| 11-19 04:51 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f1 | Curation | 2 | 317765 | CANCELLED | waits for a slot |
| 11-19 04:51 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f2 | Curation | 2 | 317764 | CANCELLED | waits for a slot |
| 11-19 04:51 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f3 | Curation | 2 | 317766 | CANCELLED | waits for a slot |
| 11-19 04:51 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f4 | Curation | 2 | 317767 | CANCELLED | waits for a slot |
| 11-19 04:51 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd0p3 | f0 | Curation | 2 | 317768 | CANCELLED | waits for a slot |
| 11-19 04:51 | tzag_elita | cpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd0p3 | f1 | Curation | 1 | 365733 | CANCELLED | waits for a slot |
| 11-19 04:51 | tzag_elita | cpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd0p3 | f2 | Curation | 1 | 365732 | CANCELLED | waits for a slot |
| 11-19 04:51 | tzag_elita | cpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd0p3 | f3 | Curation | 1 | 365734 | CANCELLED | waits for a slot |
| 11-19 04:51 | tzag_elita | cpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd0p3 | f4 | Curation | 1 | 365735 | CANCELLED | waits for a slot |
| 11-19 04:51 | tzag_elita | cpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p03 | f0 | Curation | 1 | 365736 | CANCELLED | tzag_elita/cpu |
| 11-19 04:51 | tzag_elita | cpu | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_q40_wd0p03 | f2 | Curation | 1 | 365737 | CANCELLED | tzag_elita/cpu |
| 11-19 04:44 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f4 | Curation | 1 | 317756 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f1 | Curation | 1 | 317754 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f3 | Curation | 1 | 317755 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_q40_wd0p1 | f4 | Curation | 1 | 317751 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f0 | Curation | 1 | 317752 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd0p3 | f0 | Curation | 1 | 317757 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_q40_wd0p1 | f3 | Curation | 1 | 317750 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:43 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_log_wd1 | f2 | Curation | 1 | 317753 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f4 | Curation | 4 | 317741 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 04:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f1 | Curation | 4 | 317744 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 04:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f3 | Curation | 4 | 317745 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 04:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f1 | Curation | 4 | 317739 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 04:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f3 | Curation | 4 | 317740 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 04:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f0 | Curation | 4 | 317742 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 04:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f2 | Curation | 4 | 317743 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 04:38 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f2 | Curation | 4 | 317738 | OSError: [Errno 28] No space left on device | waits for a slot |
| 11-19 04:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f4 | Curation | 3 | 317732 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f3 | Curation | 3 | 317736 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f1 | Curation | 3 | 317730 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f3 | Curation | 3 | 317731 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f1 | Curation | 3 | 317735 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f2 | Curation | 3 | 317729 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f0 | Curation | 3 | 317733 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:33 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f2 | Curation | 3 | 317734 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:28 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f4 | Curation | 2 | 317724 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:28 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f1 | Curation | 2 | 317727 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:28 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f3 | Curation | 2 | 317728 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:28 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f3 | Curation | 2 | 317723 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:28 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f1 | Curation | 2 | 317722 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:28 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f0 | Curation | 2 | 317725 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:28 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f2 | Curation | 2 | 317726 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:28 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f2 | Curation | 2 | 317721 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:24 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f4 | Curation | 1 | 317711 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f1 | Curation | 1 | 317709 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f3 | Curation | 1 | 317710 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f3 | Curation | 1 | 317715 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f1 | Curation | 1 | 317714 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2t_wd1_ks2 | f2 | Curation | 1 | 317708 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f0 | Curation | 1 | 317712 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:23 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3t_skip_wd1 | f2 | Curation | 1 | 317713 | OSError: [Errno 28] No space left on device | athena/a100-public,rtx6k-shared,l40s-shared,l40s-public |
| 11-19 04:21 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f4 | Training | 4 | 317665 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f0 | Training | 4 | 317666 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f1 | Training | 4 | 317668 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f2 | Training | 4 | 317667 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f3 | Training | 4 | 317669 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f4 | Training | 4 | 317670 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f0 | Training | 4 | 317671 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f1 | Training | 4 | 317674 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f2 | Training | 4 | 317673 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f3 | Training | 4 | 317675 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f4 | Training | 4 | 317676 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3 | f3 | Training | 4 | 317677 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3 | f4 | Training | 4 | 317678 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f1 | Training | 4 | 317679 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f3 | Training | 4 | 317680 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f4 | Training | 4 | 317681 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f0 | Training | 4 | 317682 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f1 | Training | 4 | 317684 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f2 | Training | 4 | 317683 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f3 | Training | 4 | 317685 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f4 | Training | 4 | 317686 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f1 | Training | 4 | 317687 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f3 | Training | 4 | 317688 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f4 | Training | 4 | 317689 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f0 | Training | 4 | 317690 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f1 | Training | 4 | 317692 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f2 | Training | 4 | 317691 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f3 | Training | 4 | 317693 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f4 | Training | 4 | 317694 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f0 | Training | 4 | 317695 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f1 | Training | 4 | 317698 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f2 | Training | 4 | 317696 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f3 | Training | 4 | 317699 | CANCELLED | waits for a slot |
| 11-19 04:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f4 | Training | 4 | 317700 | CANCELLED | waits for a slot |
| 11-19 04:16 | athena | rtx6k-shared,l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_wd1 | f4 | Curation | 2 | 317701 | CANCELLED | waits for a slot |
| 11-19 04:16 | athena | rtx6k-shared,l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_beatgru_wd1 | f0 | Curation | 2 | 317702 | CANCELLED | waits for a slot |
| 11-19 04:16 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_beatgru_wd1 | f1 | Curation | 1 | 317502 | CANCELLED | waits for a slot |
| 11-19 04:16 | athena | rtx6k-shared,l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_beatgru_wd1 | f2 | Curation | 2 | 317703 | CANCELLED | waits for a slot |
| 11-19 04:16 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_beatgru_wd1 | f3 | Curation | 1 | 317503 | CANCELLED | waits for a slot |
| 11-19 04:16 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_beatgru_wd1 | f4 | Curation | 1 | 317504 | CANCELLED | waits for a slot |
| 11-19 04:16 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f3 | Training | 4 | 317664 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | waits for a slot |
| 11-19 04:15 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f1 | Training | 4 | 317663 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | waits for a slot |
| 11-19 04:15 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f0 | Training | 4 | 317661 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | waits for a slot |
| 11-19 04:15 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f2 | Training | 4 | 317662 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | waits for a slot |
| 11-19 04:14 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f4 | Training | 4 | 317660 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | waits for a slot |
| 11-19 04:14 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_wd1 | f4 | Curation | 1 | 317499 | no new patient for 1h01 (memory at the limit) | athena/rtx6k-shared,l40s-shared |
| 11-19 04:14 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_beatgru_wd1 | f0 | Curation | 1 | 317500 | no new patient for 1h01 (memory at the limit) | athena/rtx6k-shared,l40s-shared |
| 11-19 04:14 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune4_abpopt_beatgru_wd1 | f2 | Curation | 1 | 317501 | no new patient for 1h00 (memory at the limit) | athena/rtx6k-shared,l40s-shared |
| 11-19 04:14 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f3 | Training | 4 | 317659 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | waits for a slot |
| 11-19 04:13 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f1 | Training | 4 | 317658 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | waits for a slot |
| 11-19 04:13 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f2 | Training | 4 | 317657 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | waits for a slot |
| 11-19 04:13 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f0 | Training | 4 | 317656 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | waits for a slot |
| 11-19 04:13 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f4 | Training | 3 | 317655 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:12 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f3 | Training | 3 | 317654 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:12 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f1 | Training | 3 | 317653 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:12 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f4 | Training | 4 | 317652 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | waits for a slot |
| 11-19 04:11 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f3 | Training | 4 | 317651 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | waits for a slot |
| 11-19 04:11 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f1 | Training | 4 | 317650 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | waits for a slot |
| 11-19 04:11 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f2 | Training | 4 | 317649 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | waits for a slot |
| 11-19 04:11 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f0 | Training | 4 | 317648 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | waits for a slot |
| 11-19 04:10 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f4 | Training | 4 | 317647 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | waits for a slot |
| 11-19 04:09 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f3 | Training | 4 | 317646 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | waits for a slot |
| 11-19 04:09 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f1 | Training | 4 | 317645 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | waits for a slot |
| 11-19 04:09 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f2 | Training | 4 | 317644 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | waits for a slot |
| 11-19 04:09 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f4 | Training | 4 | 317642 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0409 | waits for a slot |
| 11-19 04:09 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f0 | Training | 4 | 317643 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | waits for a slot |
| 11-19 04:09 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f3 | Training | 4 | 317641 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0409 | waits for a slot |
| 11-19 04:09 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f2 | Training | 3 | 317634 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:08 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f3 | Training | 3 | 317631 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:08 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f0 | Training | 3 | 317633 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:08 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f4 | Training | 3 | 317632 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:08 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f1 | Training | 3 | 317630 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:07 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f4 | Training | 3 | 317627 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:07 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f0 | Training | 3 | 317628 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:07 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f2 | Training | 3 | 317629 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:07 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f3 | Training | 3 | 317626 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:06 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f1 | Training | 3 | 317625 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:06 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f4 | Training | 3 | 317624 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:06 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f3 | Training | 3 | 317623 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:06 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f1 | Training | 3 | 317622 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:04 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f2 | Training | 3 | 317621 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:04 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f0 | Training | 3 | 317620 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:04 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f3 | Training | 3 | 317618 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:04 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f4 | Training | 3 | 317619 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:03 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f1 | Training | 4 | 317616 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0403 | waits for a slot |
| 11-19 04:03 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f1 | Training | 3 | 317617 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:03 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f2 | Training | 4 | 317615 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0403 | waits for a slot |
| 11-19 04:03 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f0 | Training | 4 | 317614 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0403 | waits for a slot |
| 11-19 04:02 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f1 | Training | 4 | 317612 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1/run_20261119_0402 | waits for a slot |
| 11-19 04:02 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f4 | Training | 4 | 317613 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1/run_20261119_0402 | waits for a slot |
| 11-19 04:02 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3 | f4 | Training | 3 | 317609 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:02 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3 | f3 | Training | 3 | 317608 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:01 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f4 | Training | 3 | 317607 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:01 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f3 | Training | 3 | 317606 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:01 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f1 | Training | 3 | 317605 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 04:00 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f2 | Training | 3 | 317604 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:59 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f0 | Training | 3 | 317603 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:59 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f4 | Training | 3 | 317602 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:58 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f3 | Training | 3 | 317601 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:58 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f1 | Training | 3 | 317600 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared |
| 11-19 03:57 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f2 | Training | 3 | 317599 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared |
| 11-19 03:57 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f0 | Training | 3 | 317598 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/l40s-shared |
| 11-19 03:57 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f4 | Training | 3 | 317597 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/l40s-shared |
| 11-19 03:56 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f3 | Training | 3 | 317596 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:56 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f1 | Training | 3 | 317595 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/rtx6k-shared |
| 11-19 03:56 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f0 | Training | 3 | 317593 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/l40s-shared |
| 11-19 03:56 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f2 | Training | 3 | 317594 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/l40s-shared |
| 11-19 03:56 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f4 | Training | 3 | 317591 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared |
| 11-19 03:55 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f3 | Training | 3 | 317590 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:55 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f2 | Training | 3 | 317588 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:55 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f1 | Training | 3 | 317589 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:54 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f0 | Training | 3 | 317587 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:53 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f3 | Training | 3 | 317585 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:53 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f4 | Training | 3 | 317586 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:53 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f1 | Training | 3 | 317584 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:52 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f2 | Training | 3 | 317583 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:51 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f3 | Training | 3 | 317580 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/l40s-shared |
| 11-19 03:51 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f0 | Training | 3 | 317582 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:51 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f4 | Training | 3 | 317581 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared |
| 11-19 03:50 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f1 | Training | 3 | 317579 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/l40s-shared |
| 11-19 03:50 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f2 | Training | 3 | 317578 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared |
| 11-19 03:50 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f0 | Training | 3 | 317577 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:50 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f4 | Training | 3 | 317576 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0350 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:49 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f3 | Training | 3 | 317575 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0349 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:49 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f4 | Training | 2 | 317574 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:49 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f3 | Training | 2 | 317573 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:49 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f1 | Training | 2 | 317572 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:48 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f3 | Training | 2 | 317568 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:48 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f4 | Training | 2 | 317569 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:48 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f0 | Training | 2 | 317570 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:48 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f2 | Training | 2 | 317571 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:48 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f1 | Training | 3 | 317567 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0348 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:47 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f4 | Training | 3 | 317564 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1/run_20261119_0347 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:47 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f0 | Training | 3 | 317565 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0347 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:47 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f2 | Training | 3 | 317566 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0347 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:47 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f1 | Training | 3 | 317563 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1/run_20261119_0347 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:46 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f1 | Training | 2 | 317562 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:46 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f4 | Training | 2 | 317559 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:46 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f0 | Training | 2 | 317560 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:46 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f2 | Training | 2 | 317561 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:46 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f3 | Training | 2 | 317558 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:45 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f1 | Training | 2 | 317554 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:45 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f3 | Training | 2 | 317555 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:45 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f4 | Training | 2 | 317556 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:45 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f1 | Training | 2 | 317557 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:45 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f2 | Training | 2 | 317553 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/l40s-shared |
| 11-19 03:44 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f3 | Training | 2 | 317550 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/rtx6k-shared |
| 11-19 03:44 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f4 | Training | 2 | 317551 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/rtx6k-shared |
| 11-19 03:44 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f0 | Training | 2 | 317552 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/l40s-shared |
| 11-19 03:44 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f1 | Training | 2 | 317549 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:43 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3 | f4 | Training | 2 | 317548 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:43 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f3 | Training | 2 | 317545 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/l40s-shared |
| 11-19 03:43 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f4 | Training | 2 | 317546 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/l40s-shared |
| 11-19 03:43 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3 | f3 | Training | 2 | 317547 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:42 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f1 | Training | 2 | 317544 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared |
| 11-19 03:42 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f4 | Training | 2 | 317541 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:42 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f0 | Training | 2 | 317542 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:42 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f2 | Training | 2 | 317543 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared |
| 11-19 03:41 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f3 | Training | 2 | 317539 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:40 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f1 | Training | 2 | 317538 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:40 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f4 | Training | 2 | 317535 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:40 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f0 | Training | 2 | 317536 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:40 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f2 | Training | 2 | 317537 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:39 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f3 | Training | 2 | 317534 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:39 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f0 | Training | 2 | 317531 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:39 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f1 | Training | 2 | 317533 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:39 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f2 | Training | 2 | 317532 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:38 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f4 | Training | 2 | 317530 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:38 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f2 | Training | 2 | 317527 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/l40s-shared |
| 11-19 03:38 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f3 | Training | 2 | 317529 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/l40s-shared |
| 11-19 03:38 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f1 | Training | 2 | 317528 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/l40s-shared |
| 11-19 03:37 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f0 | Training | 2 | 317526 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared |
| 11-19 03:36 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f1 | Training | 2 | 317523 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:36 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f3 | Training | 2 | 317524 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:36 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f4 | Training | 2 | 317525 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:36 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f2 | Training | 2 | 317522 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:35 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f3 | Training | 2 | 317519 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:35 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f0 | Training | 2 | 317521 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:35 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f4 | Training | 2 | 317520 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:35 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f1 | Training | 2 | 317518 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:34 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f3 | Training | 2 | 317514 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0334 | athena/a100-public |
| 11-19 03:34 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f4 | Training | 2 | 317515 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0334 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:34 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f2 | Training | 2 | 317517 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:34 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f0 | Training | 2 | 317516 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:33 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f4 | Training | 2 | 317510 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1/run_20261119_0333 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:33 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f0 | Training | 2 | 317511 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0333 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:33 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f1 | Training | 2 | 317513 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0333 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:33 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f2 | Training | 2 | 317512 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0333 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:31 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f1 | Training | 2 | 317509 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1/run_20261119_0331 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:31 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f3 | Training | 1 | 317497 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/l40s-shared |
| 11-19 03:31 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f4 | Training | 1 | 317505 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:31 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f4 | Training | 1 | 317506 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/l40s-shared |
| 11-19 03:30 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f3 | Training | 1 | 317493 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:30 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f0 | Training | 1 | 317494 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:30 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f1 | Training | 1 | 317496 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared |
| 11-19 03:30 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1 | f2 | Training | 1 | 317495 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_q40_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:28 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f4 | Training | 1 | 317481 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:28 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f1 | Training | 1 | 317492 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:28 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f0 | Training | 1 | 317482 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:28 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1 | f2 | Training | 1 | 317491 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_log_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:27 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f3 | Training | 1 | 317480 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:27 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f3 | Training | 1 | 317477 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:27 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f4 | Training | 1 | 317478 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:27 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1 | f1 | Training | 1 | 317479 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_gru1hz_sole_skip_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:26 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f0 | Training | 1 | 317462 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/a100-public |
| 11-19 03:26 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f1 | Training | 1 | 317476 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:26 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1 | f2 | Training | 1 | 317463 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_beatgru_wd1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:26 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f4 | Training | 1 | 317475 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/a100-public |
| 11-19 03:25 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3 | f3 | Training | 1 | 317451 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:25 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f3 | Training | 1 | 317461 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/a100-public |
| 11-19 03:25 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3 | f4 | Training | 1 | 317459 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:25 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1 | f1 | Training | 1 | 317460 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune3_skip_wd1' | athena/rtx6k-shared |
| 11-19 03:25 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f4 | Training | 1 | 317450 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:25 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f2 | Training | 1 | 317443 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:25 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f1 | Training | 1 | 317444 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:25 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f3 | Training | 1 | 317445 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:24 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f4 | Training | 1 | 317441 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:24 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1 | f0 | Training | 1 | 317442 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q45_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:23 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f1 | Training | 1 | 317439 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:23 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f3 | Training | 1 | 317440 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:22 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f2 | Training | 1 | 317426 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:22 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f4 | Training | 1 | 317438 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f3 | Training | 1 | 317424 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/a100-public |
| 11-19 03:21 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1 | f0 | Training | 1 | 317425 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q35_wd0p1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:20 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f1 | Training | 1 | 317421 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/a100-public |
| 11-19 03:20 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f2 | Training | 1 | 317419 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/a100-public |
| 11-19 03:20 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3 | f0 | Training | 1 | 317418 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p3' | athena/a100-public |
| 11-19 03:20 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f4 | Training | 1 | 317417 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:19 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f3 | Training | 1 | 317408 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:19 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f1 | Training | 1 | 317407 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:19 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f0 | Training | 1 | 317405 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:19 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03 | f2 | Training | 1 | 317406 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p03' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:18 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f4 | Training | 1 | 317404 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:18 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f3 | Training | 1 | 317403 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:18 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f1 | Training | 1 | 317402 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:18 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f4 | Training | 1 | 317401 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:17 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f0 | Training | 1 | 317392 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:17 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2 | f2 | Training | 1 | 317393 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks2' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:17 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f1 | Training | 1 | 317390 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:17 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f3 | Training | 1 | 317391 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:16 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f0 | Training | 1 | 317388 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/a100-public |
| 11-19 03:16 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1 | f2 | Training | 1 | 317389 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_wd1_ks1' | athena/a100-public |
| 11-19 03:16 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f2 | Training | 1 | 317375 | OSError: [Errno 28] No space left on device | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:16 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f4 | Training | 1 | 317387 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0316 | athena/a100-public |
| 11-19 03:15 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f3 | Training | 1 | 317377 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0315 | athena/a100-public |
| 11-19 03:15 | athena | rtx6k-shared,l40s-shared,a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f1 | Training | 1 | 317376 | OSError: [Errno 28] No space left on device: '/rg/louidor_prj/olouidor/Runs/DCOE/frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2/run_20261119_0315 | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:15 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks2 | f0 | Training | 1 | 317374 | OSError: [Errno 28] No space left on device | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:15 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f4 | Training | 1 | 317373 | OSError: [Errno 28] No space left on device | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-19 03:14 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f1 | Training | 1 | 317371 | OSError: [Errno 28] No space left on device | athena/rtx6k-shared,l40s-shared,a100-public |
| 11-18 21:28 | tzag_elita | power-gpu | mover_ci_ref_demo | f4 | Training | 4 | 365351 | ended FAILED (exit 1:0) | given up (Failed) |
| 11-18 21:28 | tzag_elita | power-gpu | mover_ci_ref_demo | f1 | Training | 4 | 365349 | ended FAILED (exit 1:0) | given up (Failed) |
| 11-18 21:28 | tzag_elita | power-gpu | mover_ci_ref_demo | f3 | Training | 4 | 365350 | ended FAILED (exit 1:0) | given up (Failed) |
| 11-18 21:28 | tzag_elita | power-gpu | mover_ci_ref_demo | f2 | Training | 4 | 365348 | ended FAILED (exit 1:0) | given up (Failed) |
| 11-18 21:23 | tzag_elita | power-gpu | mover_ci_ref_demo | f0 | Training | 4 | 365335 | ended FAILED (exit 1:0) | given up (Failed) |
| 11-18 21:18 | tzag_elita | power-gpu | mover_ci_ref_demo | f2 | Training | 3 | 365296 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:18 | tzag_elita | power-gpu | mover_ci_ref_demo | f4 | Training | 3 | 365299 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:18 | tzag_elita | power-gpu | mover_ci_ref_demo | f3 | Training | 3 | 365298 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:18 | tzag_elita | power-gpu | mover_ci_ref_demo | f1 | Training | 3 | 365297 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:15 | tzag_elita | power-gpu | mover_ci_m_demographics | f4 | Training | 4 | 365302 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_211459_mover_ci_m_demographics_f4/data/train: f_patient.npy holds NaN (curated w | given up (Failed) |
| 11-18 21:15 | tzag_elita | power-gpu | mover_ci_m_demographics | f3 | Training | 4 | 365301 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_211455_mover_ci_m_demographics_f3/data/train: f_patient.npy holds NaN (curated w | given up (Failed) |
| 11-18 21:15 | tzag_elita | power-gpu | mover_ci_m_demographics | f1 | Training | 4 | 365300 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_211451_mover_ci_m_demographics_f1/data/train: f_patient.npy holds NaN (curated w | given up (Failed) |
| 11-18 21:13 | tzag_elita | power-gpu | mover_ci_ref_demo | f0 | Training | 3 | 365263 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:11 | tzag_elita | power-gpu | mover_ci_m_demographics | f4 | Training | 3 | 365268 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210953_mover_ci_m_demographics_f4/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:10 | tzag_elita | power-gpu | mover_ci_m_demographics | f1 | Training | 3 | 365266 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210950_mover_ci_m_demographics_f1/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:10 | tzag_elita | power-gpu | mover_ci_m_demographics | f3 | Training | 3 | 365267 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210950_mover_ci_m_demographics_f3/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:10 | tzag_elita | power-gpu | mover_ci_m_demographics | f0 | Training | 4 | 365264 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210946_mover_ci_m_demographics_f0/data/train: f_patient.npy holds NaN (curated w | given up (Failed) |
| 11-18 21:09 | tzag_elita | power-gpu | mover_ci_m_demographics | f2 | Training | 4 | 365265 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210946_mover_ci_m_demographics_f2/data/train: f_patient.npy holds NaN (curated w | given up (Failed) |
| 11-18 21:09 | tzag_elita | power-gpu | mover_ci_ref_demo | f3 | Training | 2 | 365234 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:09 | tzag_elita | power-gpu | mover_ci_ref_demo | f1 | Training | 2 | 365233 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:09 | tzag_elita | power-gpu | mover_ci_ref_demo | f4 | Training | 2 | 365235 | ended FAILED (exit 1:0) | tzag_elita/power-gpu |
| 11-18 21:09 | tzag_elita | power-gpu | mover_ci_ref_demo | f2 | Training | 2 | 365232 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:05 | tzag_elita | power-gpu | mover_ci_m_demographics | f3 | Training | 2 | 365239 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210524_mover_ci_m_demographics_f3/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:05 | tzag_elita | power-gpu | mover_ci_m_demographics | f1 | Training | 2 | 365238 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210520_mover_ci_m_demographics_f1/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:05 | tzag_elita | power-gpu | mover_ci_m_demographics | f4 | Training | 2 | 365240 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210524_mover_ci_m_demographics_f4/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:05 | tzag_elita | power-gpu | mover_ci_m_demographics | f0 | Training | 3 | 365236 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210518_mover_ci_m_demographics_f0/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:05 | tzag_elita | power-gpu | mover_ci_m_demographics | f2 | Training | 3 | 365237 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210518_mover_ci_m_demographics_f2/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:04 | tzag_elita | power-gpu | mover_ci_ref_demo | f0 | Training | 2 | 365209 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 21:00 | tzag_elita | power-gpu | mover_ci_m_demographics | f2 | Training | 2 | 365211 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210014_mover_ci_m_demographics_f2/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:00 | tzag_elita | power-gpu | mover_ci_m_demographics | f1 | Training | 1 | 365212 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210020_mover_ci_m_demographics_f1/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:00 | tzag_elita | power-gpu | mover_ci_m_demographics | f3 | Training | 1 | 365213 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210020_mover_ci_m_demographics_f3/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:00 | tzag_elita | power-gpu | mover_ci_m_demographics | f4 | Training | 1 | 365214 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210018_mover_ci_m_demographics_f4/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 21:00 | tzag_elita | power-gpu | mover_ci_m_demographics | f0 | Training | 2 | 365210 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_210014_mover_ci_m_demographics_f0/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 20:59 | tzag_elita | power-gpu | mover_ci_ref_demo | f4 | Training | 1 | 365185 | TypeError: unsupported operand type(s) for /: 'NoneType' and 'float' | tzag_elita/power-gpu |
| 11-18 20:59 | tzag_elita | power-gpu | mover_ci_ref_demo | f3 | Training | 1 | 365184 | ended FAILED (exit 1:0) | tzag_elita/power-gpu |
| 11-18 20:59 | tzag_elita | power-gpu | mover_ci_ref_demo | f1 | Training | 1 | 365183 | ended FAILED (exit 1:0) | tzag_elita/power-gpu |
| 11-18 20:58 | tzag_elita | power-gpu | mover_ci_ref_demo | f2 | Training | 1 | 365182 | ended FAILED (exit 1:0) | tzag_elita/power-gpu |
| 11-18 20:55 | tzag_elita | power-gpu | mover_ci_m_demographics | f0 | Training | 1 | 365186 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_205507_mover_ci_m_demographics_f0/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 20:55 | tzag_elita | power-gpu | mover_ci_m_demographics | f2 | Training | 1 | 365187 | ValueError: /shared/cycle4_iit_louidor_spot_prj/Runs/DCOE/mover_ci/run_20261118_205507_mover_ci_m_demographics_f2/data/train: f_patient.npy holds NaN (curated w | tzag_elita/power-gpu |
| 11-18 20:54 | tzag_elita | power-gpu | mover_ci_ref_demo | f0 | Training | 1 | 365147 | ended FAILED (exit 1:0) | tzag_elita/power-gpu |
| 11-13 04:17 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd9_k1536 | f2 | Training | 1 | 308585 | no new epoch for 2h00 | athena/rtx6k-shared |
| 11-13 04:12 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lr3e4 | f4 | Training | 1 | 308583 | no new epoch for 2h14 | athena/l40s-shared |
| 11-13 04:07 | athena | l40s-shared | frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lr3e4 | f3 | Training | 1 | 308574 | no new epoch for 2h33 | athena/l40s-shared |
| 11-10 14:20 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_10min | f4 | Curation | 3 | 304177 | 1 worker process(es) OOM-killed in its 16G cgroup after 28m | athena/l40s-shared |
| 11-10 13:46 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_5min | f3 | Curation | 2 | 304022 | 1 worker process(es) OOM-killed in its 16G cgroup after 54m | athena/l40s-shared |
| 11-10 13:35 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_5min | f1 | Curation | 2 | 304021 | 1 worker process(es) OOM-killed in its 16G cgroup after 44m | athena/l40s-shared |
| 11-10 12:40 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_10min | f0 | Curation | 2 | 303971 | 2 worker process(es) OOM-killed in its 16G cgroup after 19m | athena/l40s-shared |
| 11-10 12:40 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_10min | f4 | Curation | 1 | 303911 | 2 worker process(es) OOM-killed in its 16G cgroup after 13m | athena/rtx6k-shared,l40s-shared |
| 11-10 12:25 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_10min | f1 | Curation | 1 | 303909 | 1 worker process(es) OOM-killed in its 16G cgroup after 4m | athena/l40s-shared |
| 11-10 12:25 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_10min | f3 | Curation | 1 | 303910 | 1 worker process(es) OOM-killed in its 16G cgroup after 4m | athena/l40s-shared |
| 11-10 12:20 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10_10min | f2 | Curation | 1 | 303908 | 1 worker process(es) OOM-killed in its 16G cgroup after 24m | athena/l40s-shared |
| 11-10 09:57 | athena | rtx6k-shared | frames_v3_cv5_ctx_unithours | f4 | Training | 8 | 303401 | no new epoch for 6h51 | given up (Failed) |
| 11-10 03:06 | athena | rtx6k-shared | frames_v3_cv5_ctx_unithours | f4 | Training | 7 | 303298 | no new epoch for 2h03 | athena/rtx6k-shared |
| 11-10 01:02 | athena | rtx6k-shared | frames_v3_cv5_ctx_unithours | f4 | Training | 6 | 303128 | no new epoch for 2h00 | athena/rtx6k-shared |
| 11-09 22:26 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10 | f1 | Curation | 8 | 302894 | TIMEOUT | tzag_elita/cpu |
| 11-09 21:40 | athena | a100-public | frames_v3_cv5_ctx_unithours | f4 | Training | 5 | 302772 | no new epoch for 2h04 | athena/rtx6k-shared |
| 11-09 19:30 | athena | a100-public | frames_v3_cv5_mcvp1hz_top5 | f3 | Training | 1 | 302751 | no new epoch for 2h03 | athena/a100-public |
| 11-09 17:59 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_top10 | f1 | Curation | 6 | 302824 | 1 worker process(es) OOM-killed in its 16G cgroup after 24m | athena/rtx6k-shared,l40s-shared |
| 11-09 17:09 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10 | f1 | Curation | 4 | 302760 | 1 worker process(es) OOM-killed in its 16G cgroup after 24m | athena/rtx6k-shared,l40s-shared |
| 11-09 16:18 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10 | f1 | Curation | 2 | 302712 | 1 worker process(es) OOM-killed in its 16G cgroup after 21m | athena/rtx6k-shared,l40s-shared |
| 11-09 15:58 | athena | rtx6k-shared | frames_v3_cv5_mcvp1hz_cond_any | f1 | Curation | 3 | 302615 | no new patient for 1h01 | athena/a100-public |
| 11-09 15:53 | athena | a100-public | frames_v3_cv5_mcvp1hz_top5 | f4 | Curation | 3 | 302675 | 1 worker process(es) OOM-killed in its 16G cgroup after 14m | athena/rtx6k-shared,l40s-shared |
| 11-09 15:38 | athena | a100-public | frames_v3_cv5_ctx_unithours | f4 | Curation | 6 | 302666 | 1 worker process(es) OOM-killed in its 16G cgroup after 18m | athena/l40s-shared |
| 11-09 15:38 | athena | a100-public | frames_v3_cv5_mcvp1hz_top5 | f1 | Curation | 3 | 302663 | 2 worker process(es) OOM-killed in its 16G cgroup after 18m | athena/rtx6k-shared,l40s-shared |
| 11-09 15:38 | athena | a100-public | frames_v3_cv5_mcvp1hz_top5 | f3 | Curation | 3 | 302664 | 2 worker process(es) OOM-killed in its 16G cgroup after 18m | athena/l40s-shared |
| 11-09 15:08 | athena | a100-public | frames_v3_cv5_mcvp1hz_top5 | f4 | Curation | 1 | 302367 | 1 worker process(es) OOM-killed in its 16G cgroup after 11m | athena/rtx6k-shared,l40s-shared |
| 11-09 14:57 | athena | a100-public | frames_v3_cv5_mcvp1hz_cond_any | f1 | Curation | 2 | 302361 | 2 worker process(es) OOM-killed in its 16G cgroup after 1h06 | athena/rtx6k-shared |
| 11-09 14:57 | athena | a100-public | frames_v3_cv5_mcvp1hz_cond_any_units3 | f4 | Curation | 2 | 302362 | 2 worker process(es) OOM-killed in its 16G cgroup after 1h06 | athena/l40s-shared |
| 11-09 14:57 | athena | a100-public | frames_v3_cv5_ctx_unithours | f4 | Curation | 4 | 302368 | 6 worker process(es) OOM-killed in its 16G cgroup after 1h06 | athena/rtx6k-shared,l40s-shared |
| 11-09 14:57 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10 | f0 | Curation | 2 | 302363 | 2 worker process(es) OOM-killed in its 16G cgroup after 1h06 | athena/l40s-shared |
| 11-09 14:57 | athena | a100-public | frames_v3_cv5_mcvp1hz_top10 | f2 | Curation | 2 | 302364 | 4 worker process(es) OOM-killed in its 16G cgroup after 1h06 | athena/rtx6k-shared |
| 11-09 14:57 | athena | a100-public | frames_v3_cv5_mcvp1hz_top5 | f1 | Curation | 1 | 302365 | 4 worker process(es) OOM-killed in its 16G cgroup after 1h06 | athena/rtx6k-shared,l40s-shared |
| 11-09 14:57 | athena | a100-public | frames_v3_cv5_mcvp1hz_top5 | f3 | Curation | 1 | 302366 | 4 worker process(es) OOM-killed in its 16G cgroup after 1h06 | athena/rtx6k-shared,l40s-shared |
| 11-09 07:23 | tzag_elita | power-gpu | frames_v3_cv5_ctx_unithours | f4 | Training | 4 | 331374 | FAILED | athena/a100-public |
| 11-09 05:45 | tzag_elita | power-gpu | frames_v3_cv5_ctx_unithours | f4 | Training | 3 | 330966 | gave up on the curator lock of pap_ecg-cvp_PAPcv5_f4_train_bbc049a1cfc0 held by job 319713 | tzag_elita/power-gpu |
| 11-09 02:29 | tzag_elita | power-gpu | frames_v3_cv5_ctx_unithours | f4 | Training | 2 | 329216 | gave up on the curator lock of pap_ecg-cvp_PAPcv5_f4_train_bbc049a1cfc0 held by job 319713 | tzag_elita/power-gpu |
| 11-08 19:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_cond_known | f1 | Curation | 1 | 300849 | FAILED | tzag_elita/cpu |
| 11-08 19:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_cond_known | f3 | Curation | 1 | 300850 | FAILED | tzag_elita/cpu |
| 11-08 19:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_cond_any | f4 | Curation | 1 | 300844 | FAILED | tzag_elita/cpu |
| 11-08 19:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_cond_known | f2 | Curation | 1 | 300848 | FAILED | tzag_elita/cpu |
| 11-08 19:09 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_cond_known | f0 | Curation | 1 | 300847 | FAILED | tzag_elita/cpu |
| 11-08 19:08 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_cond_any_units3 | f3 | Curation | 2 | 300846 | FAILED | tzag_elita/cpu |
| 11-08 19:08 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_cond_any | f0 | Curation | 2 | 300839 | FAILED | tzag_elita/cpu |
| 11-08 19:08 | athena | a100-public,rtx6k-shared,l40s-shared,l40s-public | frames_v3_cv5_mcvp1hz_cond_any | f2 | Curation | 2 | 300842 | FAILED | tzag_elita/cpu |
| 11-08 16:09 | tzag_elita | sandbox | frames_v3_cv5_ctx_drugs | f0 | Training | 3 | 328397 | hit the time limit after 04:00:28 on sandbox | tzag_elita/power-gpu |
| 11-08 15:56 | tzag_elita | power-gpu | frames_v3_cv5_ctx_rhythmvent | f3 | Training | 1 | 328814 | ended CANCELLED (exit 0:0) | tzag_elita/power-gpu |
| 11-08 15:56 | tzag_elita | power-gpu | frames_v3_cv5_ctx_unithours | f4 | Training | 1 | 328751 | ended CANCELLED (exit 0:0) | tzag_elita/power-gpu |
| 11-08 15:56 | tzag_elita | power-gpu | frames_v3_cv5_ctx_all | f1 | Training | 1 | 328919 | ended CANCELLED (exit 0:0) | tzag_elita/power-gpu |
| 11-08 15:53 | tzag_elita | sandbox | frames_v3_cv5_cond_any | f4 | Training | 2 | 328356 | hit the time limit after 04:00:03 on sandbox | tzag_elita/power-gpu |
| 11-08 15:41 | tzag_elita | cpu | frames_v3_cv5_ctx_all | f4 | Curation | 1 | 319715 | RERUN | tzag_elita/cpu |
| 11-08 15:11 | tzag_elita | cpu | frames_v3_cv5_ctx_rhythmvent | f4 | Curation | 1 | 328066 | RERUN | tzag_elita/cpu |
| 11-08 13:41 | tzag_elita | cpu | frames_v3_cv5_ctx_rhythmvent | f0 | Curation | 1 | 328062 | RERUN | tzag_elita/cpu |
| 11-08 11:06 | tzag_elita | cpu | frames_v3_cv5_ctx_unithours | f4 | Curation | 1 | 319713 | RERUN | tzag_elita/cpu |

## Transfers

| Sweep | Fold | From | To | Status | Started | Took | Attempts | Error |
|---|---|---|---|---|---|---|---|---|
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3 | f3 | athena | tzag_elita | done | 12-21 19:52 | 1m | 1 | ly after 10 min.
Questions: hpc-admin@technion.ac.il
Connection closed by 172.25.0.202 port 22
kex_exchange_identificati |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3 | f1 | athena | tzag_elita | done | 12-21 19:52 | 1m | 1 | ly after 10 min.
Questions: hpc-admin@technion.ac.il
Connection closed by 172.25.0.202 port 22
kex_exchange_identificati |
| mimic_all_ecg_mcvpmed60_cond3_ppvwave_wd3_loglabel | f4 | athena | tzag_elita | done | 12-21 17:29 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f4 | athena | tzag_elita | done | 12-21 17:29 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_cond3_ppvwave_wd3_loglabel | f2 | athena | tzag_elita | done | 12-21 17:18 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_cond3_ppvwave_wd3_loglabel | f3 | athena | tzag_elita | done | 12-21 17:04 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f1 | athena | tzag_elita | done | 12-21 16:58 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_cond3_ppvwave_wd3_loglabel | f0 | athena | tzag_elita | done | 12-21 16:50 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_cond3_ppvwave_wd3_loglabel | f1 | athena | tzag_elita | done | 12-21 16:46 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f2 | athena | tzag_elita | done | 12-21 16:36 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f3 | athena | tzag_elita | done | 12-21 16:21 | 1m | 1 |  |
| mimic_all_ecg_mcvpmed60_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f0 | athena | tzag_elita | done | 12-21 16:16 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_5min | f3 | athena | tzag_elita | done | 12-21 15:55 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_5min | f1 | athena | tzag_elita | done | 12-21 15:54 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks1 | f4 | athena | tzag_elita | done | 12-21 15:54 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks1 | f3 | athena | tzag_elita | done | 12-21 15:52 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks1 | f1 | athena | tzag_elita | done | 12-21 15:52 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks1 | f2 | athena | tzag_elita | done | 12-21 15:51 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks1 | f0 | athena | tzag_elita | done | 12-21 15:51 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks1 | f4 | athena | tzag_elita | done | 12-21 15:49 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks1 | f3 | athena | tzag_elita | done | 12-21 15:49 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks1 | f1 | athena | tzag_elita | done | 12-21 15:48 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks1 | f2 | athena | tzag_elita | done | 12-21 15:48 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks1 | f0 | athena | tzag_elita | done | 12-21 15:46 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_mae | f4 | athena | tzag_elita | done | 12-21 15:46 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_mae | f3 | athena | tzag_elita | done | 12-21 15:45 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_mae | f1 | athena | tzag_elita | done | 12-21 15:45 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_mae | f2 | athena | tzag_elita | done | 12-21 15:43 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_mae | f0 | athena | tzag_elita | done | 12-21 15:43 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3 | f4 | athena | tzag_elita | done | 12-21 15:41 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3 | f3 | athena | tzag_elita | done | 12-21 15:41 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3 | f1 | athena | tzag_elita | done | 12-21 15:40 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3 | f2 | athena | tzag_elita | done | 12-21 15:40 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3 | f0 | athena | tzag_elita | done | 12-21 15:38 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_echo | f4 | athena | tzag_elita | done | 12-21 15:38 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_echo | f3 | athena | tzag_elita | done | 12-21 15:37 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_echo | f1 | athena | tzag_elita | done | 12-21 15:37 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_echo | f2 | athena | tzag_elita | done | 12-21 15:35 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_echo | f0 | athena | tzag_elita | done | 12-21 15:35 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_noecg | f4 | athena | tzag_elita | done | 12-21 15:34 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_noecg | f3 | athena | tzag_elita | done | 12-21 15:34 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_noecg | f1 | athena | tzag_elita | done | 12-21 15:32 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_noecg | f2 | athena | tzag_elita | done | 12-21 15:32 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_noecg | f0 | athena | tzag_elita | done | 12-21 15:31 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd9_k1536 | f4 | athena | tzag_elita | done | 12-21 15:31 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd9_k1536 | f3 | athena | tzag_elita | done | 12-21 15:29 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd9_k1536 | f1 | athena | tzag_elita | done | 12-21 15:29 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd9_k1536 | f2 | athena | tzag_elita | done | 12-21 15:28 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd9_k1536 | f0 | athena | tzag_elita | done | 12-21 15:28 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lr3e4 | f4 | athena | tzag_elita | done | 12-21 15:26 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lr3e4 | f3 | athena | tzag_elita | done | 12-21 15:26 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lr3e4 | f1 | athena | tzag_elita | done | 12-21 15:25 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lr3e4 | f2 | athena | tzag_elita | done | 12-21 15:25 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lr3e4 | f0 | athena | tzag_elita | done | 12-21 15:23 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lvl | f4 | athena | tzag_elita | done | 12-21 15:23 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lvl | f1 | athena | tzag_elita | done | 12-21 15:21 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lvl | f2 | athena | tzag_elita | done | 12-21 15:21 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lvl | f0 | athena | tzag_elita | done | 12-21 15:20 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks2 | f4 | athena | tzag_elita | done | 12-21 15:20 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks2 | f3 | athena | tzag_elita | done | 12-21 15:18 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks2 | f1 | athena | tzag_elita | done | 12-21 15:18 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks2 | f2 | athena | tzag_elita | done | 12-21 15:17 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks2 | f0 | athena | tzag_elita | done | 12-21 15:17 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks1 | f4 | athena | tzag_elita | done | 12-21 15:15 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks1 | f3 | athena | tzag_elita | done | 12-21 15:15 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks1 | f1 | athena | tzag_elita | done | 12-21 15:11 | 2m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks1 | f2 | athena | tzag_elita | done | 12-21 15:11 | 2m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_ks1 | f0 | athena | tzag_elita | done | 12-21 15:09 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd2_nocw | f4 | athena | tzag_elita | done | 12-21 15:09 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd2_nocw | f3 | athena | tzag_elita | done | 12-21 15:07 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd1p5 | f1 | athena | tzag_elita | done | 12-21 15:07 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd1p5 | f2 | athena | tzag_elita | done | 12-21 15:06 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd1p5 | f0 | athena | tzag_elita | done | 12-21 15:06 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ridgecv | f4 | athena | tzag_elita | done | 12-21 15:04 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ridgecv | f3 | athena | tzag_elita | done | 12-21 15:04 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ridgecv | f1 | athena | tzag_elita | done | 12-21 15:03 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ridgecv | f2 | athena | tzag_elita | done | 12-21 15:03 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ridgecv | f0 | athena | tzag_elita | done | 12-21 15:01 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks2 | f4 | athena | tzag_elita | done | 12-21 15:01 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks2 | f3 | athena | tzag_elita | done | 12-21 14:59 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks2 | f1 | athena | tzag_elita | done | 12-21 14:59 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks2 | f2 | athena | tzag_elita | done | 12-21 14:58 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks2 | f0 | athena | tzag_elita | done | 12-21 14:58 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks1 | f4 | athena | tzag_elita | done | 12-21 14:54 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks1 | f3 | athena | tzag_elita | done | 12-21 14:54 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks1 | f1 | athena | tzag_elita | done | 12-21 14:49 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks1 | f2 | athena | tzag_elita | done | 12-21 14:49 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_ks1 | f0 | athena | tzag_elita | done | 12-21 14:44 | 2m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd4 | f4 | athena | tzag_elita | done | 12-21 14:44 | 2m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd4 | f3 | athena | tzag_elita | done | 12-21 14:39 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd4 | f1 | athena | tzag_elita | done | 12-21 14:39 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd4 | f2 | athena | tzag_elita | done | 12-21 14:34 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd4 | f0 | athena | tzag_elita | done | 12-21 14:34 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd0p4 | f4 | athena | tzag_elita | done | 12-21 14:29 | 2m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd0p4 | f3 | athena | tzag_elita | done | 12-21 14:29 | 2m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd0p4 | f1 | athena | tzag_elita | done | 12-21 14:24 | 2m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd0p4 | f2 | athena | tzag_elita | done | 12-21 14:24 | 2m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_wd0p4 | f0 | athena | tzag_elita | done | 12-21 14:19 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd30 | f4 | athena | tzag_elita | done | 12-21 14:19 | 1m | 2 | ly after 10 min.
Questions: hpc-admin@technion.ac.il
Connection closed by 172.25.0.202 port 22
kex_exchange_identificati |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd30 | f3 | athena | tzag_elita | done | 12-21 14:15 | 1m | 2 | ly after 10 min.
Questions: hpc-admin@technion.ac.il
Connection closed by 172.25.0.202 port 22
kex_exchange_identificati |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd30 | f1 | athena | tzag_elita | done | 12-21 14:15 | 1m | 2 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd30 | f2 | athena | tzag_elita | done | 12-21 14:05 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd30 | f0 | athena | tzag_elita | done | 12-21 13:59 | 5m | 2 | ly after 10 min.
Questions: hpc-admin@technion.ac.il
Connection closed by 172.25.0.202 port 22
kex_exchange_identificati |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3 | f4 | athena | tzag_elita | done | 12-21 13:59 | 5m | 2 | ly after 10 min.
Questions: hpc-admin@technion.ac.il
Connection closed by 172.25.0.202 port 22
kex_exchange_identificati |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3 | f2 | athena | tzag_elita | done | 12-21 13:35 | 1m | 3 | ly after 10 min.
Questions: hpc-admin@technion.ac.il
Connection closed by 172.25.0.202 port 22
kex_exchange_identificati |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3 | f0 | athena | tzag_elita | done | 12-21 13:35 | 1m | 3 | ly after 10 min.
Questions: hpc-admin@technion.ac.il
Connection closed by 172.25.0.202 port 22
kex_exchange_identificati |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_60min | f4 | athena | tzag_elita | done | 12-21 13:20 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_60min | f3 | athena | tzag_elita | done | 12-21 13:20 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_60min | f1 | athena | tzag_elita | done | 12-21 13:15 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_60min | f2 | athena | tzag_elita | done | 12-21 13:15 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_60min | f0 | athena | tzag_elita | done | 12-21 13:10 | 3m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae | f4 | athena | tzag_elita | done | 12-21 13:10 | 3m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae | f3 | athena | tzag_elita | done | 12-21 13:04 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae | f1 | athena | tzag_elita | done | 12-21 13:04 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae | f2 | athena | tzag_elita | done | 12-21 12:59 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae | f0 | athena | tzag_elita | done | 12-21 12:59 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_gru1hz | f4 | athena | tzag_elita | done | 12-21 12:54 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_gru1hz | f3 | athena | tzag_elita | done | 12-21 12:54 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_gru1hz | f1 | athena | tzag_elita | done | 12-21 12:49 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_gru1hz | f2 | athena | tzag_elita | done | 12-21 12:49 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_gru1hz | f0 | athena | tzag_elita | done | 12-21 12:32 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave | f4 | athena | tzag_elita | done | 12-21 12:32 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave | f3 | athena | tzag_elita | done | 12-21 12:27 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave | f1 | athena | tzag_elita | done | 12-21 12:27 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave | f2 | athena | tzag_elita | done | 12-21 12:22 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top5 | f4 | athena | tzag_elita | done | 12-21 12:22 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top5 | f3 | athena | tzag_elita | done | 12-21 12:17 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top5 | f1 | athena | tzag_elita | done | 12-21 12:17 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10 | f2 | athena | tzag_elita | done | 12-21 12:12 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10 | f0 | athena | tzag_elita | done | 12-21 12:12 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave | f0 | athena | tzag_elita | done | 12-21 12:07 | 3m | 1 |  |
| frames_v3_cv5_mcvp1hz_cond_any_units3 | f4 | athena | tzag_elita | done | 12-21 12:07 | 3m | 1 |  |
| frames_v3_cv5_ctx_all | f3 | tzag_elita | athena | done | 12-21 12:02 | 5m | 1 | run dir not under the source runs root |
| mimic_all_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f4 | tzag_elita | athena | done | 12-18 15:56 | 5m | 1 |  |
| mimic_all_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f3 | tzag_elita | athena | done | 12-18 15:46 | 5m | 1 |  |
| mimic_all_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f1 | tzag_elita | athena | done | 12-18 15:42 | 0m | 2 |  |
| mimic_all_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f2 | tzag_elita | athena | done | 12-18 15:29 | 5m | 1 |  |
| mimic_all_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f0 | tzag_elita | athena | done | 12-18 15:14 | 5m | 1 |  |
| mimic_cc_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f1 | tzag_elita | athena | done | 12-18 15:03 | 4m | 1 |  |
| mimic_cc_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f4 | tzag_elita | athena | done | 12-18 14:53 | 5m | 1 |  |
| mimic_cc_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f3 | tzag_elita | athena | done | 12-18 14:48 | 5m | 1 |  |
| mimic_cc_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f2 | tzag_elita | athena | done | 12-18 10:17 | 4m | 1 |  |
| mimic_cc_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f0 | tzag_elita | athena | done | 12-18 10:12 | 4m | 1 |  |
| mimic_csru_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f4 | tzag_elita | athena | done | 12-18 10:12 | 4m | 1 |  |
| mimic_csru_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f3 | tzag_elita | athena | done | 12-18 10:07 | 5m | 1 |  |
| mimic_csru_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f1 | tzag_elita | athena | done | 12-18 10:02 | 4m | 1 |  |
| mimic_csru_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f2 | tzag_elita | athena | done | 12-18 10:02 | 4m | 1 |  |
| mimic_csru_mcvp1hz_30min_cond3_ppvwave_wd3_loglabel | f0 | tzag_elita | athena | done | 12-18 09:57 | 5m | 1 |  |
| mimic_all_hz1_mh_pre60_lin | f4 | tzag_elita | athena | done | 12-17 20:39 | 4m | 1 |  |
| mimic_all_hz1_mh_pre60_lin | f3 | tzag_elita | athena | done | 12-17 20:39 | 4m | 1 |  |
| mimic_all_hz1_mh_pre60_lin | f1 | tzag_elita | athena | done | 12-17 20:33 | 5m | 1 |  |
| mimic_all_hz1_mh_pre60_lin | f2 | tzag_elita | athena | done | 12-17 20:33 | 5m | 1 |  |
| mimic_all_hz1_mh_pre60_lin | f0 | tzag_elita | athena | done | 12-17 20:28 | 4m | 1 |  |
| joint_all_hz1_mh_pre60_lin | f4 | tzag_elita | athena | done | 12-17 20:28 | 4m | 1 |  |
| joint_all_hz1_mh_pre60_lin | f3 | tzag_elita | athena | done | 12-17 20:23 | 4m | 1 |  |
| joint_all_hz1_mh_pre60_lin | f1 | tzag_elita | athena | done | 12-17 20:19 | 8m | 1 |  |
| joint_all_hz1_mh_pre60_lin | f0 | tzag_elita | athena | done | 12-17 20:19 | 4m | 1 |  |
| joint_all_hz1_mh_pre60_lin | f2 | tzag_elita | athena | done | 12-17 20:14 | 5m | 1 |  |
| joint_cc_hz1_mh_pre60_lin | f4 | tzag_elita | athena | done | 12-17 19:48 | 5m | 1 |  |
| joint_cc_hz1_mh_pre60_lin | f3 | tzag_elita | athena | done | 12-17 19:48 | 5m | 1 |  |
| mimic_cc_hz1_mh_pre60_lin | f4 | tzag_elita | athena | done | 12-17 19:38 | 4m | 1 |  |
| mimic_cc_hz1_mh_pre60_lin | f1 | tzag_elita | athena | done | 12-17 19:38 | 4m | 1 |  |
| mimic_cc_hz1_mh_pre60_lin | f3 | tzag_elita | athena | done | 12-17 19:33 | 4m | 1 |  |
| mimic_cc_hz1_mh_pre60_lin | f2 | tzag_elita | athena | done | 12-17 19:33 | 4m | 1 |  |
| mimic_cc_hz1_mh_pre60_lin | f0 | tzag_elita | athena | done | 12-17 19:28 | 5m | 1 |  |
| joint_cc_hz1_mh_pre60_lin | f1 | tzag_elita | athena | done | 12-17 19:28 | 5m | 1 |  |
| joint_cc_hz1_mh_pre60_lin | f2 | tzag_elita | athena | done | 12-17 19:22 | 4m | 1 |  |
| joint_cc_hz1_mh_pre60_lin | f0 | tzag_elita | athena | done | 12-17 19:22 | 4m | 1 |  |
| mimic_csru_hz1_mh_pre60_lin | f4 | tzag_elita | athena | done | 12-17 19:19 | 3m | 1 |  |
| mimic_csru_hz1_mh_pre60_lin | f3 | tzag_elita | athena | done | 12-17 19:19 | 3m | 1 |  |
| mimic_csru_hz1_mh_pre60_lin | f1 | tzag_elita | athena | done | 12-17 19:13 | 5m | 1 |  |
| mimic_csru_hz1_mh_pre60_lin | f2 | tzag_elita | athena | done | 12-17 19:13 | 5m | 1 |  |
| mimic_csru_hz1_mh_pre60_lin | f0 | tzag_elita | athena | done | 12-17 19:08 | 4m | 1 |  |
| joint_csru_hz1_mh_pre60_lin | f4 | tzag_elita | athena | done | 12-17 19:08 | 4m | 1 |  |
| joint_csru_hz1_mh_pre60_lin | f3 | tzag_elita | athena | done | 12-17 19:03 | 5m | 1 |  |
| joint_csru_hz1_mh_pre60_lin | f1 | tzag_elita | athena | done | 12-17 19:03 | 5m | 1 |  |
| joint_csru_hz1_mh_pre60_lin | f2 | tzag_elita | athena | done | 12-17 18:58 | 4m | 1 |  |
| joint_csru_hz1_mh_pre60_lin | f0 | tzag_elita | athena | done | 12-17 18:58 | 4m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_lin | f4 | tzag_elita | athena | done | 12-17 17:56 | 4m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_lin | f3 | tzag_elita | athena | done | 12-17 17:56 | 4m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_lin | f1 | tzag_elita | athena | done | 12-17 17:50 | 5m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_lin | f2 | tzag_elita | athena | done | 12-17 17:50 | 5m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_lin | f0 | tzag_elita | athena | done | 12-17 17:40 | 9m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_gbdt | f4 | tzag_elita | athena | done | 12-17 17:40 | 9m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_gbdt | f3 | tzag_elita | athena | done | 12-17 17:35 | 5m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_gbdt | f1 | tzag_elita | athena | done | 12-17 17:35 | 5m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_gbdt | f2 | tzag_elita | athena | done | 12-17 17:30 | 4m | 1 |  |
| frames_v3_cv5_hz1_mh_pre5x60_gbdt | f0 | tzag_elita | athena | done | 12-17 17:30 | 4m | 1 |  |
| frames_v3_cv5_hz1_mh_pre60_lin | f4 | tzag_elita | athena | done | 12-17 15:36 | 4m | 1 |  |
| frames_v3_cv5_hz1_mh_pre60_lin | f3 | tzag_elita | athena | done | 12-17 15:31 | 4m | 1 |  |
| frames_v3_cv5_hz1_mh_pre60_lin | f1 | tzag_elita | athena | done | 12-17 15:31 | 4m | 1 |  |
| frames_v3_cv5_hz1_mh_pre60_lin | f2 | tzag_elita | athena | done | 12-17 15:26 | 5m | 1 |  |
| frames_v3_cv5_hz1_mh_pre60_lin | f0 | tzag_elita | athena | done | 12-17 15:26 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f3 | athena | tzag_elita | done | 11-19 03:09 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune2_q40_wd0p1_ks1 | f2 | athena | tzag_elita | done | 11-19 03:04 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd10 | f1 | athena | tzag_elita | done | 11-17 18:40 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd10 | f0 | athena | tzag_elita | done | 11-17 18:28 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd10 | f3 | athena | tzag_elita | done | 11-17 18:23 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd5 | f4 | athena | tzag_elita | done | 11-17 18:18 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd10 | f2 | athena | tzag_elita | done | 11-17 18:03 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd5 | f3 | athena | tzag_elita | done | 11-17 17:47 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_causaldx | f4 | athena | tzag_elita | done | 11-17 17:42 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_causaldx | f2 | athena | tzag_elita | done | 11-17 17:32 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_causaldx | f0 | athena | tzag_elita | done | 11-17 17:32 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_causaldx | f3 | athena | tzag_elita | done | 11-17 17:22 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_mae_causaldx | f1 | athena | tzag_elita | done | 11-17 17:22 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_q40_wd0p1 | f4 | athena | tzag_elita | done | 11-17 17:02 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_q40_wd0p1 | f3 | athena | tzag_elita | done | 11-17 16:57 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_q40_wd0p1 | f1 | athena | tzag_elita | done | 11-17 16:57 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_q40_wd0p1 | f2 | athena | tzag_elita | done | 11-17 16:47 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_q40_wd0p1 | f0 | athena | tzag_elita | done | 11-17 16:22 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd3_invstd | f4 | athena | tzag_elita | done | 11-17 16:22 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd3_invstd | f1 | athena | tzag_elita | done | 11-17 16:17 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd3_invstd | f0 | athena | tzag_elita | done | 11-17 16:02 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd3_invstd | f3 | athena | tzag_elita | done | 11-17 15:53 | 3m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd3_invstd | f2 | athena | tzag_elita | done | 11-17 15:26 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd5 | f1 | athena | tzag_elita | done | 11-17 15:26 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd10 | f4 | athena | tzag_elita | done | 11-17 15:11 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd5 | f2 | athena | tzag_elita | done | 11-17 14:36 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd5 | f0 | athena | tzag_elita | done | 11-17 14:12 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd1 | f4 | athena | tzag_elita | done | 11-17 14:07 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd1 | f1 | athena | tzag_elita | done | 11-17 13:47 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd1 | f0 | athena | tzag_elita | done | 11-17 13:31 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd1 | f3 | athena | tzag_elita | done | 11-17 13:06 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_tune_wd1 | f2 | athena | tzag_elita | done | 11-17 13:06 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q60 | f4 | athena | tzag_elita | done | 11-17 08:57 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q60 | f1 | athena | tzag_elita | done | 11-17 08:52 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q60 | f3 | athena | tzag_elita | done | 11-17 08:37 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_all | f1 | athena | tzag_elita | done | 11-17 08:31 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_all | f0 | athena | tzag_elita | done | 11-17 08:21 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_all | f4 | athena | tzag_elita | done | 11-17 08:16 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_all | f3 | athena | tzag_elita | done | 11-17 08:11 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_all | f2 | athena | tzag_elita | done | 11-17 07:46 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q60 | f2 | athena | tzag_elita | done | 11-17 07:05 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q60 | f0 | athena | tzag_elita | done | 11-17 07:05 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q40 | f3 | athena | tzag_elita | done | 11-17 07:00 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q40 | f1 | athena | tzag_elita | done | 11-17 06:55 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q40 | f4 | athena | tzag_elita | done | 11-17 06:45 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q40 | f0 | athena | tzag_elita | done | 11-17 06:17 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks2 | f4 | athena | tzag_elita | done | 11-17 06:12 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_q40 | f2 | athena | tzag_elita | done | 11-17 06:02 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks2 | f3 | athena | tzag_elita | done | 11-17 05:47 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks2 | f1 | athena | tzag_elita | done | 11-17 05:42 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks2 | f2 | athena | tzag_elita | done | 11-17 05:42 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks2 | f0 | athena | tzag_elita | done | 11-17 05:32 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks2 | f3 | athena | tzag_elita | done | 11-17 05:02 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks2 | f4 | athena | tzag_elita | done | 11-17 04:57 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks2 | f0 | athena | tzag_elita | done | 11-17 04:47 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks2 | f1 | athena | tzag_elita | done | 11-17 04:37 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_ks2 | f2 | athena | tzag_elita | done | 11-17 04:37 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks2 | f4 | athena | tzag_elita | done | 11-17 04:26 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks2 | f3 | athena | tzag_elita | done | 11-17 04:11 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks2 | f1 | athena | tzag_elita | done | 11-17 04:06 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks2 | f2 | athena | tzag_elita | done | 11-17 04:06 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ks2 | f0 | athena | tzag_elita | done | 11-17 03:46 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks1 | f4 | athena | tzag_elita | done | 11-17 03:46 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks1 | f1 | athena | tzag_elita | done | 11-17 03:41 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks1 | f0 | athena | tzag_elita | done | 11-17 03:32 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks1 | f3 | athena | tzag_elita | done | 11-17 03:16 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_abl_wd3_ks1 | f2 | athena | tzag_elita | done | 11-17 02:45 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond4_ppvwave_wd3_loglabel | f4 | tzag_elita | athena | done | 11-14 21:36 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond4_ppvwave_wd3_loglabel | f3 | tzag_elita | athena | done | 11-14 21:31 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond4_ppvwave_wd3_loglabel | f1 | tzag_elita | athena | done | 11-14 21:26 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond4_ppvwave_wd3_loglabel | f2 | tzag_elita | athena | done | 11-14 21:21 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond4_ppvwave_wd3_loglabel | f0 | tzag_elita | athena | done | 11-14 21:10 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_loglabel | f4 | tzag_elita | athena | done | 11-13 20:07 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_expout | f4 | tzag_elita | athena | done | 11-13 20:02 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_loglabel | f3 | tzag_elita | athena | done | 11-13 20:02 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_expout | f3 | tzag_elita | athena | done | 11-13 19:57 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3 | f4 | tzag_elita | athena | done | 11-13 19:57 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_expout | f1 | tzag_elita | athena | done | 11-13 19:52 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3 | f3 | tzag_elita | athena | done | 11-13 19:52 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_expout | f2 | tzag_elita | athena | done | 11-13 19:47 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond5_ppvwave_wd3 | f4 | tzag_elita | athena | done | 11-13 19:47 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_expout | f0 | tzag_elita | athena | done | 11-13 19:42 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_loglabel | f1 | tzag_elita | athena | done | 11-13 19:37 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3 | f1 | tzag_elita | athena | done | 11-13 19:36 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_loglabel | f2 | tzag_elita | athena | done | 11-13 19:32 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond5_ppvwave_wd3 | f3 | tzag_elita | athena | done | 11-13 19:31 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3_loglabel | f0 | tzag_elita | athena | done | 11-13 19:27 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond5_ppvwave_wd3 | f1 | tzag_elita | athena | done | 11-13 19:27 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3 | f2 | tzag_elita | athena | done | 11-13 19:16 | 4m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond6_ppvwave_wd3 | f0 | tzag_elita | athena | done | 11-13 19:11 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond5_ppvwave_wd3 | f2 | tzag_elita | athena | done | 11-13 19:11 | 5m | 1 |  |
| frames_v3_cv5_cardiac_mcvp1hz_20min_cond5_ppvwave_wd3 | f0 | tzag_elita | athena | done | 11-13 18:11 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_trainval | f4 | tzag_elita | athena | done | 11-13 01:01 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_trainval | f3 | tzag_elita | athena | done | 11-13 00:50 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_trainval | f1 | tzag_elita | athena | done | 11-13 00:45 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_trainval | f2 | tzag_elita | athena | done | 11-13 00:22 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_trainval | f0 | tzag_elita | athena | done | 11-13 00:22 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd2_nocw | f1 | tzag_elita | athena | done | 11-13 00:12 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd3_lvl | f3 | tzag_elita | athena | done | 11-13 00:02 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd2_nocw | f2 | tzag_elita | athena | done | 11-12 23:47 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd2_nocw | f0 | tzag_elita | athena | done | 11-12 23:41 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd1p5 | f4 | tzag_elita | athena | done | 11-12 23:21 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min_ppvwave_wd1p5 | f3 | tzag_elita | athena | done | 11-12 23:11 | 5m | 1 |  |
| mover_cv5_mini_ecg_abp | f4 | tzag_elita | athena | done | 11-12 11:16 | 4m | 1 |  |
| mover_cv5_mini_ecg_abp | f3 | tzag_elita | athena | done | 11-12 11:16 | 4m | 1 |  |
| mover_cv5_mini_ecg_abp | f1 | tzag_elita | athena | done | 11-12 11:11 | 4m | 1 |  |
| mover_cv5_mini_ecg_abp | f2 | tzag_elita | athena | done | 11-12 11:11 | 4m | 1 |  |
| mover_cv5_mini_ecg | f4 | tzag_elita | athena | done | 11-12 11:06 | 5m | 1 |  |
| mover_cv5_mini_ecg_abp | f0 | tzag_elita | athena | done | 11-12 10:56 | 5m | 1 |  |
| mover_cv5_mini_ecg | f3 | tzag_elita | athena | done | 11-12 10:51 | 4m | 1 |  |
| mover_cv5_mini_ecg | f1 | tzag_elita | athena | done | 11-12 10:46 | 5m | 1 |  |
| mover_cv5_mini_ecg | f2 | tzag_elita | athena | done | 11-12 10:46 | 5m | 1 |  |
| mover_cv5_mini_ecg | f0 | tzag_elita | athena | done | 11-12 10:36 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top15 | f4 | tzag_elita | athena | done | 11-10 19:56 | 10m | 1 |  |
| frames_v3_cv5_mcvp1hz_top15 | f3 | tzag_elita | athena | done | 11-10 19:18 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10 | f1 | tzag_elita | athena | done | 11-10 19:18 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top15 | f1 | tzag_elita | athena | done | 11-10 19:13 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top15 | f2 | tzag_elita | athena | done | 11-10 19:03 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top15 | f0 | tzag_elita | athena | done | 11-10 19:03 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min | f4 | athena | tzag_elita | done | 11-10 17:02 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_25min | f3 | athena | tzag_elita | done | 11-10 16:52 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min | f1 | athena | tzag_elita | done | 11-10 16:32 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min | f3 | athena | tzag_elita | done | 11-10 16:22 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_10min | f4 | athena | tzag_elita | done | 11-10 16:22 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min | f2 | athena | tzag_elita | done | 11-10 15:56 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_30min | f0 | tzag_elita | athena | done | 11-10 15:56 | 15m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_25min | f4 | tzag_elita | athena | done | 11-10 15:47 | 9m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_25min | f1 | tzag_elita | athena | done | 11-10 15:46 | 9m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_25min | f2 | tzag_elita | athena | done | 11-10 15:36 | 10m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_25min | f0 | tzag_elita | athena | done | 11-10 15:36 | 10m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_10min | f3 | athena | tzag_elita | done | 11-10 15:21 | 0m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_10min | f1 | athena | tzag_elita | done | 11-10 14:46 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_10min | f0 | athena | tzag_elita | done | 11-10 14:31 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_5min | f4 | tzag_elita | athena | done | 11-10 14:21 | 25m | 2 |  |
| frames_v3_cv5_mcvp1hz_top10_10min | f2 | athena | tzag_elita | done | 11-10 13:56 | 4m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_5min | f2 | tzag_elita | athena | done | 11-10 13:06 | 15m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10_5min | f0 | tzag_elita | athena | done | 11-10 13:06 | 14m | 1 |  |
| frames_v3_cv5_mcvp1hz_cond_any | f1 | athena | tzag_elita | done | 11-09 19:01 | 5m | 1 |  |
| frames_v3_cv5_mcvp1hz_top5 | f2 | tzag_elita | athena | done | 11-09 15:14 | 15m | 1 |  |
| frames_v3_cv5_mcvp1hz_top10 | f4 | tzag_elita | athena | done | 11-09 15:14 | 15m | 1 |  |
| frames_v3_cv5_mcvp1hz_top5 | f0 | tzag_elita | athena | done | 11-09 14:57 | 16m | 2 |  |
| frames_v3_cv5_mcvp1hz_top10 | f3 | tzag_elita | athena | done | 11-09 14:57 | 16m | 2 |  |
| frames_v3_cv5_ctx_all | f2 | tzag_elita | athena | done | 11-09 11:32 | 5m | 4 |  |
| frames_v3_cv5_ctx_all | f0 | tzag_elita | athena | done | 11-09 10:12 | 16m | 3 |  |
| frames_v3_cv5_ctx_unithours | f3 | tzag_elita | athena | done | 11-09 09:47 | 14m | 3 |  |
| frames_v3_cv5_ctx_unithours | f1 | tzag_elita | athena | done | 11-09 06:20 | 1m | 1 |  |
| frames_v3_cv5_ctx_unithours | f2 | tzag_elita | athena | done | 11-09 06:05 | 1m | 1 |  |
| frames_v3_cv5_cond_known | f2 | tzag_elita | athena | done | 11-09 06:04 | 1m | 1 |  |
| frames_v3_cv5_ctx_unithours | f0 | tzag_elita | athena | done | 11-09 05:50 | 1m | 1 |  |
| frames_v3_cv5_cond_known | f0 | tzag_elita | athena | done | 11-09 05:49 | 2m | 1 |  |
| frames_v3_cv5_echo | f4 | tzag_elita | athena | done | 11-09 05:35 | 2m | 1 |  |
| frames_v3_cv5_echo | f3 | tzag_elita | athena | done | 11-09 05:19 | 30m | 1 |  |
| frames_v3_cv5_echo | f1 | tzag_elita | athena | done | 11-09 05:04 | 30m | 1 |  |
| frames_v3_cv5_cond_known | f3 | tzag_elita | athena | done | 11-09 05:04 | 1m | 1 |  |
| frames_v3_cv5_ctx_rhythmvent | f1 | tzag_elita | athena | done | 11-09 04:33 | 16m | 1 |  |
| frames_v3_cv5_cond_known | f1 | tzag_elita | athena | done | 11-09 04:33 | 30m | 1 |  |
| frames_v3_cv5_echo | f2 | tzag_elita | athena | done | 11-09 04:04 | 28m | 1 |  |
| frames_v3_cv5_ctx_rhythmvent | f3 | tzag_elita | athena | done | 11-09 03:50 | 29m | 1 |  |
| frames_v3_cv5_echo | f0 | tzag_elita | athena | done | 11-09 03:34 | 2m | 1 |  |
| frames_v3_cv5_ctx_all | f4 | tzag_elita | athena | done | 11-09 03:04 | 30m | 1 |  |
| frames_v3_cv5_mcvp1hz_cond_any_units3 | f3 | tzag_elita | athena | done | 11-09 02:33 | 2m | 1 |  |
| frames_v3_cv5_ctx_all | f1 | tzag_elita | athena | done | 11-09 02:19 | 15m | 1 |  |
| frames_v3_cv5_mcvp1hz_cond_any | f4 | tzag_elita | athena | done | 11-09 01:18 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_cond_any | f2 | tzag_elita | athena | done | 11-09 01:03 | 14m | 1 |  |
| frames_v3_cv5_ctx_rhythmvent | f4 | tzag_elita | athena | done | 11-09 00:49 | 14m | 1 |  |
| frames_v3_cv5_cond_known | f4 | tzag_elita | athena | done | 11-09 00:49 | 1m | 1 |  |
| frames_v3_cv5_mcvp1hz_cond_any | f0 | tzag_elita | athena | done | 11-09 00:18 | 14m | 1 |  |
| frames_v3_cv5_ctx_rhythmvent | f2 | tzag_elita | athena | done | 11-09 00:03 | 15m | 1 |  |
| frames_v3_cv5_cond_any | f4 | tzag_elita | athena | done | 11-08 21:05 | 20m | 1 |  |
| frames_v3_cv5_mcvp1hz_cond_any | f3 | tzag_elita | athena | done | 11-08 20:50 | 7m | 1 |  |
| frames_v3_cv5_ctx_drugs | f0 | tzag_elita | athena | done | 11-08 20:35 | 22m | 1 |  |
| frames_v3_cv5_ctx_rhythmvent | f0 | tzag_elita | athena | done | 11-08 19:35 | 37m | 1 |  |
| frames_v3_cv5_ctx_drugs | f4 | tzag_elita | athena | done | 11-08 19:35 | 37m | 1 |  |
