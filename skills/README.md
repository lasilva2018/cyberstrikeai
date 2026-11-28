# Skills Table of contents (Agent Skills / Pi)

- Each skill is**Subdirectory**Must be present at the root **`SKILL.md`**(YAML front matter:`name`、`description` + Markdown text), see [agentskills.io](https://agentskills.io/specification.md).
- **Directory name must match `name` Consistent**.
- **Runtime loading**: at **Pi Single-agent or multi-agent** Session created by native **`skill` tool**Progressive disclosure (listing various items in the system prompt skill of name/description, the model is called again **`skill`** Tool pull `SKILL.md` full text). Optional enable **`multi_agent.skills.filesystem_tools`**, using the same local `read_file` / `execute` etc. to access scripts and resources within the package.
- **Web management**:HTTP `/api/skills/*` still used for listing, editing, and uploading files within packages (implemented as `internal/skillpackage`, not MCP).
- **Runtime**: Both single-agent and multi-agent are natively **`skill`** Tools are loaded on demand.
