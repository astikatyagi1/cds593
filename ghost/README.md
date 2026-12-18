# Ghost deletion audit (Khushi's part of "What Survives Account Deletion?")

Reproducible audit of what Ghost 5.130 (Node.js + MySQL 8) leaves behind after a staff
user and a member are deleted through Ghost's own delete buttons.

## Run it

Needs Docker and Python 3 with `requests`, `mysql-replication`, `cryptography`
(`pip install requests mysql-replication cryptography`).

    ./run_audit.sh results/myrun 600                 # fresh stack, workload, scans at 4 points in time
    PATCHED=1 ./run_audit.sh results/patched 600     # same, on the fixed Ghost build

`results/myrun/summary.md` holds the per-layer tables. Takes ~12 minutes.

## Layout

| path | what |
|---|---|
| `harness/docker-compose.yml` | Ghost 5 + MySQL 8 (defaults, binlog on) + Mailpit; all state bind-mounted under `harness/state/` |
| `harness/reset.sh` | wipe state and start a fresh stack |
| `workload/canary.py` | canary-token format (shared design, app code `gh`/`dc`) |
| `workload/run_workload.py` | `populate`: owner + staff A, B + members M, N, P with canary data; `delete`: deletes A and M |
| `scanner/scan.py` | scans 8 layers: db, binlog, innodb_raw, content, stdout, mail, public_web, admin_api |
| `scanner/report.py` | per-user, per-layer, per-phase tables + proposal metrics |
| `results/baseline/` | the reference run on unmodified Ghost (registry, 4 scans, summary) |
| `results/baseline-24h/` | a second baseline run left up for a day, with the 24 h scan (t4) |
| `results/patched/` | the same audit on Ghost with the fixes |
| `CLASSIFICATION.md` | every surviving trace classified as policy / non-compliant / bug |
| `fixes/` | patch for the bugs and non-compliant traces, plus the patched image build |

## Scan phases

t0 before deletion · t1 right after · t2 after 10 min (background jobs, InnoDB purge) ·
t3 after restarting Ghost and MySQL · t4 24 h after deletion.

The 24 h scan was run on a separate baseline stack (deleted Dec 7, 2026 at 4:15 PM ET,
scanned Dec 8 at 5:19 PM ET) with `scanner/scan.py <registry> t4-24h <out>`. It is identical
to t3: user A still has 13/13 tokens held by the app (6/13 public), member M 7/8 (2/8 public),
and M's magic-link tokens are still in the database. See `results/baseline-24h/summary.md`.
The patched build was scanned through t3 only.

## Notes

* `security__staffDeviceVerification=false` and `server__host=0.0.0.0` are the only
  departures from the official image defaults (needed for scripted logins / no IPv6).
* The workload never puts emails into request URLs, so log hits come from Ghost itself.
