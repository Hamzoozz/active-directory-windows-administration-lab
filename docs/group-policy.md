# Group Policy

**Lab status: not built.** No Group Policy settings have been changed. Default Domain Policy is still the Microsoft default until you edit it on your own `DC01`.

**Where you edit:** `DC01`, Group Policy Management (`gpmc.msc`), signed in as `NORTHWIND\Administrator`.

**Where to confirm it:** `WS01` for the workstation baseline, and `DC01` for the lockout numbers. A GPO listed in the console has not applied until the computer or the domain controller shows the setting.

## The two policies

| Name | Already exists? | Linked to | What you will set |
| --- | --- | --- | --- |
| Default Domain Policy | Yes, when the domain is created | `northwind.test` | Account lockout only |
| `Northwind Workstation Baseline` | No. You create it in this stage | `OU=Workstations,OU=Northwind,DC=northwind,DC=test` | Hide the last signed-in name. Lock an idle session after 15 minutes |

Leave security filtering as **Authenticated Users**. Removing that group and adding only a user group is a known way to make computer settings silently stop applying, because the computer account can no longer read the policy. This lab does not do that.

This lab does not enable Block Inheritance or Enforced. Those are the next topic after you can predict a normal link.

## How a setting reaches a PC

1. The setting is stored in a GPO.
2. The GPO is linked to a site, a domain, or an OU. An unlinked GPO applies to nobody.
3. A computer receives **computer** settings from OUs that contain its computer account.
4. A user receives **user** settings from OUs that contain that user account.
5. Domain password and lockout rules are the exception: the domain controller applies the winning policy that is **linked to the domain**. Putting a lockout threshold on `Northwind\Users\Staff` changes local accounts on PCs in that OU. It does not change `jordan.lee`'s domain account.

Processing order, from lowest priority to highest, is local policy, then site, then domain, then OU. When two policies set the same item, the last one applied wins. You will not create a conflict on purpose. The workstation GPO is the only one setting the sign-in banner behavior, and Default Domain Policy is the only one setting lockout.

`WS01` must already sit in `Northwind\Workstations` (Stage 7) or the workstation GPO has no computer to land on.

## Account lockout

**Why:** "I typed my password wrong and now I'm locked out" is a core help-desk call. You need a threshold that actually locks, a way to read it back, and a way to unlock the account without giving the caller Domain Admin rights.

**Why Default Domain Policy:** it is already linked to the domain, which is the link that governs domain accounts. You add three numbers and no desktop settings. Mixing drive maps and wallpaper into this GPO makes later troubleshooting harder.

On `DC01`:

1. Open `gpmc.msc`.
2. Forest → Domains → `northwind.test` → Group Policy Objects → **Default Domain Policy**.
3. Edit.
4. **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy**.
5. Set:

| Policy | Value | Meaning |
| --- | --- | --- |
| Account lockout threshold | 5 invalid logon attempts | Five wrong passwords lock the account |
| Account lockout duration | 15 minutes | The account unlocks itself after 15 minutes if nobody unlocks it sooner |
| Reset account lockout counter after | 15 minutes | A correct password, or 15 quiet minutes, clears the bad-password count |

6. Close the editor.
7. On `DC01`, in an elevated PowerShell, run `gpupdate /force`.

The built-in Administrator account on a domain controller has historically been exempt from lockout. Do not rely on that, and do not type bad passwords into `NORTHWIND\Administrator` to see what happens. If you lock out every account that can administer the domain, you wait 15 minutes or you use Directory Services Restore Mode. Test with `alex.morgan` only.

### Verify the numbers

On `DC01`:

```powershell
Get-ADDefaultDomainPasswordPolicy |
  Select-Object LockoutThreshold, LockoutDuration, LockoutObservationWindow
```

- [ ] `LockoutThreshold` is `5`
- [ ] `LockoutDuration` is `00:15:00`
- [ ] `LockoutObservationWindow` is `00:15:00`

Before this edit, a new domain shows `LockoutThreshold` of `0`, which means accounts do not lock. If you still see `0`, the edit was stored somewhere else, `gpupdate` has not run on the domain controller, or you are looking at a different domain.

### Verify a real lock and unlock

**Where:** `WS01` for the bad passwords, `DC01` for the unlock.

1. At the `WS01` sign-in screen, try `NORTHWIND\alex.morgan` with a wrong password five times.
2. On `DC01`:

```powershell
Get-ADUser -Identity 'alex.morgan' -Properties LockedOut, BadLogonCount |
  Select-Object SamAccountName, LockedOut, BadLogonCount
```

3. Unlock as the technician, from `DC01`:

```powershell
$helpdesk = Get-Credential -UserName 'NORTHWIND\avery.chen' -Message 'Helpdesk'
Unlock-ADAccount -Identity 'alex.morgan' -Credential $helpdesk
```

4. Read `LockedOut` again. Then sign in on `WS01` as `alex.morgan` with the current real password.

- [ ] `LockedOut` was `True` after the bad passwords
- [ ] `Unlock-ADAccount` as `avery.chen` set it back to `False`
- [ ] `alex.morgan` could sign in afterward
- [ ] `Administrator` was not used as the lockout test

| What you see | What it usually means |
| --- | --- |
| `LockedOut` stays `False` | The threshold is still 0, the bad passwords were typed on a machine that is not in the domain, or you were failing a different account |
| Unlock returns access denied | Delegation is missing or `avery.chen` is not in `Helpdesk`. See [user-management.md](user-management.md) |
| The account is disabled instead of locked | Someone checked **Account is disabled**. Enable it. Disablement is the `sam.patel` exercise, not this one |

## Workstation baseline

**Why these two settings:** they are visible at the keyboard, they are computer settings, and they match work a desktop technician is asked to confirm. A wallpaper change is harder to prove from a command.

| Setting | Path inside the GPO | Value | Why |
| --- | --- | --- | --- |
| Interactive logon: Don't display last signed-in | Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options | Enabled | A locked or shared PC does not advertise the previous account name |
| Interactive logon: Machine inactivity limit | Same Security Options folder | `900` | The unit is **seconds**. `900` is 15 minutes. Typing `15` locks the session after 15 seconds |

### Create the GPO, then link it

Creating and linking are separate.

1. In `gpmc.msc`, right-click **Group Policy Objects** → **New** → name it `Northwind Workstation Baseline`.
2. Edit that GPO and set the two Security Options above. An unlinked GPO still shows up in the Group Policy Objects folder. That does not mean it applies.
3. Right-click the `Workstations` OU under `Northwind` → **Link an Existing GPO** → choose `Northwind Workstation Baseline`.
4. Confirm the link is on `Workstations` and not only on the domain root. A domain-wide link would also hit servers you did not mean to change.

### Apply it to WS01

**Where:** `WS01`, in a PowerShell window you ran as administrator. A normal user window can refresh user policy and can fail to refresh computer policy.

```powershell
gpupdate /force
```

Restart `WS01` after that. Computer sign-in settings are reliable after a restart.

### Verify on WS01

```powershell
gpresult /scope computer /r
```

In the computer section, **Applied Group Policy Objects** should include `Northwind Workstation Baseline`.

Then confirm the values the policy wrote:

```powershell
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
  Select-Object DontDisplayLastUserName, InactivityTimeoutSecs
```

- [ ] `gpresult` lists `Northwind Workstation Baseline` under computer settings
- [ ] `DontDisplayLastUserName` is `1`
- [ ] `InactivityTimeoutSecs` is `900`
- [ ] After you sign out, the sign-in screen does not show `jordan.lee` as the last user

| What you see | What it usually means |
| --- | --- |
| The GPO is missing from `gpresult` | `WS01` is still in the `Computers` container, the GPO is not linked to `Workstations`, or you have not restarted since the move |
| `gpresult` says access is denied | The window is not elevated. Re-open PowerShell as administrator |
| The registry values are missing | The GPO did not apply. Trust `gpresult` over the Group Policy Management console |
| The last user is still shown | You signed out of a session that started before the policy applied, or you are looking at a cached tile. Restart and sign out once more |
| The machine locks almost immediately | `InactivityTimeoutSecs` was set to `15` because the field was treated as minutes. Change it to `900` and run `gpupdate /force` again |

## What this stage does not include

No logon scripts, no mapped drives, no software installation, no Fine-Grained Password Policies, and no edit to the Default Domain Controllers Policy. Password length and complexity stay at the Windows defaults (minimum 7 characters, complexity on, maximum age 42 days). A 42-day expiration during a long lab is expected directory behavior. Record it if it happens. Do not turn on "password never expires" to avoid it.
