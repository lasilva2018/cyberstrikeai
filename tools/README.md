# Tool configuration file description

## overview

Each tool has an independent configuration file stored in `tools/` directory. This approach makes tool configuration clearer, easier to maintain and manage. The system will automatically load `tools/` All files in directory `.yaml` and `.yml` file.

## Configuration file format

Each tool configuration file is a YAML file. The following table lists the currently supported top-level fields and their mandatory requirements. It is recommended to check them item by item before submitting:

| field | Required | type | description |
|------|------|------|------|
| `name` | ✅ | string | Unique tool identifier, recommended to use a combination of lowercase letters, numbers, and hyphens. |
| `command` | ✅ | string | The actual command or script name executed, must be located in the system PATH or write to an absolute path. |
| `enabled` | ✅ | bool | whether to register to MCP; set to `false` the tool will be ignored when. |
| `description` | ✅ | string | detailed description, supports multi-line Markdownfor, provide AI In-depth understanding and `resources/read` Query. |
| `short_description` | Optional | string | 20-50 word summary, used for tool lists to reduce token consumption; automatically truncated when missing `description` Opening. |
| `args` | Optional | string[] | Fixed parameters, in order prepend To the command line, often used to define default scan modes. |
| `parameters` | Optional | array | For the list of runtime configurable parameters, see the ”Parameter Definitions” section. |
| `arg_mapping` | Optional | string | Parameter mapping mode (`auto`/`manual`/`template`), default `auto`; unless there are special requirements, it is not necessary to fill it in. |

> If a field is filled incorrectly or a required field is missed, the system will skip the tool during loading and output a warning in the log, but it will not affect other tools.

## tool description

### brief description (`short_description`)

- **purpose**: Used for tool lists, reducing the amount sent to the LLMtokenconsume
- **requirement**: one-liner (20-50characters) describing the core purpose of the tool
- **Example**:`"Network scanning tool used to discover network hosts, open ports, and services"`

### Detailed description (`description`)

Supports multi-line text, should include:

1. **tool feature description**: main functions of the tool
2. **use cases**: When to use this tool
3. **notes**: Precautions and warnings when using
4. **Example**Usage example (optional)

**important note**:
- When sending the tool list to the LLM, use `short_description`(if present)
- If not `short_description`, the system will automatically retrieve from `description` extract the first line or the first100characters
- Detailed description is available via MCP of `resources/read` API retrieval (URI: `tool://tool_name`)

This can significantly reducetokenconsumption, especially when the number of tools is large (e.g.100tools).

## Parameter Definition

Each parameter can contain the following fields:

- `name`: parameter name
- `type`: Parameter type (string, int, bool, array)
- `description`: Detailed parameter description (supports multi-line)
- `required`: required (true/false)
- `default`: default value
- `flag`: command-line flags (such as "-u", "--url", "-p")
- `position`: Position of positional argument (integer, from0Start)
- `format`: parameter format ("flag", "positional", "combined", "template")
- `template`: Template string (used for format="template")
- `options`: List of optional values (for enum types)

### parameter format description

- **`flag`**: Flag parameter, format is `--flag value` or `-f value`
  - Example:`flag: "-u"` → `-u http://example.com`
  
- **`positional`**: Positional arguments, added to the command in order
  - Example:`position: 0` → As the first positional argument
  
- **`combined`**: Combined format, format is `--flag=value`
  - Example:`flag: "--level"`, `format: "combined"` → `--level=3`
  
- **`template`**: Template format, using custom template strings
  - Example:`template: "{flag} {value}"` → custom format

### special parameters

#### `additional_args` parameter

`additional_args` is a special parameter used to pass extra command-line options not defined in the parameter list. This parameter will be parsed and split by spaces into multiple parameters.

**Use case:**
- Pass advanced tool options
- Pass parameters not defined in the configuration
- Pass complex parameter combinations

**Example:**
```yaml
- name: "additional_args"
  type: "string"
  description: "Additional tool parameters, multiple parameters separated by spaces"
  required: false
  format: "positional"
```

**Usage example:**
- `additional_args: "--script vuln -O"` → will be parsed as `["--script", "vuln", "-O"]`
- `additional_args: "-T4 --max-retries 3"` → will be parsed as `["-T4", "--max-retries", "3"]`

**Notes:**
- Parameters will be split by spaces, but contents inside quotes are preserved
- Ensure correct parameter format to avoid command injection risks
- This parameter will be appended to the end of the command

#### `scan_type` Parameters (tool-specific)

Some tools (such as `nmap`(Support) `scan_type` Parameters used to override default scan type parameters.

**Example (nmap):**
```yaml
- name: "scan_type"
  type: "string"
  description: "Scan type option, can override the default scan type"
  required: false
  format: "positional"
```

**Usage example:**
- `scan_type: "-sV -sC"` → Version detection and script scanning
- `scan_type: "-A"` → full scan

**Notes:**
- if specified `scan_type`, will replace the default scan type parameter in the tool configuration
- Multiple options separated by spaces

### Parameter description requirements

Parameter description should include:

1. **Parameter purpose**: What is this parameter for
2. **format requirements**: format requirements for parameter values (such asURLformat, port range format, etc.)
3. **example value**: Specific example values (multiple examples shown as a list)
4. **notes**: Precautions when using (permission requirements, performance impact, security warnings, etc.)

**Description format suggestions:**
- use Markdown Format for readability
- use `**Bold**` highlight important information
- Use a list to display multiple examples or options
- Use code blocks to display complex formats

**Example:**
```yaml
description: |
  TargetIPAddress or domain name. Can be a singleIP、IPScope,CIDRformat or domain.
  
  **example value:**
  - singleIP: "192.168.1.1"
  - IPscope: "192.168.1.1-100"
  - CIDR: "192.168.1.0/24"
  - Domain: "example.com"
  
  **Notes:**
  - Ensure target address format is correct
  - Required parameter, cannot be empty
```

## Parameter type description

### boolean type (bool)

Boolean parameters have special handling:
- `true`: Add flag only, no value (e.g., `--flag`)
- `false`: Do not add any parameters
- Supports multiple input formats:`true`/`false`、`1`/`0`、`"true"`/`"false"`

**Example:**
```yaml
- name: "verbose"
  type: "bool"
  description: "Verbose output mode"
  required: false
  default: false
  flag: "-v"
  format: "flag"
```

### string type (string)

Most common parameter type, supports arbitrary string values.

### integer type (int/integer)

Used for numeric parameters such as port numbers and levels.

**Example:**
```yaml
- name: "level"
  type: "int"
  description: "Test level, scope1-5"
  required: false
  default: 3
  flag: "--level"
  format: "combined"  # --level=3
```

### Array type (array)

Arrays are automatically converted to comma-separated strings.

**Example:**
```yaml
- name: "ports"
  type: "array"
  item_type: "number"
  description: "port list"
  required: false
  # Input: [80, 443, 8080]
  # output: "80,443,8080"
```

## Example

Reference `tools/` existing tool configuration files under directory:

- `nmap.yaml`: Network scanning tools (including `scan_type` and `additional_args` Example)
- `sqlmap.yaml`: SQLInjection detection tools (including `additional_args` Example)
- `nikto.yaml`: Webserver scanning tool
- `dirb.yaml`: Webdirectory scanning tool
- `exec.yaml`: System command execution tool

### Full example:nmap tool configuration

```yaml
name: "nmap"
command: "nmap"
args: ["-sT", "-sV", "-sC"]  # default scan type
enabled: true

short_description: "Network scanning tool used to discover network hosts, open ports, and services"

description: |
  Network mapping and port scanning tool used to discover hosts, services, and open ports on a network.
  
  **Main features:**
  - Host discovery: detect active hosts in the network
  - Port scan: Identify open ports on the target host
  - Service identification: detects the service type and version running on ports
  - OS detection: identify the target host’s operating system type
  - Vulnerability detection: useNSEScript detects common vulnerabilities

parameters:
  - name: "target"
    type: "string"
    description: "TargetIPaddress or domain"
    required: true
    position: 0
    format: "positional"
  
  - name: "ports"
    type: "string"
    description: "Port range, e.g.: 1-1000"
    required: false
    flag: "-p"
    format: "flag"
  
  - name: "scan_type"
    type: "string"
    description: "Scan type options, such as: '-sV -sC'"
    required: false
    format: "positional"
  
  - name: "additional_args"
    type: "string"
    description: "ExtraNmapParameter, e.g.: '--script vuln -O'"
    required: false
    format: "positional"
```

## Add new tool

To add a new tool, simply in `tools/` Create a new one in the directory YAML file, e.g. `my_tool.yaml`:

```yaml
name: "my_tool"
command: "my-command"
args: ["--default-arg"]  # Fixed parameters (optional)
enabled: true

# Short description (recommended)- Used for tool lists to reducetokenconsume
short_description: "One-sentence description of tool usage"

# Detailed description - Used for tool documentation andAIunderstand
description: |
  Detailed tool description, supporting multi-line text andMarkdownFormat.
  
  **Main features:**
  - Function1
  - Function2
  
  **Use case:**
  - Scenario1
  - Scenario2
  
  **Notes:**
  - Notes for use
  - permission requirements
  - Performance impact

parameters:
  - name: "target"
    type: "string"
    description: |
      Detailed description of target parameters.
      
      **example value:**
      - "value1"
      - "value2"
      
      **Notes:**
      - format requirements
      - usage limitations
    required: true
    position: 0  # positional parameters
    format: "positional"
  
  - name: "option"
    type: "string"
    description: "Option parameter description"
    required: false
    flag: "--option"
    format: "flag"
  
  - name: "verbose"
    type: "bool"
    description: "Verbose output mode"
    required: false
    default: false
    flag: "-v"
    format: "flag"
  
  - name: "additional_args"
    type: "string"
    description: "Additional tool parameters, multiple parameters separated by spaces"
    required: false
    format: "positional"
```

Restart the service after saving the file to automatically load the new tools.

### Tool configuration best practices

1. **parameter design**
   - Define common parameters separately for easyAIUnderstanding and using
   - use `additional_args` Provide flexibility and support advanced usage
   - Provide clear descriptions and examples for parameters

2. **Description optimization**
   - use `short_description` Reducetokenconsume
   - `description` Need detail to helpAIunderstand tool purpose
   - useMarkdownFormat for readability

3. **default value setting**
   - Set reasonable default values for common parameters
   - Boolean type default values are usually set to `false`
   - Numeric types set according to tool characteristics

4. **parameter validation**
   - Clearly specify parameter format requirements in the description
   - provide multiple example values
   - Explain parameter limitations and precautions

5. **Security**
   - For dangerous operations, add a warning in the description
   - describe permission requirements
   - Reminder to use only in authorized environments

6. **Single execution duration and timeout (best practices)**
   - If a tool frequently runs for a long time (e.g., exceeding 10～30 minutes still showing ”executing”), which is an abnormally long hang, it is recommended to:
     - at **config.yaml** of `agent.tool_timeout_minutes` Set the maximum execution time for a single tool run (default 10 minutes), after which it will automatically terminate and release resources;
     - Increase this value appropriately when a longer scan is needed (e.g. 20、30), not recommended to set to 0(unlimited);
     - On the task monitoring page, you can use ’Stop Task’ to interrupt the current conversation and subsequent tool calls for the entire task;
     - The tool implementation should support ”interruptibility” or built-in timeouts as much as possible (e.g., internal script timeout), in order to coordinate with system timeout.

## disabled tools

To disable a tool, simply set the configuration file `enabled` field set to `false`, or simply delete it/Rename the config file.

When disabled, the tool will not appear in the tool list.AIEven the tool cannot be invoked.

## Tool configuration verification

The system performs basic validation when loading tool configurations:

- ✅ Check required fields (`name`, `command`, `enabled`)
- ✅ Validate parameter definition format
- ✅ Check if parameter type is supported

If the configuration is incorrect, the system will display a warning message in the startup log, but it will not prevent the server from starting. Incorrect tool configurations will be skipped, and other tools can still be used normally.

## FAQ

### Q: How to pass multiple parameter values?

A: For array type parameters, the system will automatically convert them into a comma-separated string. For situations where multiple independent parameters need to be passed, you can use `additional_args` parameter.

### Q: How to override tool default parameters?

A: Some tools (such as `nmap`(Support) `scan_type` parameters to override the default scan type. For other cases, you can use `additional_args` parameter.

### Q: tool execution exceeded 30 What to do if it keeps showing ’Executing’ for minutes?

A: This is an abnormally long hang, recommended:
1. at **config.yaml** middle configuration `agent.tool_timeout_minutes`(default 10), a single tool exceeding this number of minutes will automatically terminate;
2. Use ”Stop Task” on the monitoring page to immediately abort the task;
3. If the tool truly requires more time, you may appropriately increase `tool_timeout_minutes`, but it is not recommended to set it to 0.

### Q: What to do if tool execution fails?

A: Check the following points:
1. Whether the tool is installed and in the systemPATHmiddle
2. Check whether tool configuration is correct
3. Whether parameter format meets requirements
4. Check server logs for detailed error messages

### Q: How to test tool configuration?

A: can use `cmd/test-config/main.go` Tool test configuration loading:
```bash
go run cmd/test-config/main.go
```

### Q: How is parameter order controlled?

A: use `position` Field controlling the order of positional arguments.**Location 0 parameters (e.g. gobuster of `dir` subcommand) will follow immediately after the command name and before all flag parameters**, so it stays compatible with clients that need it“subcommand + option”Formal CLI. The remaining flag parameters are placed in `parameters` Added in the order of the list, then by position 1、2… Add remaining positional arguments.`additional_args` Will be appended to the end of the command.

## tool configuration template

### Basic tool template

```yaml
name: "tool_name"
command: "command"
enabled: true

short_description: "Short description (20-50characters)"

description: |
  Detailed description of the tool’s functions, usage scenarios, and precautions.

parameters:
  - name: "target"
    type: "string"
    description: "Target parameter description"
    required: true
    position: 0
    format: "positional"
  
  - name: "additional_args"
    type: "string"
    description: "Additional tool parameters"
    required: false
    format: "positional"
```

### Tool template with flag parameters

```yaml
name: "tool_name"
command: "command"
enabled: true

short_description: "brief description"

description: |
  detailed description.

parameters:
  - name: "target"
    type: "string"
    description: "Target"
    required: true
    flag: "-t"
    format: "flag"
  
  - name: "option"
    type: "bool"
    description: "option"
    required: false
    default: false
    flag: "--option"
    format: "flag"
  
  - name: "level"
    type: "int"
    description: "Level"
    required: false
    default: 3
    flag: "--level"
    format: "combined"
  
  - name: "additional_args"
    type: "string"
    description: "Extra parameters"
    required: false
    format: "positional"
```

## related documentation

- main project README: view `README.md` Read the complete project documentation
- tool list: view `tools/` All tool configuration files under the directory
- APIdocument: view main README in API interface description

