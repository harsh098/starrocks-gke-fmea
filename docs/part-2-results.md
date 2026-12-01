# Part 2 experiment records

These are the runs used in the Part 2 article. The member and credential tests ran on 25 November 2026. The GKE surge upgrade ran on 21 November 2026. Times are UTC. The tables show selected fields from saved SQL results. The baseline and recovery messages in the article summarize successful runner checks. The [run evidence](evidence/) contains the redacted command outputs and logs.

| Test | Run ID and evidence | Result |
| --- | --- | --- |
| [FE-1](#fe-1) | [`20261125T165622Z-fa04ca`](evidence/2026-11-25/20261125T165622Z-fa04ca/) | PASS |
| [FE-2](#fe-2) | [`20261125T165854Z-d79b11`](evidence/2026-11-25/20261125T165854Z-d79b11/) | PASS |
| [FE-3](#fe-3) | [`FE-3-20261125T170028Z`](evidence/2026-11-25/FE-3-20261125T170028Z.log) | PASS for the observed interval |
| [BE-1](#be-1) | [`20261125T170449Z-71b220`](evidence/2026-11-25/20261125T170449Z-71b220/) | PASS |
| [CRED-1](#cred-1) | [`CRED-1-20261125T170625Z`](evidence/2026-11-25/CRED-1-20261125T170625Z/) | FAIL before forced ESO sync. Recovery verified. |
| [SURGE-1](#surge-1) | [21 November 2026](evidence/2026-11-21-surge/) | PASS for write retention and recovery |

## FE-1

Run `python3 scripts/run-member-test.py FE-1`. The runner cordoned the worker and force-deleted follower `starrocks-fmea-fe-2` at 16:56:40. At 16:57:09, `SHOW FRONTENDS` reported:

| FE | Role | Alive |
| --- | --- | --- |
| `fe-0` | LEADER | true |
| `fe-1` | FOLLOWER | true |
| `fe-2` | FOLLOWER | false |

The metadata probe `CREATE DATABASE fmea_probe_6a3f34a8a769` returned exit code 0 at 16:57:10. After the worker was uncordoned, the smoke checks passed at 16:57:39 and the database was visible at 16:57:42. At 16:57:44 all three FEs were alive and `fe-0` remained leader. The replacement pod had a new UID and the same PVC claims.

## FE-2

Run `python3 scripts/run-member-test.py FE-2`. In the successful retry, the runner cordoned the worker and force-deleted leader `starrocks-fmea-fe-2` at 16:59:12. `SHOW FRONTENDS` first reported `fe-1` leading at 16:59:21. At 16:59:35, the first snapshot that marked `fe-2` down reported:

| FE | Role | Alive |
| --- | --- | --- |
| `fe-0` | FOLLOWER | true |
| `fe-1` | LEADER | true |
| `fe-2` | FOLLOWER | false |

The metadata probe `CREATE DATABASE fmea_probe_e8bed3f5977c` returned exit code 0 at 16:59:37. The worker was uncordoned, the smoke checks passed at 17:00:13, and the probe database was visible at 17:00:16. The final membership check at 17:00:18 showed all three FEs alive with `fe-1` still leading. The pod UID changed and the PVC claims stayed the same. The new leader was first observed 9 seconds after the delete request. The final recovery check completed 66 seconds after the request.

## FE-3

Run `bash scripts/run-partition-test.sh`. The runner isolated leader `starrocks-fmea-fe-1`. After checking DNS and cross-zone connectivity, it created `fmea_majority_1795626183` from the majority side and received exit code 0. It then tried to create `fmea_minority_1795626183` through `kubectl exec` and the SQL port in the isolated pod:

```text
ERROR 2003 (HY000): Can't connect to MySQL server on '127.0.0.1:9030' (111)
```

The majority inserted event `1795626183902052425` with exit code 0. After removing the partition, the runner read back the majority database and the event. The minority database was absent, three FEs and three BEs were alive, and all 12 replicas were healthy. The run recorded recovery at 17:04:31.

The refusal shows that the local SQL port was unavailable at probe time. The saved evidence does not establish why the port was unavailable. The runner probed the minority once, after the majority DDL, so the result covers the observed interval.

## BE-1

Run `python3 scripts/run-member-test.py BE-1`. The runner cordoned the worker and force-deleted `starrocks-fmea-be-0` at 17:05:07. `SHOW BACKENDS` reported it down at 17:05:31 while the other two BEs remained alive.

| Check | Healthy replicas | DEAD replicas |
| --- | --- | --- |
| At 17:05:33, with BE-0 down | 8 | 4 |
| At 17:06:04, after recovery | 12 | 0 |

The insert for event `1795626331984572720` returned exit code 0 at 17:05:35. After the worker was uncordoned, the smoke checks passed and the event was readable at 17:06:07. The replacement pod had a new UID and the same PVC claims.

## CRED-1

Run `bash scripts/run-credential-test.sh`. ESO polled hourly. We rotated the root password and the provider value, then restarted `starrocks-fmea-be-0` before ESO updated the target Secret. The startup log recorded:

```text
ERROR 1045 (28000): Access denied for user 'root' (using password: YES)
```

`SHOW BACKENDS` marked the affected BE down. The write through the two remaining BEs was acknowledged.

We forced ESO to sync. The target Secret matched the rotated password at 17:07:26. We replaced the affected BE, then verified BE registration, the acknowledged row, and all 12 healthy replicas at 17:08:40. The runner restored the original credential and verified the baseline. The test verdict remains FAIL for the original rotation procedure.

## SURGE-1

**GKE surge upgrade.** PASS for acknowledged-write retention, membership, and replica recovery. This is the verified 21 November run.

Run continuous SQL probes through the FE Service and through a surviving FE. Request an actual GKE version upgrade with one surge worker and zero unavailable workers. Compare node, pod, and volume identities, replay the client acknowledgments against recovered rows, and verify every replica. Two direct requests failed during leader handoff and neither ID appeared afterward.

[Surge commands](../experiments/surge-upgrade.md) · [Recorded client results](validation.md#gke-surge-replay) · [Captured evidence](evidence/2026-11-21-surge/).

```json
{
  "workers_replaced": 3,
  "database_pods_replaced": 6,
  "gke_before": "1.36.4-gke.2377000",
  "gke_after": "1.36.5-gke.1259000",
  "image_digests_unchanged": true,
  "all_six_pvc_and_pv_uids_and_disk_handles_unchanged": true,
  "direct_client_successes": 192,
  "exec_probe_successes": 87,
  "unique_acknowledged_writes_verified": 279,
  "rows_after_recovery": 279,
  "ddl_successes": 26,
  "probe_replicas_healthy": 3,
  "baseline_replicas_healthy": 12
}
```
