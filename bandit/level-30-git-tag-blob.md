# OverTheWire Bandit — Level 30 (Git Tags Pointing to Raw Blobs)

## 1. Objective
Clone the `bandit30-git` repository and audit it to find the `bandit31` password.

## 2. Analysis
- Cloning a Git repository into a local workspace copies the full `.git` database—including files, commit history, branches, tags, etc.
- Git saves up every previous commit inside its database, which can be accessed by `git log -p`
- Git tags are named pointers that usually point to a commit ID but not always and can be accessed using the command `git tag` and using the `git show <tag>` command we can see the commit ID or the blob it's pointing towards

## 3. What Failed & Why

- Tried to see if the password was in the previous commit history but it wasn't

## 4. Solution

1. Clone the git repo to the local machine by `git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo /tmp/git`
2. Get into the git directory `cd /tmp/git`
3. List the tags present by using `git tag` command
4. Opening the `secret` tag by using `git show secret` will give the password.
