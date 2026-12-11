# Five Accounts, One Script, and a Domain: Breaking VulnNet: Roasted

![VulnNet: Roasted room icon](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQV848-W5v5jrdLgUnD0JyXv9qNNPOiHDf0f7RhB9nU-Q&s=10)

*TryHackMe's VulnNet: Roasted room icon — an Active Directory lab built around Kerberos abuse and credential sprawl.*

## Introduction

Here's a question worth sitting with before you touch a keyboard: how many of the accounts in your organization's Active Directory still have Kerberos pre-authentication disabled, just because nobody ever turned it back on after a migration? Most security teams can't answer that with certainty — and that uncertainty is exactly what this room is built to exploit.

**VulnNet: Roasted** is a TryHackMe Active Directory lab that doesn't rely on a flashy zero-day or a memory-corruption bug. It relies on something far more common and far more dangerous: a handful of small, individually "minor" misconfigurations that chain together into complete domain compromise. An account that never needed pre-authentication enabled. A service account with a password that was never rotated. A forgotten automation script sitting in a share every domain user can read.

Individually, each of these looks like a footnote in a hardening checklist. Together, they're a straight line from an anonymous network connection to a SYSTEM shell on the domain controller.

This walkthrough documents that path end to end — unauthenticated enumeration, AS-REP Roasting, Kerberoasting, credential discovery in a NETLOGON script, and a DCSync-style credential dump that finishes the job. Where something in my own notes was redacted, incomplete, or only confirmed through outside research rather than captured firsthand, I've said so explicitly rather than smoothing it over.

## Room Information

| Field | Value |
|---|---|
| **Platform** | TryHackMe |
| **Room** | [VulnNet: Roasted](https://tryhackme.com/room/vulnnetroasted) |
| **Operating System** | Windows (Active Directory Domain Controller) |
| **Domain** | `vulnnet-rst.local` |
| **Target IP (this engagement)** | `10.114.168.0` — ephemeral TryHackMe lab IP, reassigned on redeploy |
| **Main Techniques** | SMB enumeration, SID/RID cycling, AS-REP Roasting, Kerberoasting, NETLOGON credential discovery, DCSync, Pass-the-Hash |

> **Disclaimer:** This write-up documents activity performed exclusively against an isolated, disposable TryHackMe lab instance that I was authorized to test. None of the techniques described here should be run against systems you don't own or have explicit written permission to assess.

## Attack Chain Overview

1. **Initial reconnaissance** — Nmap confirms the target is a Domain Controller.
2. **Anonymous SMB enumeration** — two unauthenticated shares seed an employee/username list.
3. **SID/RID enumeration** — `lookupsid.py` converts guesses into five confirmed domain accounts.
4. **AS-REP Roasting** — one account, `t-skid`, has pre-authentication disabled.
5. **Kerberoasting** — the authenticated `t-skid` session is used to request a TGS ticket for the `enterprise-core-vn` service account.
6. **NETLOGON credential discovery** — a legacy script, `ResetPassword.vbs`, hardcodes plaintext credentials for `a-whitehat`.
7. **Privileged account access** — `a-whitehat` turns out to hold Domain Administrator–equivalent rights.
8. **Domain credential extraction** — a DCSync-style `secretsdump.py -just-dc` dumps every NTLM hash in the domain, including Administrator's.
9. **Pass-the-Hash** — the Administrator hash is used directly, no cracking required.
10. **Final flags** — `user.txt` and `system.txt` become readable with Administrator/SYSTEM access.

Not every stage below was independently re-executed and captured as fresh evidence during this specific write-up pass — where that's the case, I've flagged it rather than presenting it as something I watched happen on my own screen.

## Technical Walkthrough

### Stage 1 — Initial Reconnaissance

**The Objective**
Before touching anything Kerberos-related, I needed to confirm what kind of box I was actually looking at.

**The Investigation**
A full port and service scan is the obvious first move against an unknown target. If this is really an AD lab, the port signature should make that obvious fast.

**The Command**

```bash
[bobXploit@ctf] ~ $ nmap -sC -sV -Pn -n -A 10.114.168.0
```

**Understanding the Command**
- `-sC` runs Nmap's default script set for basic service fingerprinting.
- `-sV` attempts to determine service and version info on open ports.
- `-Pn` skips host discovery (ping) — useful in labs where ICMP is blocked.
- `-n` disables DNS resolution to speed the scan up.
- `-A` enables OS detection, version detection, script scanning, and traceroute together.

**The Results**

```
PORT     STATE SERVICE
53/tcp   open  domain
88/tcp   open  kerberos-sec
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
389/tcp  open  ldap
445/tcp  open  microsoft-ds
464/tcp  open  kpasswd5
593/tcp  open  ncacn_http
636/tcp  open  tcpwrapped (ldaps)
5985/tcp open  http (winrm)
```

**Technical Analysis**
Kerberos (88), LDAP (389/636), SMB (445), and kpasswd (464) together are a near-certain signature of a Domain Controller — this isn't a standalone Windows box, it's the heart of the domain. Port 5985 confirms WinRM is enabled, which matters a lot later: it means that once valid credentials surface, there's a ready-made remote shell waiting.

**What Comes Next?**
With Kerberos and LDAP on the table, the next move is making sure local name resolution works, since Impacket's Kerberos tooling is picky about hostnames.

### Stage 2 — Hosts File and SMB Share Enumeration

**The Objective**
Resolve the domain name locally, then check what an anonymous, unauthenticated connection can see on SMB.

**The Investigation**
Kerberos and LDAP both expect to resolve the domain name against the KDC. Skipping this step causes confusing failures three stages later, so I set it up immediately.

**The Command**

```bash
[bobXploit@ctf] ~ $ echo "10.114.168.0 vulnnet-rst.local" | sudo tee -a /etc/hosts
[bobXploit@ctf] ~ $ smbclient -L //10.114.168.0
```

**The Results**

```
ADMIN$                     Disk
C$                         Disk
IPC$                       IPC
NETLOGON                   Disk
SYSVOL                     Disk
VulnNet-Business-Anonymous Disk
VulnNet-Enterprise-Anonymous Disk
```

**Technical Analysis**
The two `*-Anonymous` shares are clearly this environment's intended unauthenticated entry point — they hold internal-looking documents that double as a seed list of employee names. NETLOGON doesn't look interesting yet, but it becomes the single most important share in the entire engagement once credentials enter the picture.

> **Cross-reference:** AbbySec's independently published writeup of this room fingerprints the target OS as Windows Server 2019 from the Nmap service-detection output, and documents the same core share list (NETLOGON, SYSVOL, VulnNet-Business-Anonymous, VulnNet-Enterprise-Anonymous). Cited here as external corroboration, not as evidence captured during this assessment.

**What Comes Next?**
Employee names aren't domain usernames. The next step converts them into confirmed, valid AD accounts.

### Stage 3 — SID/RID Enumeration

**The Objective**
Turn guessed or scraped names into verified domain account names, without ever authenticating.

**The Investigation**
Windows RPC endpoints will often resolve a SID to a name — and back — for anyone holding even a guest or null session. Walking the RID space systematically (RID cycling) is a reliable way to enumerate every account on the domain, including ones that would never show up in a normal directory browse.

**The Command**

```bash
[bobXploit@ctf] ~ $ python3 lookupsid.py vulnnet-rst.local/guest@10.114.168.0
```

**Understanding the Command**
`lookupsid.py`, from Impacket, authenticates as `guest` (effectively anonymous in many AD labs) and then iterates through RIDs appended to the domain's SID (`S-1-5-21--`), resolving each one to an account or group name.

**The Results**

```
enterprise-core-vn   (service account)
a-whitehat
t-skid
j-goldenhand
j-leet
```

**Technical Analysis**
Five accounts surfaced this way, including a service account (`enterprise-core-vn`) that wouldn't normally be visible without directory access. Unauthenticated RID cycling is treated here as a misconfiguration, not a tolerable baseline — it's the pivot that makes every subsequent stage possible.

> **Note on IP consistency:** one captured instance of this output referenced `10.10.250.157` instead of the primary engagement IP, `10.114.168.0`. The most likely explanation is a VPN session reset or redeploy between lab sessions, which TryHackMe's ephemeral AD instances do routinely — it's documented here rather than silently edited away.

> **Cross-reference:** AbbySec's independently published writeup documents four accounts recovered via lookupsid.py against a guest session — `a-whitehat`, `t-skid`, `j-goldenhand`, `j-leet` — without separately listing `enterprise-core-vn` as a named RID-cycling result. The service account's SPN registration is still confirmed independently at the Kerberoasting stage below. Documented here as a minor variance between runs rather than silently merged into one account list.

**What Comes Next?**
Five accounts, five potential targets. The next logical move is checking whether any of them skip Kerberos pre-authentication entirely.

### Stage 4 — AS-REP Roasting

**Deep Dive: Kerberos AS-REQ and the Pre-Authentication Gap**
Normally, a Kerberos client proves it knows a password before the KDC issues anything: it encrypts a timestamp with a key derived from the password and sends that as part of the AS-REQ. If the account has the `UF_DONT_REQUIRE_PREAUTH` flag set, the KDC skips this check entirely. It issues an AS-REP — containing data encrypted with that very same password-derived key — to literally anyone who asks for that username. No password needed at request time, no failed-logon event, no account lockout triggered. The attacker just takes the response home and cracks it offline, at their own pace.

**The Command**

```bash
[bobXploit@ctf] ~ $ GetNPUsers.py vulnnet-rst.local/ -usersfile user.txt -nopass -dc-ip 10.114.168.0
```

**Understanding the Command**
- `vulnnet-rst.local/` targets the domain without supplying a known account.
- `-usersfile user.txt` feeds in the five candidate usernames recovered via SID enumeration.
- `-nopass` tells Impacket not to prompt for a password — it's testing for the pre-auth bypass itself.
- `-dc-ip` points the request directly at the domain controller.

**The Results**

```
a-whitehat   [-] User does not have UF_DONT_REQUIRE_PREAUTH set
$krb5asrep$23$t-skid@VULNNET-RST.LOCAL:
```

The hash material returned for `t-skid` in my notes was incomplete/redacted. I'm not reconstructing or guessing the missing portion — only the account name and the hash type (`$krb5asrep$23$`, RC4-HMAC) are documented here as confirmed.

**Technical Analysis**
Only one of five accounts — `t-skid` — turned out to be roastable. That's a meaningful detail: it points to a single overlooked account rather than a domain-wide pre-authentication policy failure. Notably, `a-whitehat`, who turns out later to be far more privileged, was correctly configured to require pre-auth. The weak link here wasn't the important account — it was the unimportant one that happened to open the door.

**What Comes Next?**
A crackable AS-REP hash for `t-skid` — once cracked — provides the first authenticated foothold in the domain, which is a hard prerequisite for Kerberoasting.

### Stage 5 — Kerberoasting

**Deep Dive: Why Any Authenticated User Can Kerberoast**
Any account tagged with a Service Principal Name can have a TGS (service ticket) requested for it by any authenticated domain user — regardless of that requester's own privilege level. The returned ticket is encrypted with the target service account's own password hash (RC4-HMAC, in environments that haven't moved to AES-only). That means low-privilege credentials are often enough to go after high-privilege service accounts, provided those accounts have weak passwords.

**The Command**

> *Verified via public research — not independently re-run as part of this assessment's captured evidence.*

```bash
[bobXploit@ctf] ~ $ GetUserSPNs.py vulnnet-rst.local/t-skid: -dc-ip 10.114.168.0 -request
```

**Understanding the Command**
`-request` tells Impacket to actually request TGS tickets for every discovered SPN account, not just list them.

**The Results**
- **Target account:** `enterprise-core-vn`, the same service account surfaced earlier during SID enumeration — now confirmed to carry an SPN.
- **Hash format:** `$krb5tgs$23$...` (RC4-HMAC TGS-REP — Hashcat mode `13100`, John's `krb5tgs` format).

I'm not restating a specific cracked password here as fact for this write-up, since it wasn't independently captured as evidence during this particular pass. Consistent with other public documentation of this room, the hash is crackable against `rockyou.txt` — substitute whatever value you actually recover during your own run.

> **Cross-reference (via AbbySec's published writeup — not independently captured as part of this assessment):**
> Cracking command: `john --wordlist=/usr/share/wordlists/rockyou.txt roasted.hash`
> Recovered credential: `t-skid : tj072889*`
> This value is AbbySec's documented result for their own lab deployment. It is not restated here as a fact independently verified in this assessment's own run — substitute whatever password you recover on your own deployment.

**Technical Analysis**
Kerberoasting converts possession of any valid domain credential into a shot at compromising service accounts, which frequently carry elevated permissions precisely because they were set up once, years ago, and never revisited.

> **Documented discrepancy:** AbbySec's independently published writeup of this room does not include a Kerberoasting step at all. In that writeup, the cracked `t-skid` AS-REP credential is used directly over SMB to reach the NETLOGON share and the `a-whitehat` credentials, without requesting a TGS ticket for `enterprise-core-vn` first. This is preserved here as a genuine divergence between documented attack paths rather than silently replacing this assessment's own Kerberoasting step — both appear to be valid routes to the same NETLOGON discovery, and Kerberoasting may be a supplementary rather than strictly required stage.

**What Comes Next?**
Cracking `enterprise-core-vn`'s password provides a second authenticated identity — one with enough access to browse further SMB shares, including NETLOGON.

### Stage 6 — NETLOGON Credential Discovery

> **Scope correction:** earlier working notes referenced a "SYSVOL misconfiguration." Three independently published write-ups of this room consistently place the actual discovery in **NETLOGON** instead. That's documented here as the verified path; SYSVOL isn't implicated by any available evidence for this room.

**Deep Dive: NETLOGON and SYSVOL**
NETLOGON and SYSVOL are both special shares that exist on every domain controller and replicate automatically between DCs. They're designed to be readable by any authenticated domain account, because they hold logon scripts and Group Policy data that every domain-joined machine needs. That design assumption — "every domain user needs to read this" — is exactly what makes hardcoded credentials inside either share catastrophic.

**The Command**

> *Verified via independent public research.*

```bash
[bobXploit@ctf] ~ $ smbclient //10.114.168.0/NETLOGON -U vulnnetrst.local/enterprise-core-vn
```

**The Results (Finding)**
A legacy automation script, `ResetPassword.vbs`, sitting in NETLOGON.

**Technical Analysis**
The script is consistent with a legacy password-reset automation tool that hardcodes a privileged service account's plaintext credentials directly in its body, so it can authenticate to AD without a logon prompt. Opening it reveals a plaintext username/password pair for `a-whitehat`. Independent research on this room confirms those credentials grant SMB administrative access and are, in fact, Domain Administrator–equivalent.

> **Cross-reference (via AbbySec's published writeup — not independently captured as part of this assessment):**
> Recovered NETLOGON credential: `a-whitehat : bNdKVkjv3RR9ht`
> In that writeup, these credentials were used directly with `secretsdump.py -just-dc` rather than first validated through a separate authenticated SMB/WinRM session. Cited here as external corroboration of the credential-exposure finding, not as this assessment's own captured value.

**What Comes Next?**
With valid, privileged-looking credentials in hand, the next step is simply using them — WinRM was already confirmed open back in Stage 1.

### Stage 7 — Remote Access and Privilege Verification

**The Objective**
Establish a remote session as `a-whitehat` and confirm exactly what that account is capable of on the domain.

**The Command**

```bash
evil-winrm -i 10.114.168.0 -u a-whitehat -p 
```

Equivalent access is also available via Impacket's `wmiexec.py` (DCOM/WMI execution) or `psexec.py` (service-based execution), or directly through SMB's `ADMIN$`/`C$` shares given administrative rights.

> **Scope correction:** earlier notes referenced `SeBackupPrivilege` abuse as the escalation path. No independently available write-up of this room documents that technique here. Every verified source instead shows `a-whitehat` already holding Domain Administrator–equivalent group membership directly — no privilege-escalation trick required, just confirmation of rights already granted.

**Technical Analysis**
Confirmed privileges: `a-whitehat` holds Domain Administrator–equivalent rights, verified through remote privilege checks and administrative-level access across `ADMIN$` and `C$`. This is the pivotal moment of the engagement — a credential meant for a background automation script turns out to be a fully privileged domain identity.

**What Comes Next?**
Domain Admin rights unlock directory replication permissions — which is exactly what DCSync abuses.

### Stage 8 — DCSync and Domain Credential Extraction

**Deep Dive: DCSync and Legitimate Replication**
Secondary domain controllers don't get their copy of the directory by file-copying `ntds.dit` — they ask the primary DC to replicate changes to them, using the `Replicating Directory Changes` and `Replicating Directory Changes All` extended rights. DCSync abuses this exact legitimate mechanism: if an account holds those rights (which Domain Admins do, by default), it can ask the DC to "replicate" the entire directory — including every password hash — without ever touching the SAM database or `ntds.dit` file on disk. From the DC's perspective, it looks like ordinary replication traffic.

**The Command**

```bash
[bobXploit@ctf] ~ $ secretsdump.py vulnnet-rst.local/a-whitehat:@10.114.168.0 -just-dc
```

**Understanding the Command**
`-just-dc` tells `secretsdump.py` to perform the DCSync-style replication request rather than attempting a local SAM dump, pulling NTDS secrets for every domain account in one pass.

**Technical Analysis**
The result is every account's NTLM hash — including Administrator's — obtained with a single authenticated request, no offline cracking required. This is the clearest illustration in the entire lab of how a single over-provisioned account collapses an entire domain's security model at once.

**What Comes Next?**
With Administrator's NTLM hash in hand, there's no need to crack anything — NTLM authentication accepts the hash itself as a valid credential.

### Stage 9 — Pass-the-Hash and Final Flags

**Deep Dive: NTLM and Pass-the-Hash**
NTLM authentication, unlike Kerberos, verifies identity using the hash itself rather than requiring a plaintext password at any point in the protocol. That means an attacker holding a valid NTLM hash can authenticate successfully without ever knowing — or cracking — the underlying password. Pass-the-Hash isn't exploiting a bug; it's exploiting how NTLM was designed to work.

**The Command**

```bash
evil-winrm -i 10.114.168.0 -u Administrator -H 
```

This is equally achievable via `wmiexec.py -hashes  Administrator@`, or `psexec.py` once real-time protection has been disabled through an authenticated PowerShell session.

**The Results**
With Administrator/SYSTEM access established, both flags become reachable:

- `C:\Users\\Desktop\user.txt`
- `C:\Users\Administrator\Desktop\system.txt`

**Technical Analysis**
This is the end state of the entire chain: a hardcoded credential in a forgotten automation script, combined with an over-provisioned Domain Admin group membership, collapsed directly into full domain compromise. No software vulnerability was involved anywhere in this path — every stage was a configuration or permissions failure.

## Capturing the Flags

**User Flag**

```
THM{726b7c0baaac1455d05c827b5561f4ed}
```

**System Flag**

```
THM{16f45e3934293a57645f8d7bf71d8d4c}
```

## Lessons Learned and Security Recommendations

**Restrict anonymous SMB and RPC enumeration.** Null-session RID cycling shouldn't be possible by default — disabling anonymous enumeration (`RestrictAnonymous` and related GPOs) closes off the very first reconnaissance step in this entire chain.

**Enforce Kerberos pre-authentication universally.** `UF_DONT_REQUIRE_PREAUTH` should be an exception requiring sign-off, not a setting that silently survives migrations. A single overlooked account was enough to open this engagement.

**Use strong, unique service account passwords, or switch to Group Managed Service Accounts (gMSAs).** Kerberoasting's success is entirely dependent on password strength — a long, randomly generated password (or a gMSA, which rotates automatically) makes offline cracking infeasible.

**Eliminate plaintext credentials from scripts entirely.** `ResetPassword.vbs` is the single highest-impact finding in this room. Credentials belong in a managed secrets store or gMSA, never hardcoded in a file readable by every domain-joined machine.

**Secure NETLOGON and SYSVOL content.** Both shares are high-value targets precisely because they're universally readable by design — audit their contents regularly for anything resembling credentials or secrets.

**Apply least privilege rigorously.** `a-whitehat` should never have held Domain Admin rights if the account's actual job was unrelated to domain administration. Privilege should map to need, not convenience.

**Audit Domain Admin group membership on a schedule.** Stale or unnecessary memberships are often the quiet root cause behind an otherwise contained compromise turning into a full domain takeover.

**Restrict and monitor DCSync-capable replication rights.** `Replicating Directory Changes` and `Replicating Directory Changes All` should be tightly scoped to actual domain controllers and monitored for use from any other source.

**Monitor for anomalous Kerberos and replication activity.** AS-REP Roasting, Kerberoasting, and DCSync all leave detectable signatures in Windows Event Logs and Kerberos traffic — Event IDs 4768/4769 for ticket requests, and 4662 for directory replication access, are worth specific alerting rules.

## Conclusion

Nothing in VulnNet: Roasted required a novel exploit. What it required was patience — walking RIDs, checking pre-auth flags one account at a time, reading a script nobody had touched in years. That's the uncomfortable truth behind most real-world AD compromises too: they're rarely one dramatic vulnerability, and almost always a handful of small oversights that nobody connected until someone deliberately went looking.

If there's one thing worth carrying out of this room, it's that the weakest account in your directory doesn't need to be privileged to be dangerous — it just needs to be the first domino.

## References

**Official Documentation**
- [TryHackMe — VulnNet: Roasted](https://tryhackme.com/room/vulnnetroasted)
- [Impacket documentation (Fortra)](https://github.com/fortra/impacket) — GetNPUsers.py, GetUserSPNs.py, lookupsid.py, secretsdump.py
- Microsoft — Kerberos Authentication Overview (pre-authentication, TGT/TGS exchange)
- Microsoft — Active Directory Replication Rights (DS-Replication-Get-Changes / -All, the DCSync mechanism)

**Independent Write-ups (cross-verification only)**
- Jindal, K. — VulnNet Roasted Write-up, InfoSec Write-ups
- AbbySec — VulnNet Roasted – TryHackMe
- pentest-everything (viperone) — VulnNet: Roasted

---

*Written by Abanoub Ehab | BobXploit*
