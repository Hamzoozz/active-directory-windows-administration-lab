# User management

**Status:** Not built. No users, groups, or organizational units have been created. This is the procedure, and the reason for each object.

**Where:** `DC01`, signed in as `NORTHWIND\Administrator`, after Stage 5 has been verified. Create the objects before `WS01` exists. Check the help-desk rights later, from `DC01`, with `Get-Credential`, after `avery.chen` has signed in on `WS01`. Running that check on `DC01` means a failure is in the delegation, not in the client.

**Tools:** Active Directory Users and Computers (`dsa.msc`) for the console work, and PowerShell for the checks.

## Why these containers exist

A flat list of users in the built-in `Users` container is hard to delegate and cannot receive its own Group Policy. You build a short tree under one top-level OU so the lab looks like a small company and so password-reset rights can be limited to staff accounts.

| Object | Type | Purpose |
| --- | --- | --- |
| `Northwind` | OU at the domain root | Holds everything this lab creates |
| `Northwind\Users\Staff` | OU | Test users. Delegation is applied here |
| `Northwind\Groups` | OU | Security groups, kept apart from user accounts so the list stays readable |
| `Northwind\Workstations` | OU | `WS01` will be moved here in Stage 7 |
| `Northwind\Servers` | OU | Left empty. It shows where a later file server would go |

`DC01` stays in `Domain Controllers`.

## Create the organizational units

In `dsa.msc`, right-click the node you are creating inside, then **New → Organizational Unit**. Clear "Protect container from accidental deletion" is the wrong habit. Leave protection **on**.

Create them in this order, because each one lives inside the previous where the path says so:

1. `Northwind` at the root of `northwind.test`
2. `Users` inside `Northwind`
3. `Staff` inside `Users`
4. `Groups` inside `Northwind`
5. `Workstations` inside `Northwind`
6. `Servers` inside `Northwind`

PowerShell equivalent, if you would rather see the paths exactly:

```powershell
New-ADOrganizationalUnit -Name 'Northwind' -Path 'DC=northwind,DC=test'
New-ADOrganizationalUnit -Name 'Users' -Path 'OU=Northwind,DC=northwind,DC=test'
New-ADOrganizationalUnit -Name 'Staff' -Path 'OU=Users,OU=Northwind,DC=northwind,DC=test'
New-ADOrganizationalUnit -Name 'Groups' -Path 'OU=Northwind,DC=northwind,DC=test'
New-ADOrganizationalUnit -Name 'Workstations' -Path 'OU=Northwind,DC=northwind,DC=test'
New-ADOrganizationalUnit -Name 'Servers' -Path 'OU=Northwind,DC=northwind,DC=test'
```

### Verify the OUs

```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase 'OU=Northwind,DC=northwind,DC=test' |
  Select-Object Name, DistinguishedName
```

- [ ] Six OUs exist, and `Staff` is nested under `Users`, under `Northwind`

## Create the groups

Create both groups inside `Northwind\Groups`.

| Group | Scope | Type | Why this scope |
| --- | --- | --- | --- |
| `Helpdesk` | Global | Security | Holds technician accounts. In a single domain, a global group is the usual place to put users |
| `Staff` | Global | Security | Holds every lab employee, including the technician |

You are not building domain-local resource groups or a multi-domain model. The idea to remember is: put people in a group, then grant the group a task. Do not grant the task to `avery.chen` personally.

In `dsa.msc`: right-click `Groups` → **New → Group**.

Or:

```powershell
New-ADGroup -Name 'Helpdesk' -GroupScope Global -GroupCategory Security -Path 'OU=Groups,OU=Northwind,DC=northwind,DC=test'
New-ADGroup -Name 'Staff' -GroupScope Global -GroupCategory Security -Path 'OU=Groups,OU=Northwind,DC=northwind,DC=test'
```

## Create the test users

Create every user inside `Northwind\Users\Staff`, not in the built-in `Users` container and not in `Groups`.

| User logon name | Full name | Member of | Enabled | Must change password at next sign-in |
| --- | --- | --- | --- | --- |
| `avery.chen` | Avery Chen | `Helpdesk` and `Staff` | Yes | Yes |
| `jordan.lee` | Jordan Lee | `Staff` | Yes | Yes |
| `alex.morgan` | Alex Morgan | `Staff` | Yes | Yes |
| `sam.patel` | Sam Patel | `Staff` | **No** | Yes |

For each user in `dsa.msc`:

1. Right-click `Staff` → **New → User**.
2. User logon name: the short name above. The wizard should show `@northwind.test`.
3. Choose a unique passphrase of at least 14 characters that passes complexity (upper, lower, number, symbol, and not based on the person's name). Store it in the password manager.
4. Leave "User must change password at next logon" checked.
5. For `sam.patel` only, check **Account is disabled** on that same page. A disabled account is an administrator's decision. A locked account is the result of bad passwords. They are different buttons and different help-desk calls.
6. Finish, then open the user → **Member Of** → Add the groups in the table. New users are also in `Domain Users` automatically. Leave that membership.

None of these accounts is added to Domain Admins, Enterprise Admins, Administrators, or Schema Admins. If a later step "only works" after you add `avery.chen` to Domain Admins, the delegation is wrong. Undo the extra membership and fix the delegation.

PowerShell shape, with the password typed at the prompt so it is not stored in a script:

```powershell
$ou = 'OU=Staff,OU=Users,OU=Northwind,DC=northwind,DC=test'
# Repeat for each person. -Enabled $false for sam.patel.
New-ADUser -Name 'Avery Chen' -GivenName 'Avery' -Surname 'Chen' `
  -SamAccountName 'avery.chen' -UserPrincipalName 'avery.chen@northwind.test' `
  -Path $ou -AccountPassword (Read-Host -AsSecureString 'Password') `
  -Enabled $true -ChangePasswordAtLogon $true
Add-ADGroupMember -Identity 'Helpdesk' -Members 'avery.chen'
Add-ADGroupMember -Identity 'Staff' -Members 'avery.chen'
```

Change-at-logon means `avery.chen` must sign in on `WS01` once, in Stage 7, before you use that account for the delegation test. Domain users can sign in on a workstation. They cannot sign in interactively on `DC01`.

### Verify the users

```powershell
Get-ADUser -Filter * -SearchBase 'OU=Staff,OU=Users,OU=Northwind,DC=northwind,DC=test' -Properties MemberOf, Enabled |
  Select-Object SamAccountName, Enabled, MemberOf
```

- [ ] Four users, all in the `Staff` OU
- [ ] `sam.patel` is the only disabled user
- [ ] `avery.chen` is the only test user in `Helpdesk`
- [ ] No test user is in Domain Admins

```powershell
Get-ADGroupMember -Identity 'Domain Admins'
```

The member list should be the built-in Administrator account.

## Delegate password reset

**Why:** a technician who is a Domain Admin can disable the domain while trying to reset a password. Delegation gives `Helpdesk` one job, on one OU.

**Where:** `DC01`, `dsa.msc`.

1. Right-click the `Staff` OU (the one under `Northwind\Users`, not the `Staff` group).
2. **Delegate Control**.
3. Add the group `Helpdesk`. Adding `avery.chen` here would work for one person and would teach the wrong habit.
4. **Delegate the following common tasks**.
5. Check **Reset user passwords and force password change at next logon**.
6. Finish.

That common task includes clearing a lockout on accounts in the OU. It does not include editing `Administrator`, because `Administrator` is not in the `Staff` OU. That limit is the point.

### Verify delegation

Do this only after `avery.chen` has signed in once on `WS01` and set a lasting password (Stage 7). Until that sign-in, "must change password" blocks a non-interactive test.

On `DC01`, still signed in as `NORTHWIND\Administrator`:

```powershell
$helpdesk = Get-Credential -UserName 'NORTHWIND\avery.chen' -Message 'Helpdesk'
Set-ADAccountPassword -Identity 'alex.morgan' -Reset `
  -NewPassword (Read-Host -AsSecureString 'New password for alex.morgan') `
  -Credential $helpdesk
Unlock-ADAccount -Identity 'alex.morgan' -Credential $helpdesk
```

Store the new `alex.morgan` password in the password manager. `Set-ADAccountPassword -Reset` clears the "must change" flag depending on parameters; if the next real sign-in still demands a change, that is acceptable. Record what happened.

Negative tests, which should both fail with access denied:

```powershell
$helpdesk = Get-Credential -UserName 'NORTHWIND\avery.chen' -Message 'Helpdesk'
Set-ADAccountPassword -Identity 'Administrator' -Reset `
  -NewPassword (Read-Host -AsSecureString 'This should be refused') `
  -Credential $helpdesk

$staff = Get-Credential -UserName 'NORTHWIND\jordan.lee' -Message 'Staff'
Set-ADAccountPassword -Identity 'alex.morgan' -Reset `
  -NewPassword (Read-Host -AsSecureString 'This should be refused') `
  -Credential $staff
```

- [ ] `avery.chen` can reset `alex.morgan`
- [ ] `avery.chen` cannot reset `Administrator`
- [ ] `jordan.lee` cannot reset `alex.morgan`
- [ ] You did not add anyone to Domain Admins to make a test pass

If the `alex.morgan` reset fails with access denied, the usual causes are: the wizard was run on the wrong OU, `Helpdesk` was not the principal you added, `avery.chen` is not in `Helpdesk`, or `alex.morgan` was created in the built-in `Users` container. Check those four before you grant a broader role.

## Sign-in checks that belong to Stage 7

These are done on the machines named here, after the client join:

| Attempt | Machine | Expected |
| --- | --- | --- |
| `NORTHWIND\jordan.lee` | `WS01` | Desktop opens. First sign-in asks for a new password |
| `NORTHWIND\avery.chen` | `WS01` | Desktop opens, then the delegation test above is allowed to run |
| `NORTHWIND\avery.chen` | `DC01` | Windows refuses interactive sign-in |
| `NORTHWIND\sam.patel` | `WS01` | Sign-in refused because the account is disabled |
| `NORTHWIND\alex.morgan` after you lock it in Stage 8 | `WS01` | Sign-in refused because the account is locked, until `avery.chen` unlocks it |

Disabled and locked feel similar at the sign-in screen. On `DC01`, the account properties tell them apart: **Account is disabled** is a checkbox, and **Unlock account** appears only when the account is locked. Looking at the account before you reset a password is the support habit this lab is practicing.

## Common problems

| What you see | What it usually means |
| --- | --- |
| "The password does not meet the password policy" | Shorter than 7 characters, missing complexity, or contains the user name. The domain default has not been changed |
| The new user appears under `Users` at the domain root | The click target was the container, not `Northwind\Users\Staff`. Move the user before you test delegation |
| `Get-ADUser` cannot find `avery.chen` | The account was not created, or the search base OU path is wrong |
| Helpdesk can reset `Administrator` | Delegation was applied too high, on `Northwind` or the domain, or `avery.chen` is a Domain Admin. Remove the extra right |
| `avery.chen` can sign in on `DC01` | The account was added to a privileged group. Remove that membership |
