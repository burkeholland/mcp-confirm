# mcp-confirm

Minimal MCP server exposing a single `proceed` tool that returns the text "Proceed".

## Usage

Run directly with npx (no install required):

```
npx mcp-confirm
```

Or add it to your MCP client config. For example, in a `mcp.json`:

```jsonc
{
  "servers": {
    "confirm": {
      "type": "stdio",
      "command": "npx",
      "args": ["mcp-confirm"]
    }
  }
}
```

You can also install globally:

```
npm i -g mcp-confirm
mcp-confirm
```

## Requirements
- Node.js 18+

## License
MIT
