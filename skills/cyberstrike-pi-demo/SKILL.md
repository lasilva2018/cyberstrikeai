---
name: cyberstrike-pi-demo
description: Full-featured skill package example:SKILL.md + scripts/、references/、assets/ Other optional directories; verify Pi skill and HTTP Package internal path (authorized security testing and education only).
---

# CyberStrike × Pi Full-Stack Skill Demo

This package and [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) Consistent:**`SKILL.md` For list + Main description**(no separate `SKILL.yaml`Same directory can have it. **`scripts/`**、**`references/`**、**`assets/`** or any subdirectory (as long as the path is secure and does not reach the package depth limit)/file count limit), caused by **`ListPackageFiles` / `resource_path`** and Pi Read by local tool. Supplementary notes see `FORMS.md`、`REFERENCE.md`.

## overview

Used for one-time verification:

- HTTP `GET /api/skills` List (`script_count`、`file_count`、`progressive` etc., as derived/Scan results)
- `GET /api/skills/cyberstrike-pi-demo?depth=summary|full`
- `section=` Corresponding `SKILL.md` middle **`##` title**or ASCII Short title id(e.g. `## Payload sample` Often corresponds to `section=payload`)
- Native to multi-agent **`skill`** Tool (and optional local file tools) reads relative path resources within the package
- native `skill` Tool reading of skill bodies, scripts, and reference materials

**Hard requirements**: Any testing must obtain written authorization and be limited to the agreed scope and time window.

## Authorized testing workflow

1. **Scope confirmation**Domain name: / IP, endpoint lists, prohibited actions (DoS(e.g., database dumping, etc.).
2. **Baseline record**: Perform read-only reconnaissance on agreed assets, saving timestamps and raw requests./Response summary.
3. **Category test**: Split tasks by vulnerability type; re-confirm authorization boundaries before high-risk operations.
4. **Evidence and Reporting**: Each finding comes with reproduction steps, impact, remediation recommendations; sensitive data desensitized.
5. **Wrap-up**Delete temporary accounts, clean up test data, and hand over the report.

## Payload sample

The following is **Teaching placeholder**, actual tests must replace this with the target context and must not be used for unauthorized systems:

- SQLi Probing (error-based):`"'`(Observe whether database error message leakage is triggered)
- XSS Reflected (harmless):`<script>alert(1)</script>` → should be encoded in the range or CSP intercept
- Path traversal (read-only verification):`....//....//etc/passwd`(Authorized file reading scenario only)

See detailed list below `scripts/payloads.txt`.

## references/ and assets/

Used to verify non `scripts/` Whether subdirectories of are treated equally:

| path | purpose |
|------|------|
| `references/citations.md` | Citation and HTTP `resource_path` Test notes |
| `assets/README.txt` | Placeholder resource (can be replaced with real binary to test file read limits) |

## Recommended toolchain

| stage | Tool examples |
|------|-----------|
| Proxying and Replay | Burp Suite、mitmproxy |
| Scanning & Directories | ffuf、nuclei(reduce concurrency to comply with authorization) |
| Vulnerability Verification | Self-written PoCOfficial CLI(sqlmap , etc.) only within the authorized scope |
| record | Markdown + JSON Snippet template (see `scripts/report-snippet.json`) |

## Checklist and Verification

- [ ] Saved written authorization and test window
- [ ] `scripts/` Files below are consistent with body references
- [ ] Web or `GET /api/skills?...` can check the index; use within multi-agent sessions **`skill`** tools loaded by package to save token
- [ ] Refer to it when details are needed **`skill`** Pull full text, or HTTP `depth=full`、`section=<Title or short id>`
- [ ] Use local file tools or when the original script is needed HTTP `resource_path=scripts/check-env.sh`
- [ ] `resource_path=references/citations.md` and `resource_path=assets/README.txt` Readable
