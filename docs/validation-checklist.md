# Validation checklist

**Lab status: not built.** Every row starts at **Not verified**. Change a row to **Passed** only after you run the test and the result matches. Change it to **Failed** if you ran it and it did not match, then add a row to [troubleshooting-log.md](troubleshooting-log.md).

Do not mark a row from memory of this guide. Where a command is listed, keep a short paste of your output in the Notes cell, with passwords and product keys removed.

| ID | Stage | Where | Test | Pass looks like | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| H1 | 1 | Host | Firmware virtualization | `VirtualizationFirmwareEnabled` is True | Not verified | |
| H2 | 1 | Host | Memory and disk | At least 8 GB RAM and 80 GB free on the VM drive. 16 GB RAM is the size the VM plan assumes | Not verified | |
| H3 | 1 | Host | Lab subnet is free, or an overlap was reported | No host address in `192.168.50.0/24`, or the overlap was written down before Stage 2 | Not verified | |
| H4 | 1 | Host | Server ISO | File is in `C:\ADLab\ISOs\`, downloaded from Microsoft Evaluation Center. File name and size recorded. Host OS was not reinstalled | Not verified | |
| H5 | 2 | Host | Private switch | Switch name `Northwind-Lab`, type Private (Hyper-V) or Internal (VirtualBox) | Not verified | |
| H6 | 2 | Host | Empty `DC01` | 2 vCPU, 4 GB static RAM (or the revised size), 60 GB disk, Server ISO attached, powered off, no OS yet | Not verified | |
| S1 | 3 | `DC01` | Edition | Standard Evaluation with Desktop Experience. `WindowsInstallationType` is Server. Server Manager opens | Not verified | |
| S1a | 3 | `DC01` | Evaluation activation | `slmgr /dlv` shows a licensed evaluation and time remaining. The only adapter is back on `Northwind-Lab` | Not verified | |
| S2 | 4 | `DC01` | Name | `hostname` prints `DC01` | Not verified | |
| S3 | 4 | `DC01` | Address | `192.168.50.10/24`, DNS `192.168.50.10` only, no gateway, domain still a workgroup | Not verified | |
| S4 | 5 | `DC01` | Domain exists | `Get-ADDomain` shows DNS root `northwind.test`, NetBIOS `NORTHWIND`, PDC `DC01.northwind.test` | Not verified | |
| S5 | 5 | `DC01` | SYSVOL | SMB shares `SYSVOL` and `NETLOGON` exist | Not verified | |
| S6 | 5 | `DC01` | Zones | `northwind.test` and `_msdcs.northwind.test` exist and are AD-integrated | Not verified | |
| S7 | 5 | `DC01` | Locator record | `Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.northwind.test` returns port 389 and target `dc01.northwind.test` | Not verified | |
| S8 | 5 | `DC01` | Core DC diagnostics | The `dcdiag` tests named in the installation guide pass. Any other failure is copied into the troubleshooting log | Not verified | |
| U1 | 6 | `DC01` | OUs | The six `Northwind` OUs exist, with `Staff` under `Users` | Not verified | |
| U2 | 6 | `DC01` | Accounts | Four users in the `Staff` OU. Only `sam.patel` is disabled. Only `avery.chen` is in `Helpdesk`. No test user is in Domain Admins | Not verified | |
| U3 | 7 | `DC01` | Delegation allows the technician | After `avery.chen` has set a lasting password on `WS01`, `Set-ADAccountPassword` for `alex.morgan` works with `NORTHWIND\avery.chen` credentials | Not verified | |
| U4 | 7 | `DC01` | Delegation has a boundary | The same command against `Administrator` fails, and `jordan.lee` cannot reset `alex.morgan` | Not verified | |
| C1 | 7 | `WS01` | Client edition | Pro, Enterprise, or Education. Not Home | Not verified | |
| C2 | 7 | `WS01` | Client DNS | DNS server list is only `192.168.50.10`, and `dc01.northwind.test` resolves to that address | Not verified | |
| C3 | 7 | `WS01` | Domain join | `CsDomain` is `northwind.test` and `Test-ComputerSecureChannel` is True | Not verified | |
| C4 | 7 | `DC01` | Computer location | `WS01` distinguished name contains `OU=Workstations,OU=Northwind,DC=northwind,DC=test` | Not verified | |
| C5 | 7 | `WS01` | Staff sign-in | `jordan.lee` reaches the desktop | Not verified | |
| C6 | 7 | `WS01` | Disabled account | `sam.patel` is refused | Not verified | |
| C7 | 7 | `DC01` | Technician is not a DC logon | `avery.chen` is refused an interactive sign-in on `DC01` and can sign in on `WS01` | Not verified | |
| G1 | 8 | `DC01` | Lockout policy | `Get-ADDefaultDomainPasswordPolicy` shows threshold 5 and both windows at 15 minutes | Not verified | |
| G2 | 8 | Both | Lock and unlock | `alex.morgan` shows `LockedOut` True after five bad passwords, then False after `Unlock-ADAccount` as `avery.chen`, then can sign in | Not verified | |
| G3 | 8 | `WS01` | Baseline applied | `gpresult /scope computer /r` lists `Northwind Workstation Baseline` | Not verified | |
| G4 | 8 | `WS01` | Baseline values | `DontDisplayLastUserName` is 1 and `InactivityTimeoutSecs` is 900. The sign-in screen hides the last user | Not verified | |
| D1 | 9 | `WS01` | DNS exercise | Troubleshooting log contains your broken query and your recovered query. DNS is back to `192.168.50.10` | Not verified | |
| K1 | 10 | Both and the repo | Security checklist | Every item in [security-checklist.md](security-checklist.md) is checked against the live lab, or a miss is written down | Not verified | |
| K2 | 10 | Host | Repo is clean | `git status` shows no ISO, virtual disk, unattend file, or password file | Not verified | |

## When the lab is complete

Treat the lab as finished when all of these are true:

- S4, S7, U3, U4, C3, G2, G3, and D1 are **Passed**, with notes from the command output.
- The troubleshooting log contains the Stage 9 DNS exercise, written from that output.
- K1 and K2 are **Passed**.
