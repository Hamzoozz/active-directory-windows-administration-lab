# Security checklist

**Status:** Not built. Leave every item **Not checked** until the virtual machines exist.

The checklist covers least privilege and isolation for this lab. Evaluation licenses are not a production license.

## Least privilege

| # | Requirement | Why it matters | Status |
| --- | --- | --- | --- |
| 1 | `avery.chen` is in `Helpdesk` and is not in Domain Admins, Enterprise Admins, or Administrators | A password reset should not require full control of the domain | Not checked |
| 2 | `jordan.lee`, `alex.morgan`, and `sam.patel` are only in `Staff` and `Domain Users` | A standard account is what you use to see the PC the way an employee does | Not checked |
| 3 | Password reset was delegated to the `Helpdesk` group on the `Staff` OU | The next technician gets the right by joining the group | Not checked |
| 4 | `avery.chen` can reset `alex.morgan` and cannot reset `Administrator` | Proves the delegation is limited to the OU you chose | Not checked |
| 5 | `avery.chen` cannot sign in interactively on `DC01` | Domain controllers are not technician desktops | Not checked |
| 6 | You administer `DC01` as `NORTHWIND\Administrator`, then sign out | Daily practice sign-ins happen on `WS01` as a test user | Not checked |
| 7 | `WS01` was joined with `NORTHWIND\Administrator`. The default machine-account quota (10) is left unchanged | Any authenticated user can join up to 10 computers unless that quota is changed. This lab does not change it | Not checked |

## Lab isolation

| # | Requirement | Why it matters | Status |
| --- | --- | --- | --- |
| 8 | `DC01` has one adapter, attached to `Northwind-Lab` (private or internal) | A domain controller on your home LAN advertises itself and is reachable by every device there | Not checked |
| 9 | `WS01` has only the lab adapter when you mark Stage 7 complete | A leftover NAT adapter often becomes the DNS path and breaks the next sign-in | Not checked |
| 10 | The host PC is still in a workgroup | Joining your daily computer to a practice domain can lock you out of the PC you use for everything else | Not checked |
| 11 | No home-router port forward exists for RDP (3389), LDAP (389), or DNS (53) to either VM | The lab does not need to be reached from the internet | Not checked |
| 12 | Windows Firewall is still enabled on both VMs | Turning it off hides the real fault and leaves the VM open if the switch type is ever changed | Not checked |
| 13 | Virtual disks and ISOs are under `C:\ADLab\`, not in this Git repository and not in a OneDrive-synced folder | Sync clients lock and corrupt running virtual disks | Not checked |
| 14 | The drive that holds the VMs is recorded, along with its free space | A full disk pauses a domain controller without a clear error at the sign-in screen | Not checked |

## Credentials

| # | Requirement | Why it matters | Status |
| --- | --- | --- | --- |
| 15 | The Administrator password and the DSRM password are in a password manager, not in Git, synced notes, or screenshots | This repository stores procedures. A committed password can be copied into a later project | Not checked |
| 16 | Lab passwords are not reused from email, school, banking, or work | A lab VM is an easy place to type a real password out of habit | Not checked |
| 17 | No product key from a third-party site was used | Evaluation media from Microsoft does not need a borrowed key | Not checked |
| 18 | `git status` does not show ISOs, VHDX/VDI files, unattend files, or anything with a password in it | Large media and secrets do not belong in this repository | Not checked |
| 19 | Screenshots, if you add any later, do not include a password field, a product key, or your personal desktop | A screenshot is a document. Crop it | Not checked |

## Licensing and exposure

| # | Requirement | Why it matters | Status |
| --- | --- | --- | --- |
| 20 | Server edition is an evaluation build, and you recorded the install date and the days remaining from `slmgr /dlv` | The server evaluation runs 180 days. Record the date so the lab is finished before it expires | Not checked |
| 21 | The client is Windows 11 Pro that you already license, or a Windows 11 Enterprise evaluation, and you recorded which one | Home cannot join. The Enterprise evaluation runs 90 days and can shut down hourly after it expires | Not checked |
| 22 | Internet was used only for the Server evaluation activation (and one update pass) and, if setup required it, for the Windows 11 installer. Both VMs are back on `Northwind-Lab` only | Microsoft shuts an unactivated Server evaluation down after 10 days. A lasting internet path is how a practice domain controller gets exposed | Not checked |

## Snapshot rule

After Stage 5 passes, one checkpoint of `DC01` labeled with the date is reasonable, because this forest has a single domain controller. Take another after Stage 6 if the accounts were slow to recreate.

Restoring that checkpoint is reasonable in this lab because there is only one domain controller. Restoring a domain controller snapshot while a second domain controller has kept running causes a USN rollback. This lab does not have a second domain controller.

## When an item fails

Leave it **Not checked**, add a troubleshooting-log row if something broke, and correct it before marking that item checked.
