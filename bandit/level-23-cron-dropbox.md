# OverTheWire Bandit — Level 23 (Cron Drop-Box Privilege Escalation)

## 1. Objective
Audit a scheduled `cron` job running as `bandit24` and use it to read `/etc/bandit_pass/bandit24`.

## 2. Analysis
- `/etc/cron.d/cronjob_bandit24` runs `/usr/bin/cronjob_bandit24.sh` every minute under the `bandit24` user context.
- The script loops over `/var/spool/bandit24/foo`, checks for regular files (`-f`) owned by `bandit23` (`stat --format "%U"`), executes them with `bandit24`'s privileges, and immediately deletes them (`rm -rf`).
- Any script placed there runs as `bandit24`, which has read permission on `/etc/bandit_pass/bandit24`.

## 3. What Failed & Why
- Writing or storing output inside `/var/spool/bandit24/foo` won't work because the cron job deletes processed files.
- Needed to trace `cronjob_bandit24.sh` line by line to see that cron runs it as `bandit24`, not `bandit23`—so permissions had to work across both cases (`chmod +x` on `grab.sh` so `bandit24` can run it, and `chmod 777` on `/tmp/b23` so `bandit24` can write `pass.txt` inside it).

## 4. Solution
1. Create an output directory writable by `bandit24`: `mkdir -p /tmp/b23 && chmod 777 /tmp/b23`.
2. Create an executable payload (`/tmp/b23/grab.sh`) containing `#!/bin/bash` and `cat /etc/bandit_pass/bandit24 > /tmp/b23/pass.txt`, then run `chmod +x /tmp/b23/grab.sh`.
3. Copy it into the spool directory: `cp /tmp/b23/grab.sh /var/spool/bandit24/foo/grab.sh`, wait up to one minute for the cron tick, and read `/tmp/b23/pass.txt`.
