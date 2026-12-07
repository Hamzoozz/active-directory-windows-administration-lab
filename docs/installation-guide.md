# Installation guide

**Lab status: not built.** Check a box only after that step is done and the verification matches.

Names, addresses, and the reason for them are in [architecture.md](architecture.md). Passwords are invented at the keyboard and stored in a password manager. They are never typed into this file.

If a step fails, leave its box unchecked, add a row to [troubleshooting-log.md](troubleshooting-log.md), and stop. Do not skip ahead.

## Licensing and media

| Software | Where it comes from | How long it runs | Notes |
| --- | --- | --- | --- |
| Windows Server 2025, or 2022 if needed | Microsoft Evaluation Center | 180 days from install | Download the **ISO**. The VHD image skips the installation steps |
| Windows 11 Enterprise evaluation | Microsoft Evaluation Center | 90 days from install | Download in Stage 7, not Stage 1 |
| Windows 11 Pro | A license you already own | Your existing license | Acceptable client. Home is not |
| Windows 10 Pro | A license you already own | Already licensed | Windows 10 reached end of support on 14 October 2025. Windows 11 is the better client for this lab |

Choose **Windows Server Standard Evaluation (Desktop Experience)** when the installer asks for an edition. The choice that says only "Standard" without "Desktop Experience" is Server Core. Server Core does not include Active Directory Users and Computers or Group Policy Management.

The evaluation ISO does not need a product key from a website. If the installer demands a key, you have the wrong image. Stop and check the download page.

`slmgr /dlv` on a machine shows how many days remain. Run it after that machine exists. Rearming the evaluation later requires internet and can be done only a limited number of times. The reliable plan is to finish the lab inside the evaluation window.

Microsoft's current Server evaluation rule is stricter than "it lasts 180 days": the evaluation must be activated over the internet in the first 10 days or the virtual machine shuts itself down. Stage 3 includes that activation, then removes the internet path before the server becomes a domain controller. Re-read the download page when you get the ISO, in case Microsoft changes the window.

## Stage 1 — Host readiness and the Server ISO

**Where:** the host PC, in a normal PowerShell window. No virtual machine exists yet.

**Why:** virtualization, memory, disk, and a colliding subnet are expensive to discover after a 6 GB download and a half-installed server.

### 1.1 Record the host

Run:

```powershell
Get-CimInstance Win32_OperatingSystem |
  Select-Object Caption, OSArchitecture,
  @{N='RAM_GB';E={[math]::Round($_.TotalVisibleMemorySize/1MB,1)}}

Get-CimInstance Win32_Processor |
  Select-Object Name, VirtualizationFirmwareEnabled

Get-CimInstance Win32_ComputerSystem |
  Select-Object HypervisorPresent

Get-PSDrive -PSProvider FileSystem |
  Select-Object Name, @{N='FreeGB';E={[math]::Round($_.Free/1GB,1)}}

Get-NetIPAddress -AddressFamily IPv4 |
  Select-Object InterfaceAlias, IPAddress, PrefixLength
```

| Result | What it means |
| --- | --- |
| `VirtualizationFirmwareEnabled` is True | The CPU can run VMs |
| `VirtualizationFirmwareEnabled` is False | Stop. Enable Intel VT-x or AMD-V (often called SVM) in the PC's firmware setup, then run the check again. The firmware key depends on the PC manufacturer |
| Caption contains Home | Hyper-V is unavailable. Plan on VirtualBox from [virtualbox.org](https://www.virtualbox.org/) |
| Caption contains Pro, Enterprise, or Education | Plan on Hyper-V, which is built in |
| `HypervisorPresent` is True | A hypervisor is already running. Stay with that one. Hyper-V and VirtualBox fight when both try to own the CPU |
| RAM is under 8 GB | Stop and say so. The lab plan has to shrink before Stage 2 |
| RAM is 8 GB to under 16 GB | The lab can run slowly. Do not give both VMs 4 GB. Wait for a revised size before Stage 2 |
| Free space under 80 GB on the drive you will use | Stop. Virtual disks will fill the drive |
| Any host address in `192.168.50.0/24` | Stop and say so. The lab subnet will be changed before Stage 2 |

- [ ] Host edition, RAM, free disk, virtualization flag, and IPv4 addresses are written down outside this repository's "passed" column until someone reviews them

### 1.2 Choose one hypervisor

| Host | Use | Do not also install |
| --- | --- | --- |
| Windows Pro, Enterprise, or Education | Hyper-V | VirtualBox |
| Windows Home | VirtualBox, official build only | Hyper-V (it is not offered on Home) |

You are only choosing in this stage. Enabling Hyper-V or installing VirtualBox is Stage 2, because it changes the PC and may require a reboot.

- [ ] Hypervisor choice is written down, with the reason (host edition)

### 1.3 Download the Server ISO

1. Open the [Windows Server 2025 evaluation page](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025). Use the [2022 evaluation](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022) if 2025 is unavailable.
2. Register with Microsoft and download the **ISO**, not the VHD and not an Azure image.
3. Save it to `C:\ADLab\ISOs\`. Create that folder if it is missing. Do not save it into this Git repository or into a OneDrive-synced folder.
4. Do not mount the ISO and install it on the host. The host is the machine you are reading this on.

- [ ] The ISO file is in `C:\ADLab\ISOs\`
- [ ] You recorded the file name and size from File Explorer
- [ ] The host operating system is still the one you started with

**Stage 1 is complete only when** the hardware table is acceptable, one hypervisor is chosen, and the Server ISO is on disk. Report those facts before creating a virtual machine.

## Stage 2 — Private network and an empty DC VM

**Where:** the host's hypervisor. `DC01` is powered off at the end of this stage, with no operating system installed.

**Why:** an isolated switch is what keeps the domain controller off your home LAN. Creating the VM before installing the OS lets you check firmware settings while the disk is still empty.

### Hyper-V

1. Open "Turn Windows features on or off" and enable **Hyper-V**. Reboot if Windows asks.
2. Open Hyper-V Manager.
3. **Virtual Switch Manager** → **New virtual network switch** → **Private** → name it `Northwind-Lab`. A private switch connects virtual machines to each other and not to the host or the house.
4. **New** → **Virtual Machine**.
   - Name: `DC01`
   - Store the VM under `C:\ADLab\VMs\`
   - Generation 2
   - Memory: 4096 MB. Clear "Use Dynamic Memory"
   - Network: `Northwind-Lab`
   - Disk: 60 GB VHDX under `C:\ADLab\VMs\`
   - Install from the Server ISO you downloaded
5. Settings → Security: Secure Boot enabled, template **Microsoft Windows**.
6. Settings → Processor: 2 virtual processors.
7. Leave the VM powered off.

### VirtualBox

1. Install VirtualBox from the official site. Reboot if the installer asks.
2. **Tools** → **Network** → create an **Internal Network** named `Northwind-Lab`. Internal Network is the VirtualBox equivalent of a Hyper-V private switch: guests talk to guests, and the host stays off that network.
3. **New** virtual machine:
   - Name: `DC01`
   - Type: Microsoft Windows, version matching Server 2022 or 2025 (64-bit)
   - RAM: 4096 MB
   - Disk: 60 GB VDI, dynamically allocated, stored under `C:\ADLab\VMs\`
   - Settings → System → enable EFI
   - Settings → Processor → 2 CPUs
   - Settings → Network → Adapter 1 enabled, attached to **Internal Network** `Northwind-Lab`
   - Settings → Storage → attach the Server ISO
4. Leave the VM powered off. Do not click Start yet if you have not finished the checks below. Starting it begins Stage 3.

### Verify Stage 2

- [ ] The switch or internal network is named `Northwind-Lab` and is private / internal, not bridged and not external
- [ ] `DC01` has a 60 GB virtual disk, 2 CPUs, 4096 MB RAM, and the Server ISO attached
- [ ] `DC01` has no second network adapter
- [ ] No operating system has been installed

**Common problems**

| What you see | What it usually means |
| --- | --- |
| Hyper-V is missing from Windows Features | The host is Home edition, or the features list was opened without administrator rights |
| The VM will not start and mentions virtualization | Firmware virtualization is still off, or another hypervisor already owns it |
| The only switch offered is External or Bridged | You would be putting the future domain controller on the home network. Stop and create a private or internal switch |

## Stage 3 — Install Windows Server

**Where:** the `DC01` virtual machine console. Keyboard and mouse go to the VM. The host OS is not being reinstalled.

**Why:** this produces a normal server you can rename and promote. Desktop Experience is what makes Active Directory Users and Computers available for the help-desk tasks later.

1. Start `DC01`. If it asks for a key, choose "I don't have a product key" or continue. Do not paste a key from the internet.
2. Install **Windows Server 2025 Standard Evaluation (Desktop Experience)**, or the 2022 equivalent. Read the parenthesis before you commit.
3. Custom install. Select the empty 60 GB disk. You do not need to hand-build partitions.
4. When the VM reboots into setup, set a local Administrator password.
   - 14 characters or more, with upper case, lower case, a number, and a symbol
   - Not a password you use for email, school, banking, or work
   - Saved in a password manager, not in this repository
5. Sign in. Server Manager should open.
6. If Windows asks for a network location, choose **Public** for now. The domain profile appears only after promotion.

### Verify Stage 3

On `DC01`:

```powershell
hostname
Get-ComputerInfo | Select-Object WindowsProductName, WindowsInstallationType
```

- [ ] You are signed in on `DC01`, and Server Manager is open
- [ ] `WindowsInstallationType` is `Server` (a client install means you attached the wrong ISO)
- [ ] The product name includes Evaluation and Standard
- [ ] `hostname` still shows a generated `WIN-` name. Renaming is Stage 4
- [ ] You can state, without opening this file, where the Administrator password is stored

**Common problems**

| What you see | What it usually means |
| --- | --- |
| A command prompt and no desktop | You installed Server Core. Remove the VM disk and repeat Stage 3 with Desktop Experience. This is still early, so rebuilding is cheap |
| Setup cannot find a disk | The virtual disk was not created, or the ISO booted as a generation-1 VM with the disk on the wrong controller |
| The host PC itself is asking for a Server product key | The ISO was opened on the host. Shut that window. Do not continue setup on the host |

### 3.1 Activate the evaluation, then isolate the VM

**Why here:** activation needs a route to the internet. The lab address `192.168.50.10` has no gateway, so it cannot activate. Do this before Stage 4. The directory does not exist yet, so a temporary address cannot leave a stale domain-controller record behind.

1. Shut down `DC01`.
2. Move its only network adapter from `Northwind-Lab` to a NAT network. On Hyper-V that is the **Default Switch**. On VirtualBox, set Adapter 1 to **NAT**.
3. Start `DC01` and sign in. The adapter should get an address automatically. If you already set a static address, switch that adapter back to DHCP for this step only.
4. In an elevated PowerShell window:

```powershell
slmgr /ato
slmgr /dlv
```

5. While this adapter still has internet, open Settings → Windows Update and install updates once. This lab is not a patching project. One update pass during the window Microsoft already requires is enough.
6. Shut down `DC01`.
7. Move the only adapter back to `Northwind-Lab`.
8. Start `DC01` and confirm there is still one adapter.

- [ ] `slmgr /dlv` showed a licensed evaluation and a remaining time, and you wrote down the date
- [ ] `DC01` is back on `Northwind-Lab` with one adapter
- [ ] You did not forward any ports on your home router

**Common problems**

| What you see | What it usually means |
| --- | --- |
| `slmgr /ato` reports that the server cannot be contacted | The VM is still on the private switch, or the NAT adapter did not get an address. Check `ipconfig` for a non-`169.254` address and a gateway |
| The VM shuts down on its own a few days after install | The 10-day activation window was missed. Attach NAT and run `slmgr /ato` if the shutdown still lets you sign in |
| Two adapters are connected when you finish | Remove the NAT adapter before Stage 4. A second address becomes a wrong DNS record after promotion |

## Stage 4 — Name DC01 and set the address

**Where:** `DC01`, signed in as the local Administrator.

**Why:** promotion publishes the computer's current name and address in DNS. Renaming or switching from DHCP after promotion works, but it leaves stale records for a beginner to untangle. Do it first.

### 4.1 Rename

In an elevated PowerShell on `DC01`:

```powershell
Rename-Computer -NewName 'DC01' -Restart
```

The restart is required. After it comes back, `hostname` must print `DC01`.

### 4.2 Static IP

The adapter name is often `Ethernet`. Check it with `Get-NetAdapter` before typing it into a command.

GUI path, which is worth doing once so you know where technicians click:

1. Run `ncpa.cpl`.
2. Open the adapter that is connected (the private switch).
3. Internet Protocol Version 4 → Properties.
4. Use the following IP address: `192.168.50.10`, mask `255.255.255.0`, gateway **empty**.
5. Use the following DNS server: `192.168.50.10`. Leave the alternate empty.
6. OK.

Windows may warn that the DNS server is not responding. That is expected before DNS is installed in Stage 5. Keep `192.168.50.10`.

### Verify Stage 4

```powershell
hostname
Get-NetIPAddress -AddressFamily IPv4 |
  Where-Object { $_.IPAddress -notlike '127.*' } |
  Select-Object InterfaceAlias, IPAddress, PrefixLength
Get-DnsClientServerAddress -AddressFamily IPv4 |
  Select-Object InterfaceAlias, ServerAddresses
```

- [ ] `hostname` prints `DC01`
- [ ] The lab adapter address is `192.168.50.10/24`
- [ ] DNS server list is `192.168.50.10` and nothing else
- [ ] Default gateway is empty
- [ ] There is still no domain. `systeminfo` shows the domain as `WORKGROUP`

**Common problems**

| What you see | What it usually means |
| --- | --- |
| Address `169.254.x.x` | The adapter is still on DHCP and cannot find a DHCP server, because the private switch does not have one. Set the static address |
| Address in your home subnet, such as `192.168.1.x` | The VM is attached to an external, bridged, or default switch. Shut down and move it to `Northwind-Lab` |
| DNS shows a router or `8.8.8.8` | Replace it with `192.168.50.10` before promotion |

## Stage 5 — Install AD DS and create the forest

**Where:** `DC01`, signed in as the local Administrator.

**Why this is two actions:** installing the role copies the software and adds the management tools. The domain does not exist until promotion creates the database, the SYSVOL share, and the DNS zone. Stopping after the role install is a common reason "the domain" cannot be found: it was never created.

### 5.1 Install the role

Server Manager → **Add roles and features**.

1. Role-based installation.
2. Select `DC01`.
3. Role: **Active Directory Domain Services**.
4. Accept the added features, which include the Active Directory module and Group Policy Management.
5. Install. Leave the wizard's restart checkbox as you prefer. Promotion will reboot later anyway.

When the install finishes, the server is still in a workgroup. Confirm that before you promote:

```powershell
(Get-CimInstance Win32_ComputerSystem).Domain
```

A workgroup name here is the correct mid-step result.

### 5.2 Promote DC01

Server Manager notification flag → **Promote this server to a domain controller**.

| Wizard page | What to choose | Why |
| --- | --- | --- |
| Deployment Configuration | Add a new forest. Root domain name `northwind.test` | This is the first and only domain |
| Domain Controller Options | Forest and domain level: the highest offered. DNS checked. Global Catalog checked and greyed out. Type a DSRM password | The first DC must be a global catalog. DSRM is the offline recovery password. Store it in the password manager, separate in your notes from the daily Administrator password if you chose a different phrase |
| DNS Options | Continue past the delegation warning | There is no public parent zone for `northwind.test`. Do not try to create one |
| Additional Options | NetBIOS domain name `NORTHWIND` | This is the `NORTHWIND\` prefix |
| Paths | Leave the default database, log, and SYSVOL paths | Easier to find later |
| Review and Prerequisites | Read the results. Install | The server reboots itself. The reboot can sit on "Applying computer settings" for several minutes. Leave it |

After the reboot, sign in as `NORTHWIND\Administrator` with the same password you set during Windows setup. That local account became the domain Administrator. There is no separate "create a domain admin password" box in the wizard.

### Verify Stage 5

Elevated PowerShell on `DC01`:

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, PDCEmulator, DomainMode, ForestMode
Get-SmbShare | Where-Object { $_.Name -in 'SYSVOL','NETLOGON' }
Get-DnsServerZone | Select-Object ZoneName, ZoneType, IsDsIntegrated
Resolve-DnsName dc01.northwind.test
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.northwind.test
dcdiag /test:Connectivity /test:Advertising /test:DNS /test:NetLogons /test:Services /test:SysVolCheck
```

- [ ] `DNSRoot` is `northwind.test` and `NetBIOSName` is `NORTHWIND`
- [ ] `PDCEmulator` is `DC01.northwind.test`
- [ ] Shares `SYSVOL` and `NETLOGON` exist
- [ ] Zones `northwind.test` and `_msdcs.northwind.test` exist and are AD-integrated
- [ ] `dc01.northwind.test` resolves to `192.168.50.10`
- [ ] The LDAP SRV query returns a record pointing at `dc01.northwind.test`
- [ ] The listed `dcdiag` tests passed. If `SystemLog` fails in a broader `dcdiag` run, read the lines and record them. A noisy System log is not the same failure as a missing zone

**Common problems**

| What you see | What it usually means |
| --- | --- |
| The promotion option never appears | The role install did not finish, or you are looking at a different server in Server Manager |
| "The specified domain already exists" or a name conflict | The name was mistyped, or the adapter is on a network that already uses that name. You should be on `Northwind-Lab` |
| Prerequisite check complains about a dynamic IP | Stage 4 is incomplete |
| After reboot, sign-in says the password is wrong | You are still typing a password into the old local account prompt. Use `NORTHWIND\Administrator` |
| `Get-ADDomain` is not recognized | The Active Directory module did not install, or this PowerShell window was opened before promotion and needs to be reopened |
| `dcdiag` DNS test fails | The server's own DNS setting is not `192.168.50.10`, or the DNS service is stopped. Check `Get-Service DNS` and Stage 4 before you rebuild |

Take a hypervisor snapshot or checkpoint of `DC01` after these checks pass, and label it with the date and "after promotion". One domain controller is the only situation in which this lab treats a snapshot as a safety net.

## Stage 6 — Users, groups, and delegation

Follow [user-management.md](user-management.md). Create the organizational units, groups, users, and the delegation on `DC01` before the client exists, so a bad account is obvious before `WS01` is involved. The password-reset proof waits until `avery.chen` has signed in once on `WS01` and chosen a lasting password. Until that sign-in, "must change password at next logon" blocks the credential test.

## Stage 7 — Install WS01 and join the domain

**Where:** create the VM on the host, install Windows inside `WS01`, then use both `WS01` and `DC01`.

**Why a separate VM:** joining the host PC to a practice domain can break the computer you rely on. Home edition cannot join a domain at all. `WS01` is disposable.

**Why the order matters:** the client must use `DC01` for DNS before the join. The join writes the computer account into the `Computers` container. You then move `WS01` to `Northwind\Workstations` or the Stage 8 policy has nothing to apply to.

### 7.1 Create the client VM

Same hypervisor and the same `Northwind-Lab` switch.

| Setting | Value |
| --- | --- |
| Name | `WS01` |
| Generation / firmware | Generation 2, Secure Boot on, **TPM enabled** |
| RAM | 4096 MB static, unless Stage 1 showed the host cannot spare that |
| Disk | 64 GB, under `C:\ADLab\VMs\` |
| Network | `Northwind-Lab` only, until you learn that setup refuses to continue |

Download the [Windows 11 Enterprise evaluation ISO](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise) into `C:\ADLab\ISOs\` if you do not already have a Windows 11 Pro ISO from Microsoft.

If Windows setup will not continue without a network, add a **temporary** NAT or default-switch adapter, finish setup, then:

1. Remove that adapter, or disconnect it.
2. Leave only `Northwind-Lab`.
3. Set the static address in the next section again, because a new adapter does not inherit it.

Create a local administrator during setup if the installer allows "I don't have internet". If the evaluation build requires a Microsoft account, use one you can lose. The domain accounts from Stage 6 are what you will sign in with after the join. The Microsoft account is not a domain account.

Confirm the edition before you join:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsEditionId
```

`WindowsEditionId` must be a Pro, Enterprise, or Education edition. If it says Home, stop. That VM cannot join `northwind.test`.

### 7.2 Address WS01

On `WS01`, set:

| Setting | Value |
| --- | --- |
| IP address | `192.168.50.20` |
| Mask | `255.255.255.0` |
| Gateway | Empty, once the temporary NAT adapter is gone |
| DNS | `192.168.50.10` only |

Verify from `WS01`:

```powershell
Resolve-DnsName dc01.northwind.test
Test-NetConnection 192.168.50.10 -Port 53
Test-NetConnection 192.168.50.10 -Port 389
```

All three must succeed and the name must resolve to `192.168.50.10` before you join. A failed lookup here is a DNS or switch problem, and the join button will fail for the same reason.

Set the clock if it is off by more than a few minutes. Kerberos will refuse the join.

### 7.3 Join

On `WS01`:

1. Settings → System → About → Domain or workgroup → Change, or run `sysdm.cpl`.
2. Domain: `northwind.test`.
3. Credentials: `NORTHWIND\Administrator` and that account's password.
4. Restart when it asks.

You can do the same thing in PowerShell:

```powershell
Add-Computer -DomainName 'northwind.test' -Credential (Get-Credential) -Restart
```

At the credential prompt, the user name is `NORTHWIND\Administrator`.

### 7.4 Move the computer account

**Where:** `DC01`, Active Directory Users and Computers (`dsa.msc`).

1. Find `WS01` in the `Computers` container.
2. Move it to `Northwind` → `Workstations`.

The move is a directory change. It does not require rebuilding the client.

### Verify Stage 7

On `WS01`, after restart, sign in as `NORTHWIND\jordan.lee`. The first sign-in can take a minute while the profile is created. If the account was set to change its password, that prompt is the directory working, not an error.

```powershell
Get-ComputerInfo | Select-Object CsName, CsDomain
Test-ComputerSecureChannel
```

On `DC01`:

```powershell
Get-ADComputer -Identity 'WS01' | Select-Object DistinguishedName, Enabled
```

- [ ] `WS01` edition is Pro, Enterprise, or Education
- [ ] `CsDomain` is `northwind.test`
- [ ] `Test-ComputerSecureChannel` is `True`
- [ ] `DistinguishedName` contains `OU=Workstations,OU=Northwind,DC=northwind,DC=test`
- [ ] `jordan.lee` can sign in on `WS01`
- [ ] `sam.patel` cannot sign in on `WS01`
- [ ] `avery.chen` cannot sign in on `DC01`, and can sign in on `WS01`

**Common problems**

| What you see | What it usually means |
| --- | --- |
| "An Active Directory Domain Controller for the domain could not be contacted" | `WS01` DNS is not `192.168.50.10`, the two VMs are on different switches, or Stage 5 did not actually create the domain |
| "The clock skew is too great" or a logon failure that mentions time | The VM clocks differ. Sync them to the host |
| "The security database on the server does not have a computer account" after a retry | A failed attempt created a broken account. On `DC01`, delete the `WS01` computer object, then join again |
| Access is denied during join | The password was wrong, or the name was typed as `avery.chen` without `NORTHWIND\` and the account has no join rights you intended to use. Use `NORTHWIND\Administrator` for this lab's join |
| Domain field is missing in Settings | The client edition is Home |
| `jordan.lee` cannot sign in, Administrator on the client still can | DNS broke after the join, the password must be changed and complexity failed, or the account is locked or disabled. Check the account on `DC01` before you reinstall the client |
| Computer account is in `Computers` | The join worked. The move in step 7.4 has not been done, so Stage 8 policy will not apply yet |

## Current status

Checking a box means that step was done on the virtual machine and the check matched. Users, the domain join, and Group Policy are later stages. None of those stages have been done. `DC01`, `WS01`, and `northwind.test` are names in this guide.
