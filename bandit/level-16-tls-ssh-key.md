# OverTheWire Bandit — Level 16 (Port Scanning, TLS & SSH Key Permissions)

## 1. Objective
Find open port between `31000` and `32000` on `localhost` which speaks SSL/TLS, submit the `bandit16` password, and use the returned SSH key to log into `bandit17`.

## 2. Analysis
- Scanning `31000–32000` reveals multiple listening ports, some of which simply echo raw input. Using `openssl s_client` performs the TLS handshake needed to talk to the encrypted service on port `31790`.
- Submitting the correct password over TLS returns an SSH private key.
- OpenSSH refuses to authenticate with a private key if other users can read it (such as `664`), requiring owner-only permissions (`600`).

## 3. What Failed & Why
- Sending the wrong password initially caused the service to echo input and reject it (`Wrong!`), showing the importance of verifying exact input without trailing whitespace.
- Saved the key on the Bandit server and tried connecting to `localhost:2220`, which didn't work—I had to copy the key to my own machine and connect from there instead.
- Ran `chmod 600 /tmp/16/` on the folder rather than the key file itself, leaving `/tmp/16/17.key` at `664` and triggering OpenSSH permission denial.

## 4. Solution 
1. Scan the range: `nmap -p 31000-32000 localhost`.
2. Connect to the TLS service: `openssl s_client -quiet -connect localhost:31790` and send the `bandit16` password.
3. Save the returned private key on the client machine as `bandit17.key`, restrict permissions with `chmod 600 bandit17.key`, and authenticate via `ssh -i bandit17.key -p 2220 bandit17@bandit.labs.overthewire.org`.
