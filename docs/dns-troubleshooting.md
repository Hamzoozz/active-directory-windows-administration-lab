# DNS troubleshooting

**Status:** Not built. No DNS queries have been run. The tables describe a healthy answer. They are not output from this lab.

Active Directory is a DNS application. The client does not find `northwind.test` by broadcast. It asks the DNS server in its network settings for service records, then it connects to the host those records name.

## What promotion creates

On `DC01`, the DNS Server role holds two AD-integrated forward lookup zones:

| Zone | What it is for |
| --- | --- |
| `northwind.test` | Names such as `dc01.northwind.test` |
| `_msdcs.northwind.test` | Domain-controller locator records used during sign-in and join |

The record that matters most when a join fails is:

`_ldap._tcp.dc._msdcs.northwind.test`

It is a service (SRV) record. A healthy answer names `dc01.northwind.test` and port `389`. An A record then turns `dc01.northwind.test` into `192.168.50.10`.

If either step is wrong, the sign-in error is often "a domain controller could not be contacted." The failure looks like Active Directory. The usual cause is DNS.

## Where to run commands

| Question | Machine | Why |
| --- | --- | --- |
| Did the domain controller register itself? | `DC01` | Removes the client from the problem |
| Can the PC I am supporting find the domain? | `WS01` | This is the view a help-desk caller actually has |
| Which DNS server did this PC ask? | The same PC you are testing | `Resolve-DnsName` prints the server it used |

Run these from PowerShell.

### On DC01, after Stage 5

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 |
  Select-Object InterfaceAlias, ServerAddresses
Get-Service DNS | Select-Object Status, StartType
Get-DnsServerZone | Select-Object ZoneName, ZoneType, IsDsIntegrated
Resolve-DnsName dc01.northwind.test
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.northwind.test
```

Healthy meaning:

| Check | Healthy result |
| --- | --- |
| ServerAddresses | `192.168.50.10` |
| DNS service | Running, start type Automatic |
| Zones | `northwind.test` and `_msdcs.northwind.test`, AD-integrated |
| A record | `192.168.50.10` |
| SRV record | Port `389`, target `dc01.northwind.test` |

### On WS01, after Stage 7 and before you call the join "done"

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 |
  Select-Object InterfaceAlias, ServerAddresses
Resolve-DnsName dc01.northwind.test
Resolve-DnsName northwind.test -Type SRV
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.northwind.test
Test-NetConnection 192.168.50.10 -Port 53
Test-NetConnection 192.168.50.10 -Port 389
```

Healthy meaning:

| Check | Healthy result |
| --- | --- |
| ServerAddresses | `192.168.50.10` and no other DNS server |
| A record | `192.168.50.10`, and the reported DNS server is `192.168.50.10` |
| SRV record | Same target and port as on `DC01` |
| Port 53 and port 389 | `TcpTestSucceeded : True` |

`ping` can fail while those ports succeed, because Windows Firewall does not have to allow ICMP. A failed ping is not a reason to turn the firewall off.

## How to read a bad answer

| What you see | What it usually means | What to check next |
| --- | --- | --- |
| DNS server address is a home router, `8.8.8.8`, or `1.1.1.1` | This PC is not asking `DC01` | Set the lab adapter's DNS server to `192.168.50.10` only. Remove the leftover NAT adapter if it is still connected |
| Query times out and the server listed is `192.168.50.10` | `DC01` is off, the DNS service is stopped, or the VMs are on different virtual switches | `Get-Service DNS` on `DC01`, then the switch name on both VMs |
| "Non-existent domain" or NXDOMAIN, and the server is `192.168.50.10` | You reached the right server and the name is wrong, or the zone was not created | `Get-DnsServerZone` on `DC01`. Confirm the name is `northwind.test`, not `northwind.local` or `northwind.com` |
| The header says `UnKnown` as the server name, and the address is `192.168.50.10` | Reverse lookup has no PTR record. Forward lookup can still be fine | Judge the A and SRV answers. Do not add a hosts-file line to hide this |
| An A record returns an address other than `192.168.50.10` | The host registered a second adapter, often a temporary NAT address | On `DC01`, disable the extra adapter and remove the stale A record in DNS Manager, then run `ipconfig /registerdns` |
| SRV query works on `DC01` and fails on `WS01` | The client is asking someone else, or it cannot reach port 53 | Compare `ServerAddresses` on `WS01` with the port test |

The hosts file (`C:\Windows\System32\drivers\etc\hosts`) is the wrong fix. A hosts line can fake one A record and still leave the SRV lookup broken, so the join fails in a way that looks random. Fix the DNS server setting instead.

Flush the client's cache after you correct a setting, or you will spend ten minutes looking at the old answer:

```powershell
Clear-DnsClientCache
```

## Stage 9 exercise

Do this only after Stage 7 verification has passed. The point is to see one failure, write down your actual output, and put the client back.

**Where:** `WS01`.

1. Record the working `Resolve-DnsName dc01.northwind.test` output in your notes, with the DNS server address visible.
2. Change only the DNS server on the lab adapter to `1.1.1.1`. Leave the IP address as `192.168.50.20`.
3. Run `Clear-DnsClientCache`.
4. Run `Resolve-DnsName dc01.northwind.test` again.
5. Run `nltest /dsgetdc:northwind.test` if `nltest` is present.
6. Add one row to [troubleshooting-log.md](troubleshooting-log.md) using the words and error text you just saw. Quote the command output. Do not copy an error message from this guide into the log if it is not the text you received.
7. Put the DNS server back to `192.168.50.10`.
8. Run `Clear-DnsClientCache` and `Resolve-DnsName dc01.northwind.test`.
9. Update the same log row with the recovery result.

- [ ] The broken query and the recovered query are both in the troubleshooting log, in your words
- [ ] DNS is `192.168.50.10` again before you start another stage
- [ ] You did not leave `1.1.1.1` in place and then "fix" the join by editing the hosts file

| What you see during the exercise | What it usually means |
| --- | --- |
| The name still resolves to `192.168.50.10` after the change | The cache was not cleared, a second adapter still points at `DC01`, or the DNS change was made on the host instead of `WS01` |
| After you restore DNS, the name still fails | The lab adapter is not the one you edited, `DC01` changed while you were testing, or the cache was not cleared |
| The whole VM has no network | The IP address was removed as well. Put back `192.168.50.20/24` and DNS `192.168.50.10` |

## Checks that are not DNS

| Symptom | Look here instead |
| --- | --- |
| DNS is correct and the clocks differ by many minutes | Time synchronization. Kerberos fails a join that DNS got right |
| DNS is correct and the password is rejected | The account password, a forced password change, a lockout, or a disabled account |
| DNS is correct and `WS01` is Home edition | Edition limit. DNS cannot fix it |
| `dcdiag` on `DC01` reports DNS failures while `WS01` is powered off | A server-side problem. Fix `DC01` before you reinstall the client |

## Commands worth remembering

| Command | Question it answers |
| --- | --- |
| `Get-DnsClientServerAddress -AddressFamily IPv4` | Who will this PC ask? |
| `Resolve-DnsName dc01.northwind.test` | Can that server turn the DC's name into `192.168.50.10`? |
| `Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.northwind.test` | Can it find a domain controller record? |
| `Test-NetConnection 192.168.50.10 -Port 53` | Can this PC reach DNS, even if ping is blocked? |
| `Clear-DnsClientCache` | Am I looking at a fresh answer? |
| `Get-DnsServerZone` on `DC01` | Does the zone exist at all? |
