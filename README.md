# Monipix AI Video Generator (`monipix-video-generator`)

Generate short text-to-video and image-to-video clips with Monipix.

Powered by **Monipix** Remote MCP (`https://video-generator.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-video-generator-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-video-generator-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-video-generator": {
      "url": "https://video-generator.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Turn my product photo into a 5-second 9:16 video ad with a smooth hero reveal (show quote first)`
- `Create a 6-second 480p landscape video of ocean waves hitting volcanic rocks at sunrise using Grok Imagine`
- `Open Monipix Video Studio to explore presets, models, and my recent videos`

## Links
- Product page: https://monipix.com/tools/text-to-video
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
