# Active Directory & Windows Administration Lab

Runbooks for a private Active Directory lab. The domain is `northwind.test`. No virtual machines have been created from these guides.

## Overview

The lab is one Windows Server evaluation virtual machine and one Windows client on a private virtual switch. The server is planned as the domain controller and DNS server. The client is planned to join the domain. The host PC stays in a workgroup.

## Objectives

- Install Active Directory Domain Services and create one forest.
- Create organizational units, security groups, and test users.
- Delegate password reset to a help-desk group.
- Set an account lockout policy and a small workstation baseline.
- Trace a domain-join failure back to DNS.

## Technologies Used

- Windows Server 2025 or 2022 evaluation
- Windows 11 Pro, Enterprise, or Education
- Active Directory Domain Services
- DNS
- Group Policy

## Project structure

| Path | Purpose |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | Topology, names, and addresses |
| [docs/installation-guide.md](docs/installation-guide.md) | Host, server, and domain-join steps |
| [docs/user-management.md](docs/user-management.md) | OUs, groups, users, and delegation |
| [docs/group-policy.md](docs/group-policy.md) | Lockout policy and workstation baseline |
| [docs/dns-troubleshooting.md](docs/dns-troubleshooting.md) | Name resolution and a reversible DNS test |
| [docs/security-checklist.md](docs/security-checklist.md) | Isolation and credential handling |
| [docs/validation-checklist.md](docs/validation-checklist.md) | Checks to run before marking a stage done |
| [docs/troubleshooting-log.md](docs/troubleshooting-log.md) | Blank incident log |

## Setup

Follow [docs/installation-guide.md](docs/installation-guide.md) from Stage 1. Store ISOs and virtual disks in `C:\ADLab\`, not in this repository.

## Current status

The guides are written. The validation checklist is still **Not verified**, and the troubleshooting log has no incidents.
