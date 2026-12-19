# Backup and recovery

For each stateful service, record how much data the project can lose, how quickly service must return, the recovery owner and the last successful drill. Match the schedule and retention window to those targets.

| Resource | What to verify |
| --- | --- |
| Railway PostgreSQL | Confirm the latest successful [volume backup](https://docs.railway.com/volumes/backups) and who can restore it. If using [PostgreSQL archives](https://www.postgresql.org/docs/current/backup-dump.html), verify access and a compatible restore tool. |
| Railway Buckets | Retain recoverable object copies for the same window as the database. Use immutable keys or an explicit version record so a restored row still identifies the right bytes after replacement or deletion. |
| Railway Redis | Identify which counters or caches can be rebuilt and how the application behaves while they are empty. If Redis stores durable job state, plan its recovery and protection against replay separately. |

## Rehearse recovery

1. Pick a recovery point with a known record and, for shared files, a known attachment. Record the matching application revision and database schema.
2. Restore a PostgreSQL archive to a fresh recovery database or choose **Restore into new service** on the Railway backup. Railway stages that copy in the original environment with the source variables. Review the copied connections before deploying it. An in-place restore changes the volume attached to the original service.
3. Recover corresponding objects into an isolated test bucket. Point a compatible test build at the recovered resources. Isolate credentials and keep outgoing mail, payments, webhooks and workers disabled during the drill.
4. Exercise a read and a write on the copy. Open the known file as its owner, compare its contents, and check recovered database references for missing or incorrect objects.
5. Record the recovery point, elapsed time, missing data and follow-up actions. Compare with the agreed targets, clean up the temporary resources and repeat after fixing any gaps.
