# GreenField Co-op - SOC Handover Pack
Intern: M Saqib Akif | Client: Ezitech | Task 3 of 3

Hardened Debian VM + Detection Script + Handover Report. A manager can read this report and take over the VM.

## Files
- HANDOVER_REPORT.md - Full report: Baseline, Hardening, Detection, False-Positive Rate
- detect.py - Brute-Force detection script (Pandas + Numpy)
- evidence/ - Before / After hardening screenshots
- Demo Video Link - Given below
- https://drive.google.com/file/d/18ogsRLclGbTd2qKeTbjYViev68S0MeBk/view?usp=sharing


## 1. Baseline - What Was There Before?
- VM: Debian, BEFORE-HARDENING state
- Firewall: OFF
- SSH: Root Login allowed
- Sudo: User saqib was not in sudoers file

## 2. Hardening - What Was Fixed?
- Fixed sudo access: usermod -aG sudo saqib
- Turned ON UFW Firewall: only 22, 80, 443 allowed, rest deny
- SSH: Set PermitRootLogin no

## 3. How to Verify
```bash
sudo ufw status verbose
sudo cat /etc/ssh/sshd_config | grep PermitRootLogin
python3 detect.py
