# OverTheWire Bandit — Level 32 (Setuid & uppershell $0 Escape)

## 1. Objective
Escape the `uppershell` wrapper that turns input into uppercase, and read `/etc/bandit_pass/bandit33`.

## 2. Analysis
- `uppershell` has the `setuid` bit set (`-rwsr-x---`, owned by `bandit33`), so commands run through it inherit `bandit33` permissions.
- The wrapper converts whatever you type to uppercase and passes it to `/bin/sh` to run.
- Normal commands (`ls`, `cat`, `sh`) fail because they turn into `LS`, `CAT`, and `SH`.
- `$0` has no letters, so uppercasing ignores it. When `/bin/sh` receives `$0`, it expands it to the running shell's name (`sh`) and launches a normal lowercase shell while keeping `bandit33`'s permissions.

## 3. What Failed & Why
- Normal commands like `ls`, `cat`, and `sh` failed because `uppershell` converts letters to uppercase (`LS`, `CAT`, `SH`), and Linux commands are case-sensitive hence these won't run.
- At first assumed `$0` only prints/labels the current shell—it actually spawns one here because `uppershell` hands the expanded result to `/bin/sh` to execute.

## 4. Solution
1. At the `>>` prompt inside `uppershell`, enter `$0` to drop into a normal `$` prompt running as `bandit33`.
2. Run `echo $0` to confirm the shell.
3. Read the password with `cat /etc/bandit_pass/bandit33`.
