# NIST SP 800-53 Home Lab Assessment

I built a small Windows domain lab in VirtualBox and assessed it against 12 rows of NIST SP 800-53 Rev. 5 controls (13 controls, since AU-2 and AU-6 share a row). For each control I tested it hands-on, saved the evidence, rated the risk of every gap and wrote a fix with a target date. Testing ran from December 15 to December 21, 2026.

## The lab

- **pfSense** firewall separating the lab network from the internet
- **DC01**, a Windows Server 2022 domain controller for the domain nistlab.local
- **Windows 10** client joined to the domain
- **Kali Linux** for scanning and testing

Everything runs on one laptop on an isolated internal network.

## Results

| Control | Name | Result | Risk |
|---|---|---|---|
| AC-2 | Account Management | Partially Effective | Medium (8) |
| AC-6 | Least Privilege | Partially Effective | Low (6) |
| AC-7 | Unsuccessful Logon Attempts | Effective | Low (3) |
| IA-5 | Authenticator Management | Partially Effective | Medium (8) |
| AU-2 / AU-6 | Event Logging and Audit Review | Partially Effective | Medium (9) |
| CM-2 | Baseline Configuration | Partially Effective | Low (6) |
| CM-7 | Least Functionality | Partially Effective | Low (6) |
| SC-7 | Boundary Protection | Partially Effective | Medium (9) |
| SI-2 | Flaw Remediation | Not Effective | High (16) |
| SI-3 | Malicious Code Protection | Effective | Low (3) |
| CP-9 | System Backup | Partially Effective | Medium (12) |
| RA-5 | Vulnerability Monitoring and Scanning | Partially Effective | Medium (9) |

Risk score = Likelihood (1-5) x Impact (1-5). High is 15-25, Medium 8-14, Low 1-7.

## Biggest findings

1. **Patching (SI-2, High):** the domain controller has no updates installed since its March 2022 install media, Windows 10 is out of support, and Kali had 2,345 packages waiting to update.
2. **Backups (CP-9, Medium):** the pfSense restore worked, but every backup sits on the same laptop drive as the lab, and that drive filled up completely during testing.
3. **Accounts (AC-2 and IA-5, Medium):** I was still using the built-in Administrator for daily admin work, and my test accounts shared one starting password.

## How it was tested

Each control follows the NIST SP 800-53A methods: Examine (review settings, policies and logs) and Test (make it happen and check the result). Some examples:

- Locked out a test account with wrong passwords and found event 4740 on the domain controller (AC-7)
- Dropped the EICAR test file on Windows 10 and watched Defender detect and quarantine it (SI-3)
- Installed a feature on DC01 as a test change and caught it by comparing against a saved baseline (CM-2)
- Backed up the pfSense config, made a change, and restored the backup to undo it (CP-9)

## What's in this repo

- `NIST_Lab_Control_Matrix.xlsx` has the full matrix. Start with the Notes sheet.
- `evidence/` has every screenshot and scan output, sorted into folders by control family (for example `evidence/AC/AC-7_lockout-test.png`).

## Next steps

All remediation is planned by January 5, 2027. After that I'm rebuilding the lab on Windows 11 and Windows Server 2025 and running the same controls again, to see what changes on newer systems.

---

Towsif Polok, IT / Cybersecurity student at George Mason University. [LinkedIn](https://linkedin.com/in/towsif-polok)
