# GreenField Co-op - SOC Handover Pack

## 1. Hardening
- Fixed sudo access for user `saqib`
- Enabled UFW firewall - Only ports 22, 80, 443 allowed
- Disabled SSH Root Login - `PermitRootLogin no`

## 2. Detection
We built `detect.py` using Python (Pandas).

**Rule in plain words:** If same IP tries 5 or more failed logins in 10 minutes, we mark it as a brute-force attack.

**False-Positive Rate:** 20%
This means out of 5 alerts, 1 alert can be wrong. This happens when a real user forgets password and tries many times. Manager should check IP before blocking.

## 3. Verification
- `sudo ufw status verbose`
- `cat /etc/ssh/sshd_config | grep PermitRootLogin`
- `python3 detect.py`

## 4. Files in this Repo
- `HANDOVER_REPORT.txt` - Full handover report (before vs after)
- `detect.py.txt` - Detection script (rename to detect.py to run)
- `evidence/` - Screenshots / proof
- `README.md` - This file

## 5. Demo Video
Link: https://drive.google.com/file/d/18ogsRLclGbTd2qKeTbjYViev68S0MeBk/view?usp=sharing
