# MCP Overview

**Model Context Protocol (MCP)** standardizes how AI runtimes connect to external tools and data. Think of it as **a uniform socket for capabilities**.

## Concepts
- **Server**: Offers tools and resources.
- **Client**: Discovers and invokes tools via JSON-RPC.
- **Tool**: A named function that accepts `arguments` and returns JSON data.

## Why MCP
- Lower integration costs: one client can call many servers/tools.
- Safer execution: tools define clear inputs/outputs.
- Composability: chain multiple tools for rich tasks.
