---
name: active-directory-attack
description: >-
  Internal Network Domain Attacks:BloodHound,Kerberoast,ADCS ESC1/ESC8,NTLM Relay,Coerce,DACL,DCSync,Zerologon/NoPac/PrintNightmare,mitm6,LLMNR,LinuxIntranet.Use when attacking Active Directory, ADCS, NTLM relay, or internal domain.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## Internal Network Domain Attacks

```
=== Intranet domain(2023+Real-world main battlefield) ===
recon: BloodHound(SharpHoundcollect→Attack path) | Kerberos: GetNPUsers(AS-REP)/GetUserSPNs(Kerberoast)
🚨ADCS(CertipyAll-in-one): certipy find -vulnerable | ESC1specifySANDomain admin certificate | ESC8 relaytoCAtakeDCCertificate
🚨NTLM Relay(comparePtHimportant,PtHoften abusedEDRIntercept): ntlmrelayx -t ldap--escalate-user / -t http CA --adcs(ESC8) / RBCD
🚨Forced AuthenticationCoerce: PetitPotam(MS-EFSRPC)/coercerFull-protocol spray/printerbug → feed torelay
🚨DACLAbuse: WriteDACL→Add to myselfDCSync | Shadow Credentialscertipy shadow(GenericWritejust,Change no password, leave no trace)
DCSync: secretsdump -just-dc → krbtgt hash→Golden Ticket
🚨One-Shot Kill DomainCVE(test first,Direct hit on Domain Admin): Zerologon(CVE-2020-1472,nullifyDCMachine account password→DCSync) | NoPac(CVE-2021-42278/42287,Machine account rename requestDC TGT) | PrintNightmare(CVE-2021-34527,Print SpoolerRCE/Load malicious driver) | EternalBlue(MS17-010,oldSMBv1DirectRCE)
🚨IPv6/mitm6(Default dual-stack intranet must-hit): mitm6HijackingDHCPv6+DNS→WPAD→ntlmrelayxtoLDAP/ADCS(compareLLMNRMore covert,Preferred for modern internal networks)
LLMNR/NBT-NSpoisoning: respondercaptureNetNTLMv2→hashcatBreak/relay
Linuxintranet: RedisUnauthorized(CONFIG SET dirWriteSSH key) | NFS showmount | Docker 2375
```
