# references and external links (example)

This file is used to verify skills within the package **`references/`** Is the directory listed? API、HTTP `resource_path` and normal recognition of multi-agent local file tools.

## Testing method (within authorized environment)

1. `GET /api/skills/cyberstrike-pi-demo` In response `package_files` Should include `references/citations.md`.
2. `GET /api/skills/cyberstrike-pi-demo?resource_path=references/citations.md` It should return the contents of this article.
3. Multi-agent and enabled `skills.filesystem_tools` This file can be read via relative path when

## Placeholder reference

- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)(For link format example only)
