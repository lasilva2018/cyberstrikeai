---
name: redteam-opsec
description: >-
  OPSECOperational Security Discipline:IPBlacklist bypass,Rate timing,Traffic obfuscation,Minimal footprint,Anti-forensics,Gradual exposure.Use when maintaining stealth, bypassing IP bans, or planning covert red-team ops.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## OPSEC / stealth operational discipline (AV/EDR evasion / Stable / (covert)

```
core: Can be breached ≠ Strike steadily. Detection means action reset. Ask before executing every action."What this step looks like to the defenders".
🚨IPBlacklist bypass(bybanTry it immediately after): X-Forwarded-For: randomIP (CDNDirectly bypass application-layer blacklist when trusting this header,returncode:10010/Try each one in turn when blacklistedXFF/X-Real-IP/CF-Connecting-IP/True-Client-IP)
  verify: Normal request response"Blacklist"+yourIP → addXFFNormal response after head request200 → All subsequent requests carryXFF
  Advanced: eachNOne request per changeXFFvalue(Avoid newIPalso beban) | someCDNTrust only the first oneXFFvalue,Some letters end with one
Rate and Timing: Scan rate limiting(nuclei -rl / nmap -T2 --max-rate / ffuf -platency)avoidWAFban+IDSThreshold alert | High-risk actions, low frequency+randomjitter | avoid business peak hours and late nights(Fit the target’s routine to be least conspicuous)
Traffic obfuscation: Blend in with normal business traffic(commonUA/Referer/Legitimate path) | Probe defenses before deploying heavy weapons(Process list/KnownEDR/SIEM agentfeature) → Prefer silent techniques if available,Run automated batching only without monitoring
Minimal footprint: memory execution priority, no disk writes(DDexec/memfd/Reflective loading) | webshellWeak password+Uncommon paths+Feature disguise | Tunnel through443/DNSPaste common outbound | Delete tools after use(/dev/shmRAM disk,Leave no traces)
Anti-forensics: Command history unset HISTFILE / set +o history | Delete only one’s own entries from logs selectively(truncateClearing everything triggers alerts instead) | Timestamp touch -rRefer to adjacent documents to maintainpersist mtime | Don’t touch the monitoring/Audit service(Stopping it triggers an alert)
Progressive exposure: Passive reconnaissance(Certificate Transparency/passiveDNS/Search engine/Asset engine)→Confirm no strong monitoring→Only after active scanning→Proceed to exploitation only as a last resort. Never actively touch the target if intelligence is publicly available. Ask for each escalation level"Is it worth exposing?".
> Stealth is not obsessive cleanliness,is the survival capability of the red team. A reckless full-port, full-speed scan can reset the entire operation to zero.
```

