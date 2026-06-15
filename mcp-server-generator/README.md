mcp-server-generator
=====================

Purpose
-------
This Copilot skill assists with generating and validating MCP server configuration files for Copilot and OpenCode clients. It provides a validated sample JSON payload and an assets list of common MCP servers to choose from.

Installed path
--------------
Place this skill under your Copilot skills directory:

  %USERPROFILE%\.copilot\skills\mcp-server-generator

Files created
-------------
- SKILL.md — skill manifest and documentation
- assets/mcp-servers.json — list of preconfigured MCP server definitions (endpoints, auth method, docs)
- assets/configs/example-mcp.json — example generated config

Security notes
--------------
- Do not store secrets (API keys, app passwords) in repository-tracked files. Use a secure secrets manager or prompt users to store secrets in their vault.
- The skill will prompt for confirmation before writing any files to disk.

How to update the server list
-----------------------------
The skill includes 25 pre-configured MCP servers from the DataCamp article "Top 15 Remote MCP Servers Every AI Builder Should Know in 2026" and the top 10 MCP Server according with gemini:

**AI Model Providers (10):** OpenAI, Anthropic, Azure OpenAI, Google Vertex AI, Cohere, Hugging Face Inference, Mistral, Aleph Alpha, Baidu ERNIE, On-Prem/Local

**Developer & Infrastructure (4):** GitHub, Supabase, Vercel, Stripe

**Productivity & Workflow (4):** Notion, Linear, Zapier, Figma

**AI Intelligence & Memory (3):** Hugging Face Hub, Sequential Thinking, Mem0 (OpenMemory)

**Search & Information Retrieval (4):** Tavily, Exa, Fetch, DeepWiki

To add more servers, edit assets/mcp-servers.json with entries of this shape:

{
  "id": "provider-mcp",
  "displayName": "Provider MCP",
  "description": "Short description",
  "defaultEndpoint": "https://api.provider.com/v1",
  "authMethod": "api_key|oauth|public_key",
  "docsUrl": "https://provider.docs",
  "regions": ["global"],
  "category": "Category Name"
}

Contributing
------------
Add official endpoints and provider docs URLs where available. Verify endpoint formats and replace template values (like {resource}) with provider-specific guidance.

Support
-------
If you want changes to validation rules, default fields, or additional metadata (regions, auth types), request them and the skill will be updated accordingly.
