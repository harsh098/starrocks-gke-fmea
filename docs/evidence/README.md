# Part 2 run evidence

These files contain captured command output, exit codes, SQL results, and client logs behind the [Part 2 results](../part-2-results.md). Times in the captures are UTC.

| Test | Evidence |
| --- | --- |
| FE-1 follower restart | [Command records](2026-11-25/20261125T165622Z-fa04ca/) |
| FE-2 leader restart | [First attempt, DNS error](2026-11-25/20261125T165755Z-f359e1/) and [successful retry](2026-11-25/20261125T165854Z-d79b11/) |
| FE-3 leader isolation | [Runner log](2026-11-25/FE-3-20261125T170028Z.log) |
| BE-1 backend restart | [Command records](2026-11-25/20261125T170449Z-71b220/) |
| CRED-1 password rotation | [Runner log](2026-11-25/CRED-1-20261125T170625Z/run.log) and [BE startup log](2026-11-25/CRED-1-20261125T170625Z/be-startup.log) |
| SURGE-1 GKE upgrade | [Collector output and client logs](2026-11-21-surge/) |
| Earlier 25 November trials | [Runner logs](2026-11-25-earlier/) |

The numbered JSON files for the member tests retain the command, capture time, return code, standard output, and standard error. Pod snapshots retain the pod name, worker, pseudonymized UID, PVC names, phase, and selected container status fields. FE-3's saved output includes the loopback connection refusal. The capture has no FE shutdown log for that probe.

To audit SURGE-1, combine the successful `WRITE id=... code=0` entries from the [direct client log](2026-11-21-surge/client-continuous.log) and [Cloud Logging export](2026-11-21-surge/cloud-client.jsonl), deduplicating by insert ID. Add the successful insert IDs from [the exec probes](2026-11-21-surge/exec-probes.jsonl) and compare the result with [the recovered rows](2026-11-21-surge/rows-final.tsv). The same files show the failed direct requests. The [before](2026-11-21-surge/cluster-before.json) and [after](2026-11-21-surge/cluster-after.json) snapshots preserve the fields needed to compare worker identities, pod UIDs, image digests, and volume bindings. [Probe replica status](2026-11-21-surge/probe-replicas-final.tsv) and the [recovery smoke test](2026-11-21-surge/recovery-smoke.log) record the final tablet checks.

This is the publishable export of the captures. Worker names, non-loopback IP addresses, pod UIDs in object snapshots, and storage identifiers use consistent pseudonyms where they are needed for comparison. The export excludes credential files, kubeconfigs, full Kubernetes and cloud object dumps, and rolling infrastructure and application snapshots unrelated to the reported checks. Cloud client records retain their timestamps and message text.
