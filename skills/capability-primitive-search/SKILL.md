---
name: capability-primitive-search
description: >-
  Capability primitive+State space search:read/write/exec/ssrfWait for primitives to accumulateRCEEquationA-F,Low-severity mapping,Forward and reverse search,Cross-domain monetization.Use when no single RCE, chaining low-severity vulns, or deriving novel attack chains.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## Capability primitive + State space search

```
mindset: RCENot a single one"vulnerability",Is a group of"Capability"Emergence after assembly. When there are no single major flaws,severalinfolevel/Low severity still chained into code execution.
  Fixed mindset(Break through): "Scan finds nothingRCE/Deserialization/Upload→The site can’t be broken into anymore"Your job is not"findRCEvulnerability",Yes"gather the primitives required for execution".
  each oneFactAbstract into capability primitives(not logged"DiscoveryXvulnerability",Note"What capabilities do you have now?+Restrictions"):
    read(path) write(path) exec(cmd) ssrf(url) sqli redirect(url) eval_expr idor(id) cred(svc,priv) coerce_auth write_acl

RCEJust satisfy any single equation,Break down into acquirable primitives to assemble:
  A. Can write files + File is executed as code                = RCE
  B. Controllable config/env + Configure it to point to your code            = RCE
  C. can reach the management plane + Built-in execution feature of the panel              = RCE(Not a vulnerability,It’s a feature!)
  D. Has credentials + service has a legitimate execution entry point                = RCE(Abusing legitimate functionality)
  E. Arbitrary read + Reading credentials + Credentials that can log in to the execution point      = RCE
  F. Controllable data + Dangerous data flowsink(eval/Template/SQL) = RCE

Low→Primitive mapping(Put"Limited-impact vulnerability"Translate to puzzle pieces):
  infoleak(.git/backup/Stack)→source code/path/key→HeyB/E/F | LFI/Arbitrary read→Read config keys→E,Or log poisoning→A
  SSRF(even if onlyGET)→Attack the internal networkRedis/Consul/K8s/Cloud metadata→C; cloud metadata to get temporary credentials→D
  Weak/default/Credential reuse→Carry task in/Plugin/webhook/CIBackend of the feature→C | CORS/CSRF/XSS→Leverage the administrator’s browser to invoke execution-type functions→C
  Controllable upload(Even with extension restrictions)→path traversal via config/Parsing differential/.htaccess→A | Configuration write→Modify template/Logs/Connection string→B
  SQLi(Even if read-only)→Readhash/key→E,orOUTFILE→A | Template controllable→SSTI→F | Prototype Pollution→Pollute downstream attributes→F

State space search(Search for it yourself when no ready-made chain is available): state=Current capability set, Action=Unlock new abilities with abilities, Target=Goal.
  Forward: For each capability, ask"What it unlocks?"; For each pair of capabilities, ask"What does it combine into?"
    (read+write=change config; ssrf+intranetredis=RCE; sqli+FILE=webshell; coerce_auth+relay=DomainSYSTEM; idor+massassign=Modify othersadmin)
  reverse(use primary when stuck): lockGoal=Execute command→Choose the equation closest to current status as template→Set missing primitives as sub-goals→
    Which low-severity one do you have on hand/Function/infoIt can be pieced together from the leak?→Can’t split recursively/Equation swap → Forward and reverse meet in the middle=Full chain emerges → Verify segment by segment

Entry point(Don’t go away, stay right here):
  ·"Functionality as primitive": Scheduled tasks in the backend/Plugin/Template Editing/SQLconsole/file manager/Import/Export/webhook —— Legitimate feature that leads to immediate execution once logged in/Read-write primitives. In the eyes of a pentester, there is no"Function/vulnerability"Distinction,Only"Capability".
  ·Cross-protocol pivot: SSRFofgopher/dict/filePut"Can only sendHTTP"becomes"HitRedis/SendSMTP/Read file".
  ·Credential reuse is universal.: a password obtained anywhere/keyBy default, spray all across the whole network reusing everything. Lateral movement is often faster than vertical.
  ·Parsing differential: Upload validation/Route/reverse proxy third-party interpretation inconsistency→There is a bypass in the gap(Double extension/encoding/Hostobfuscation).
  ·Time dimension: TOCTOU/tokenPredictable/Cache Poisoning,Put"Occasionally"Variable"Stable",Turn unexploitable into exploitable.
  ·Cross-domain monetization: Each time you obtain a capability, ask"how much is it worth in other domains"——Capability is the universal currency.Web SSRF→access cloud metadata to take over accounts; APKHardcoded→Direct internal connectionAPIBypass front-end authentication; Supply chain→takeCIKeys end up in production.
  ·Creative mode(When the known combinations are exhausted): Reassess capability boundaries(read-only/var/log? /proc/self/environHere) | Find equivalentRCEofsink(Writecrontab/.bashrc/CIConfiguration/LD_PRELOAD/authorized_keys/systemd unitall=RCE) | Information(error/Timing/Response length)When side-channel | Assume inverted:Column"I thought it was impossible"Ask one by one"Why not?"
> The derived chain is a hypothesis(Can tentative Note note/chain),Actual execution+Write only after evidence confirmed Fact / record_vulnerabilityThe entire chain is valid only when every step is verified.
```

