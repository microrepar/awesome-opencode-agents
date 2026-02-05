# Dependencies

This agent collection works with multiple AI coding platforms. Choose your preferred platform below.

## Platform Options

### OpenCode (Primary Platform)

**Installation:**
```bash
# Via npm (recommended)
npm install -g opencode

# Or via cargo (Rust)
cargo install opencode
```

**Requirements:**
- OpenAI API key or other supported provider (Anthropic, Google, etc.)
- No subscription required - pay only for API usage

**Features:**
- Multi-provider support (OpenAI, Anthropic, Google, and more)
- Free and open-source
- Terminal UI (TUI)
- LSP/AST tools built-in
- Native MCP support
- Full compatibility with Claude Code agents

**Website:** [https://opencode.ai](https://opencode.ai)

### Claude Code (Anthropic Official)

**Installation:**
```bash
npm install -g @anthropic-ai/claude-code
```

**Requirements:**
- Claude subscription (API or Pro)
- Anthropic API key

**Features:**
- Official Anthropic support
- Native MCP integration
- Optimized for Claude models

---

## Context7 MCP (Optional)

Some agents reference Context7 MCP for fetching up-to-date documentation. While not required (agents will use WebFetch as fallback), Context7 provides better documentation access.

### Installation

#### For OpenCode:

1. Add to your `.mcp.json` configuration:
```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

2. Restart OpenCode to activate

#### For Claude Code:

1. Install Context7 MCP server:
```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp
```

2. Restart Claude Code to activate

**Note:** OpenCode includes native MCP support and the same configuration format as Claude Code.

### Benefits
- Faster documentation retrieval
- Better structured responses
- Cached documentation access

Without Context7, agents automatically use WebFetch to fetch documentation from official websites.
