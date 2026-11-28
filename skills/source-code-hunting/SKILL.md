---
name: source-code-hunting
description: >-
  Source Code Hunting:.gitleak,Dangerous functionsgrep,JS RC4Deobfuscate,semgrep/CodeQL,trufflehog,patch diff,Supply chain/CI.Use when hunting source leaks, secrets, JS deobfuscation, or supply-chain issues.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## Source Code Hunting

```
=== Source Code Hunting ===
.gitleak: git-dumper → git log -p --all(Sensitive file deleted) | .svn/.DS_Store/composer.lock
Dangerous functionsgrep: exec/system/eval/unserialize/pickle.loads/render/curl_exec + Hardcoded key(sk-/ghp_/BEGIN RSA)
JSObfuscation Cracking(RC4+base64String array pattern): 1)Extract string array(var a0G=[...]) 2)Find the decoding function(a0m(idx,key)→RC4decrypt+base64) 3)findrotation IIFE(Target offset) 4)Node.jsRebuild decoder to batch decode all strings→Obtain plaintext variable names/APIpath/Configuration
  UniAppfeature: app-service.js(Business logic,Often800KB+obfuscation) + zlsioh.dat(Encryption configuration,native .sodecrypt) + dcloud_uniplugins.json(Plugin list)
Static scanning: semgrep --config=auto quick scan / CodeQLCreate database and writequery (taintsolve+Variant analysis methodology is described in `zero-day-discovery`)
Secretsdig deep: trufflehog/gitleaks scangitAll history+dockerImage layer+npm/PyPI tarball+frontendbundle(--only-verifiedDistinguish live and dead keys)
FrameworkPatch Diff: cloneBefore and after versions diff → What was fixed=Where is the vulnerability | Dependency chain: composer.json/npm audit/pip-audit
Supply chain/CI: Dependency Confusion(Internal package name squatting publicregistry) | GHACommand Injection${{github.event.issue.title}} | self-hosted runnertakeover | .npmrc/.pypirccredentials
```
