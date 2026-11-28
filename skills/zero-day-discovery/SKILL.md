---
name: zero-day-discovery
description: >-
  0dayAutonomous Discovery Engine:Variant analysis/Patch gap/diff/Fuzzing/Taint analysis/N-dayWeaponization/Hunter mindset.Use when public vulns not found and need to discover 0day or weaponize N-day.
metadata:
  tags: [Penetration testing, penetration-testing, red team]
---

## 0day Autonomous Discovery Engine (discovers zero-days when none are found online)

```
Core Shift: from"Match against known vulnerability databases"→"Understand code/How does the protocol work,Infer where it might break".0dayIt’s not luck,It’s a method.
Five main roads:
  1.Variant analysis(Most prolific): Get oneCVEPatch→Extract vulnerability patterns→Whole databasegrepSame pattern elsewhere→Not covered by the patch=0day
  2.Patch gap: Read the patch filtering logic,Blacklists can almost always be bypassed(Missed a certain encoding/Equivalent function/Alias)→NewCVE
  3.Differential testing: Inconsistent understanding of the same input by two components(WAF vs Backend/Validator vs Executor)→smuggling/SSRFBypass
  4.Fuzzing: Writeharness(Functions that wrap and handle untrusted input)+Corpus generation/dictionary+Crashtriage(Reproducible/controllable/Exploitability)
     AFL++/libFuzzer(Coverage-guided search for memory corruption) boofuzz(Protocol) radamsa(Black-box) restler(REST API)
  5.Taint analysis(Source code access is the strongest): source(parameter/Header/Deserialization fields)No validsanitizertosink(exec/SQL/Template)=0day
     CodeQLWritequeryAutomatically solve for data flow reachability / Semgrep / Joern
N-dayWeaponization(advisoryReleased but not found anywhere onlinePoC): From patchdiffReverse reconstructionexploit(bindiff/diaphorabinary diffing,
  Vendorregression testOften justPoCprototype)→Local lab tested successfully→Hit the target. Maximize vulnerability window,One of the most valuable red team capabilities.
Hunter mindset(Read any code/endpoint/Layer-by-layer protocol interrogation,Each"Yes"all are0dayCandidate):
  Trust boundary:Is the input assumed to be trustworthy??When does this not hold? | State timing:Can the state between two steps be changed?(TOCTOU)?Can the order be shuffled??
  Parse normalization:Parse count?normalizeBefore or after validation?? | Boundary extremes:Negative number/0/oversized/Type confusion/encoding/nullByteDance?
  Implicit capability:this feature"By the way"What it gave me? | Uniqueness:ID/tokenPredictable??"Secret"is it really a secret?
Turn component into"Assumptions checklist"one by one: File upload implicit assumptions"Upload images only/Extension is trusted/Filename without path/The content is just data"→one by one=vulnerability,combination=Chain.
0dayverify(compareCVEHigher requirements): Reproducible(MinimumPoC)+Root cause is clear(Which line/Which assumption)+Impact verified(Actual read/write execution)+Rule out false positives.
```

