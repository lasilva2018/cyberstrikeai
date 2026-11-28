# Role configuration file description

This directory contains all role configuration files, each definingAIBehavioral patterns and available tools.

## Create new role

when creating a new role, please `roles/` Create under the directory YAML The file should be in the following format:

**Method1: Explicitly specify the tool list (recommended)**
```yaml
name: role name
description: Role description
user_prompt: User prompt (appended before user message to guide)AIBehavior)
icon: "Icon (optional)"
tools:
    # Add the tools you need...
    # ⚠️ Important: Recommended to include the following core built-in MCP Tools (vulnerability and knowledge base)
    - record_vulnerability
    - list_knowledge_risk_types
    - search_knowledge_base
enabled: true
```

**Method2: not settoolsFields (using all enabled tools)**
```yaml
name: role name
description: Role description
user_prompt: User prompt (appended before user message to guide)AIBehavior)
icon: "Icon (optional)"
# Not settoolsfields, all will be used by defaultMCPtools enabled in management
enabled: true
```

## ⚠️ important reminder: core built-in MCP tool

**If set `tools` field, please make sure to include the following tools in the list (at least these three):**

1. **`record_vulnerability`** - Vulnerability management tool used to record discovered vulnerabilities
2. **`list_knowledge_risk_types`** - Knowledge base tool, list available risk types
3. **`search_knowledge_base`** - Knowledge base tool, search knowledge base content

Can also be added as needed WebShell, batch tasks, and other built-in or external tools (to MCP subject to those enabled in management).

**Skills(skill pack)**: at **Pi Single-agent or multi-agent** Built-in during session **`skill`** Load tools on demand `skills_dir` Under the package, with role YAML No binding relationship.

**Note**: If not set `tools` field, the system will use all by default MCP tools enabled in management. To explicitly control the tools available to roles, it is recommended to explicitly set `tools` Field.

## Role configuration field descriptions

- **name**: Role name (required)
- **description**: Role description (required)
- **user_prompt**: User prompt, appended before the user message for guidanceAIAdopt specific testing methods and focus areas (optional)
- **icon**: role icon, supportsUnicode emoji(optional)
- **tools**: Tool list specifying available tools for this role (optional)
  - **If not set `tools` field**: Selected by default**AllMCPtools enabled in management**
  - **If set `tools` field**: Use only the tools specified in the list (recommended to include at least the core built-in tools mentioned above)
- **enabled**: Whether to enable this role (required,true/false)

## Example

Refer to other role files in this directory, such as `Penetration testing.yaml`、`WebApp scan.yaml` etc.
