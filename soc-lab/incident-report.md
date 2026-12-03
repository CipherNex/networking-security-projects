# Incident Report: SSH Brute-Force Attack

## Summary
A brute-force attack against SSH was simulated in an isolated home lab.
The attacker (Kali Linux, 192.168.64.2) targeted a victim server
(Ubuntu Server, 192.168.64.3) and successfully guessed the password
for the labuser account.

## Timeline
- Reconnaissance: Nmap scan from Kali identified port 22/tcp open,
  running OpenSSH 10.2p1 on Ubuntu.
- Attack: Hydra ran a password list against the SSH service.
- Result: 4 failed login attempts, followed by one accepted login
  with the password "Password123", all within about 2 seconds.

## Detection
Reviewed /var/log/auth.log on the target and found the failed-then-
accepted pattern, which is a clear sign of a successful brute-force
attack. Several failed logins from the same IP in quick succession,
followed by a success, is a key detection signature.

## Response / Recommendations
- Enforce a strong password policy or move to SSH key authentication.
- Install fail2ban to automatically block IPs after repeated failures.
- Disable password authentication over SSH where possible.
- Monitor auth.log or forward it to a SIEM for real-time alerting.

## Evidence
- 12-nmap-scan.png: reconnaissance
- 13-hydra-attack.png: the attack and successful credential
- 14-ssh-access.png: confirmed access with the found credential
- 15-auth-log.png: detection evidence from auth.log

## Skills Demonstrated
Reconnaissance (Nmap), attack simulation (Hydra), log analysis,
incident detection, and security hardening recommendations.