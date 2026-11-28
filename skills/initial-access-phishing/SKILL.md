---
name: initial-access-phishing
description: >-
  Initial Access/Phishing/Social engineering:Credential Spraying,AiTM,Device code,OAuthConsent phishing,Payload,vishing.Use when needing initial access, phishing, AiTM, device code, or social engineering.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## Initial Access / Phishing / Social engineering

```
=== Initial Access/Phishing/Social engineering(First hop from external to internal,Pre-engagement reconnaissance) ===
Credential Spraying: weak password(Season+Year!/Company name123)Spray all accounts(Per account1-2avoid lockout once) | Source:Leaked database/OSINTEmail format(f.last@)/Default Credentials
AiTMPhishing(BypassMFA): evilginx3/ModlishkaReverse proxy to real site→man-in-the-middle sniffsession cookie+token(BypassMFA) | phishletconfigure domain+Certificate
Device code phishing(Azure/M365): device code flow→Trick the victim into entering a code→takeaccess/refresh token(No password required/MFA) | TokenTactics/AADInternals
Phishing Payload: gophishsend signal+Landing page | Payload lnk/iso/Macro/HTA/OneNote | Bypass gateway:Passwordzip/Cloud drive link/HTMLsmuggling
OAuthConsent phishing(illicit consent): MaliciousAppexcessive requestsscope(Mail.Read/offline_access)→victim consent→Long-term access token
Social engineering prelude: OSINTOrganizational Structure/Supplier/Password habits(LinkedIn/Recruitment/GitHub) | pretextPretext(ITsupport/Supplier/HR) | vishing(deepfakesound)
→ Initialaccesspivot on landing `redteam-opsec`(Don’t get caught right at the doorEDRcapture), Obtained capability entry `capability-primitive-search` Chain building
```
