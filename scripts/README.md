# Backup and maintenance scripts

| Script | Actual behavior |
| --- | --- |
| [backup.sh](backup.sh) | Creates separate encrypted Restic snapshots for configuration, LightRAG data and Grafana files; then prunes using 7 daily / 4 weekly / 6 monthly retention |
| [verify-backup.sh](verify-backup.sh) | Checks repository integrity, restores the latest snapshot, verifies restored data, then removes its temporary restore directory |

## Prerequisites

Install Restic, Bash and Python 3. Create the private Restic password file expected by the scripts and keep a protected recovery copy outside the host. Review the scripts' paths and snapshot scope before execution.

From the repository root:

```bash
bash scripts/backup.sh
bash scripts/verify-backup.sh
```

The first command mutates the backup repository and prunes snapshots. The second performs a real restore, despite a legacy “dry run” message in the script. It deletes its fixed temporary restore directory afterward; ensure that location has no unrelated contents.

## Coverage limitations

SQLite identity state and Grafana databases are excluded. Uploads and RAG-Anything output/storage are not included. The backup destination is on the same host, and verification restores only the newest snapshot rather than all groups.

Do not treat these scripts as a complete disaster-recovery system. Follow the [operations recovery procedure](../docs/OPERATIONS.md) to add missing state, separate the failure domain, restore all groups, and measure recovery.

Schedule jobs only after testing permissions, available disk, retention behavior and alerting on failure. Never publish backup contents, recovery passwords or raw logs.
