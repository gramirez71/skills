---
id: mcp-server-generator
title: MCP Config File Generator
version: 0.1.1
author: g__ramirez@hotmail.com
license: MIT
repository: https://github.com/gramirez71/mcp-server-generator
tags:
  - copilot
  - skill
  - mcp
opencode: true
inputs:
  -
    name: "AI Client"
    type: "string"
    description: |
      The target client for which the MCP configuration will be generated. Allowed values: "Copilot" or "OpenCode" (case-insensitive). The skill validates this input and rejects other values.
  -
    name: "Desired MCP Server"
    type: "string"
    description: |
      The identifier of the MCP server to configure. Valid options are listed in assets/mcp-servers.json. The skill validates that the provided value matches one entry from that file.
  -
    name: "Security"
    type: "object"
    description: |
      Security-related values required to enable the MCP server. Expected fields (examples):
        - public_key: string (PEM format)
        - app_password: string (optional; if provided, handle securely)
        - ssh_user: string (optional)
      The skill never persists secrets in plaintext; it prompts the user for secure handling or for manual entry into their secure store.
  -
    name: "JSON Configuration"
    type: "object"
    description: |
      The proposed configuration payload for the MCP server. The skill shows a preview of this JSON, validates required fields, and asks the user to confirm whether to write it to disk.
outputs:
  -
    name: "json Output"
    type: "string"
    description: |
      Path to the generated JSON file if the user approves writing it (e.g., assets/configs/<server-id>.json). If the user denies writing the file, the skill prints the JSON to command-line output instead.
---

This skill assists in generating and validating MCP server configuration files for Copilot and OpenCode clients. It collects required inputs (client, server id, and security parameters), validates them against known rules and an assets list, shows a preview of the JSON configuration, and optionally writes the configuration to disk.

## Inputs (summary)
- AI Client (string): "Copilot" or "OpenCode". Case-insensitive. Invalid values are rejected.
- Desired MCP Server (string): Must match an entry in assets/mcp-servers.json.
- Security (object): Contains public_key (PEM string) and optional fields (app_password, ssh_user). Secrets must be handled securely.
- JSON Configuration (object): Final configuration payload to preview and confirm.

## Outputs (summary)
- json Output (string): File path of written JSON or printed JSON output if the user declines writing the file.

## Sample JSON configuration

{
  "serverId": "example-mcp",
  "displayName": "Example MCP Server",
  "client": "Copilot",
  "endpoint": "https://mcp.example.com/api/v1",
  "auth": {
    "method": "public_key",
    "publicKey": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkq...\n-----END PUBLIC KEY-----"
  },
  "settings": {
    "timeoutSeconds": 30,
    "maxRetries": 3
  }
}

## Validation rules
- AI Client: must be "Copilot" or "OpenCode" (case-insensitive). Reject other values with a helpful error message.
- Desired MCP Server: must exist in assets/mcp-servers.json. If assets/mcp-servers.json is missing or empty, instruct the user how to add entries (example format below).
- Security.public_key: must be a non-empty PEM-formatted string (beginning with "-----BEGIN" and ending with "-----END"). If app_password is provided, warn about secure storage and do not write it in plaintext unless the user explicitly requests.
- JSON Configuration: required fields: serverId (string), client (string matching AI Client), endpoint (valid URL), auth.method (one of "public_key", "app_password"), and corresponding auth fields present.

## Example assets/mcp-servers.json

The skill includes 25 pre-configured MCP servers organized in the following categories:

### AI Model Providers (10)
- OpenAI, Anthropic, Microsoft Copilot/Azure OpenAI, Google Vertex AI, Cohere, Hugging Face Inference, Mistral, Aleph Alpha, Baidu ERNIE, On-Prem/Local

### Developer and Infrastructure (4)
- GitHub MCP: Repository and workflow management
- Supabase MCP: Database queries and schema exploration
- Vercel MCP: Deployment logs and build information
- Stripe MCP: Payment and billing operations

### Productivity and Workflow (4)
- Notion MCP: Workspace pages and databases
- Linear MCP: Issue tracking and project management
- Zapier MCP: Workflow automation for 8,000+ apps
- Figma MCP: Design-to-code generation and design context

### AI Intelligence and Memory (3)
- Hugging Face Hub MCP: Models, datasets, and Spaces
- Sequential Thinking MCP: Structured reasoning and planning
- Mem0 (OpenMemory) MCP: Persistent memory and context

### Search and Information Retrieval (4)
- Tavily MCP: Web search with content filtering
- Exa MCP: Code examples and documentation retrieval
- Fetch MCP: Web page extraction to markdown/HTML
- DeepWiki MCP: Repository knowledge and documentation

## Behavior and security notes
- The skill validates inputs before generating files and reports clear errors for missing/invalid values.
- By default, the skill will prompt the user to confirm writing the JSON to assets/configs/<server-id>.json. If the user declines, the JSON is printed to stdout instead of being written.
- Secrets such as app passwords should not be stored in repository-tracked files. The skill recommends storing secrets in a secure vault and records only non-sensitive configuration in repo assets.

## Examples of prompts the skill should use
- "Which AI client are you configuring? (Copilot / OpenCode)"
- "Which MCP server from assets/mcp-servers.json would you like to configure?"
- "Please paste the public key (PEM format) to enable public_key authentication."
- "Preview of generated JSON for server 'example-mcp': [show JSON]. Confirm write to assets/configs/example-mcp.json? (yes/no)"
