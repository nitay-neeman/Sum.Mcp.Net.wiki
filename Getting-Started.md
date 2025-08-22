# Getting Started

Follow these steps to build and run **Sum.Mcp.Net** locally.

## Prerequisites
- **.NET 9 SDK**
- Git
- (Optional) Docker & Docker Compose

## Clone
```bash
git clone https://github.com/nitay-neeman/Sum.Mcp.Net.git
cd Sum.Mcp.Net
```

## Build & Run
```bash
dotnet build -c Release
dotnet run -c Release
```

The server will start and expose MCP endpoints as defined in the project.

## Run with Docker
```bash
docker build -t sum-mcp-net:latest .
docker run --rm -p 8080:8080 sum-mcp-net:latest
```

## Connect a Client
Use any MCP-compatible client (AI agent, dev tool, etc.). Configure the client with the server URL and call the tools via `tools/list` and `tools/call` JSON-RPC methods.

### Minimal JSON-RPC examples
**List tools**
```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list" }
```

**Call a tool**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "sum.hello",
    "arguments": { "name": "World" }
  }
}
```
