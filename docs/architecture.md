# Lab architecture

**Lab status: not built.** The computers, switch, and domain below are the plan.

## Topology

```mermaid
flowchart LR
  subgraph hostPC [Host PC - stays in a workgroup]
    homeNet[Home or school network]
    subgraph labSwitch [Private virtual switch Northwind-Lab]
      dc01["DC01<br/>192.168.50.10<br/>AD DS and DNS"]
      ws01["WS01<br/>192.168.50.20<br/>domain client"]
    end
  end
  dc01 --- ws01
```

`DC01` and `WS01` talk only to each other on the private switch. The host keeps using its normal network for internet access. The host is not a member of `northwind.test`.

| Object | Planned name | Role |
| --- | --- | --- |
| Virtual switch | `Northwind-Lab` | Carries only lab traffic |
| Domain controller | `DC01` | First domain controller in a new forest, plus DNS |
| Client | `WS01` | The PC a support technician would actually touch |

There is no second domain controller, no separate file server, and no DHCP server. Two machines with static addresses make a wrong DNS setting visible. A router handing out addresses would hide that setting.

## Addressing

| Setting | `DC01` | `WS01` |
| --- | --- | --- |
| IP address | `192.168.50.10` | `192.168.50.20` |
| Prefix | `255.255.255.0` (`/24`) | `255.255.255.0` (`/24`) |
| Default gateway | Blank | Blank on the lab adapter |
| Preferred DNS | `192.168.50.10` (itself) | `192.168.50.10` |
| Alternate DNS | Blank | Blank |

`192.168.50.0/24` is a private range. If the host already has an address in `192.168.50.0/24`, stop during Stage 1 and pick a different lab subnet before creating the switch. A private switch does not route to the home LAN, so an overlap would not merge the networks, but it makes `ipconfig` output easy to misread.

Why the gateway is blank: this switch has no router. A made-up gateway causes Windows to wait on a device that is not there.

Why DNS is only `192.168.50.10`: Active Directory finds domain controllers through DNS service records. A client that asks `8.8.8.8` or a home router for `northwind.test` gets an answer from a server that has never heard of the lab. Adding a public resolver as the alternate DNS server produces the same failure whenever Windows tries the second server.

`DC01` lists itself as its DNS server because it hosts the zone. Leave IPv6 enabled on both machines. Turning IPv6 off is a common guess that does not fix name resolution.

Two short internet connections are part of the plan, and both end before you call the lab isolated:

- After Windows Server is installed, Microsoft requires the evaluation to be activated over the internet within 10 days or the virtual machine shuts down. You attach `DC01` to a NAT switch long enough to activate, then move it back to `Northwind-Lab` before you set the lab address and promote it.
- `WS01` may need the same kind of temporary NAT adapter during Windows setup. That adapter is removed before you treat the client as ready.

The lasting configuration is one adapter on `Northwind-Lab` for each VM.

## Domain design

| Item | Planned value | Why |
| --- | --- | --- |
| DNS name | `northwind.test` | Fictional, and `.test` is reserved for testing |
| NetBIOS name | `NORTHWIND` | The short name in `NORTHWIND\jordan.lee`. Maximum length is 15 characters |
| Forest | One forest, one domain | Matches a small organization and keeps the lab inside help-desk scope |
| Functional level | The highest level the promotion wizard offers | On Windows Server 2022 and 2025 that level is Windows Server 2016. There is no 2022 or 2025 functional level |
| Global Catalog | Yes, on `DC01` | Required on the first domain controller in a forest |
| DNS zone | AD-integrated zone `northwind.test` | Created by the promotion wizard so domain records live in the directory |

A single-label name such as `northwind` with no dot is a known source of later pain. The name `northwind.test` has a dot.

The promotion wizard may warn that a DNS delegation for the parent zone cannot be created. That warning is expected: there is no public parent server for this private `.test` zone. You continue without publishing the lab to the internet.

## Organizational units

```text
northwind.test
├── Builtin
├── Computers          (built-in container; new PCs land here)
├── Domain Controllers (DC01 stays here)
├── Users              (built-in container; not where lab users go)
└── Northwind          (OU)
    ├── Users          (OU)
    │   └── Staff      (OU)  ← test users, and the OU Helpdesk is delegated on
    ├── Groups         (OU)  ← Helpdesk and Staff groups
    ├── Workstations   (OU)  ← WS01 is moved here
    └── Servers        (OU)  ← reserved, left empty
```

`Computers` and `Users` at the domain root are containers. Group Policy cannot be linked to a container. Organizational units exist so you can target policy and delegate control. `DC01` stays in `Domain Controllers`. Moving a domain controller out of that OU drops the default domain-controller policy.

`WS01` will appear in the `Computers` container at join time. You move it to `Northwind\Workstations` so the workstation Group Policy has a computer to apply to.

## Accounts and groups

Passwords are chosen on the server when the account is created. They are not written in this repository or in screenshots.

| Sign-in name | Display name | OU | Groups | Enabled | Job in the lab |
| --- | --- | --- | --- | --- | --- |
| `Administrator` | Built-in administrator | `Users` container | Domain Admins | Yes | Emergency and setup account on `DC01` |
| `avery.chen` | Avery Chen | `Staff` | `Helpdesk`, `Staff` | Yes | Technician. Resets passwords. Not a Domain Admin |
| `jordan.lee` | Jordan Lee | `Staff` | `Staff` | Yes | Standard employee. Signs in on `WS01` and receives user-side policy |
| `alex.morgan` | Alex Morgan | `Staff` | `Staff` | Yes | Account whose password is reset and whose lockout is tested |
| `sam.patel` | Sam Patel | `Staff` | `Staff` | No | Disabled-account practice |

| Group | Scope and type | Members | Rights in this lab |
| --- | --- | --- | --- |
| `Helpdesk` | Global security | `avery.chen` | Reset passwords and unlock accounts in the `Staff` OU only |
| `Staff` | Global security | All four test users | Group membership practice. No extra rights |
| Domain Admins | Built-in | `Administrator` | Full control of the domain. No test user is added |

Rights are assigned to `Helpdesk`, not directly to `avery.chen`, so a future technician would receive the same rights by joining the group.

`avery.chen` can sign in on `WS01` and cannot sign in on `DC01`. Domain controllers allow interactive sign-in for administrators. That refusal is one of the security checks.

By default, an authenticated user can join up to 10 computers to the domain (`ms-DS-MachineAccountQuota`). You will join `WS01` with `NORTHWIND\Administrator` so the join itself is easy to explain. The quota is left at the default and noted in the security checklist. Changing it is outside this project.

## Group Policy plan

Two policies, and no others:

| Policy | Linked to | Settings | Why it is linked there |
| --- | --- | --- | --- |
| Default Domain Policy | `northwind.test` | Account lockout: 5 bad passwords, 15-minute duration, 15-minute counter reset | Domain account policy is read from a GPO linked to the domain. The same settings on an OU do not control domain users |
| `Northwind Workstation Baseline` | `Northwind\Workstations` | Hide the last signed-in user. Lock the session after 900 seconds of inactivity | Computer settings follow the computer account. `WS01` must sit in this OU |

Details and the clicks: [group-policy.md](group-policy.md).

## What runs where

| Task | Host | `DC01` | `WS01` |
| --- | --- | --- | --- |
| Enable virtualization, create the switch and VMs | Yes | | |
| Install Windows Server | | Yes | |
| Static IP and hostname `DC01` | | Yes | |
| Install AD DS and promote the forest | | Yes | |
| Create OUs, users, groups, delegation | | Yes | |
| Edit Group Policy | | Yes | |
| Install Windows 11 Pro or Enterprise | | | Yes |
| Point DNS at `192.168.50.10` and join the domain | | | Yes |
| Move `WS01` into `Workstations` | | Yes | |
| Sign in as `jordan.lee`, `avery.chen`, and `sam.patel` | | | Yes |
| `gpresult` and the DNS exercise | | | Yes |
| `Get-ADDomain`, `dcdiag`, lockout policy read-back | | Yes | |

## Virtual machine sizes

Use these sizes when the host has 16 GB of RAM or more. If Stage 1 shows 8 GB, stop and resize the plan before creating a VM. Giving both guests 4 GB on an 8 GB host will stall the host.

| VM | Generation | vCPU | RAM | Disk | Firmware |
| --- | --- | --- | --- | --- | --- |
| `DC01` | 2 | 2 | 4 GB, static | 60 GB, dynamically expanding | Secure Boot on. TPM is not required for Windows Server |
| `WS01` | 2 | 2 | 4 GB, static | 64 GB, dynamically expanding | Secure Boot on and a virtual TPM 2.0. Windows 11 setup stops without them |

Dynamic memory is left off so the domain controller's RAM does not shrink underneath Active Directory.

Both virtual disks live under `C:\ADLab\`, not in this repository and not in a OneDrive-synced folder.

## Time

Kerberos rejects a sign-in when the client clock and the domain controller differ by about five minutes. Leave the hypervisor's time synchronization turned on for both VMs so they follow the host clock, and make sure the host clock is correct. This lab has no internet time server.

## Ports between the two VMs

Promotion enables the local Windows Firewall rules Active Directory needs. You do not add router port-forwards for these. They are listed so a failed join has a specific test:

| Port | Used for |
| --- | --- |
| UDP/TCP 53 | DNS |
| TCP/UDP 88 | Kerberos |
| UDP 123 | Time (NTP) |
| TCP 135 | RPC endpoint mapper |
| TCP/UDP 389 | LDAP |
| TCP 445 | SMB, including SYSVOL |
| TCP 636 | LDAPS |
| TCP 3268 | Global Catalog |

`ping` is a weak test here. Windows Firewall often drops ICMP even when LDAP and DNS are fine. `Test-NetConnection 192.168.50.10 -Port 389` is the useful check from `WS01`.

## Glossary

| Term | Meaning in this lab |
| --- | --- |
| Forest | The security boundary. One forest, named `northwind.test` |
| Domain | The account database users sign in to. Also `northwind.test` |
| Domain controller | A server holding that database. `DC01` |
| FQDN | Full name, such as `dc01.northwind.test` |
| NetBIOS name | Short legacy name, such as `NORTHWIND` or `DC01` |
| OU | A folder in the directory that can hold users or computers and can have policy linked to it |
| Container | A built-in folder, such as `Computers`, that cannot take a Group Policy link |
| Security group | A list of accounts used to grant rights. `Helpdesk` |
| GPO | A package of settings. It does nothing until it is linked |
| SYSVOL | The share where the domain stores Group Policy files |
| DSRM | Directory Services Restore Mode. A local recovery password for `DC01` when the directory is offline. It is not the `Helpdesk` password |
| Delegation | Giving one task, such as password reset, to a group without making them Domain Admins |
