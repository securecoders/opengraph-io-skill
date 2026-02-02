---
name: opengraph-io
version: 1.0.0
description: "Extract web data, capture screenshots, scrape content, and generate AI images via OpenGraph.io. Use when working with URLs (unfurling, previews, metadata), capturing webpage screenshots, scraping HTML content, asking questions about webpages, or generating images (diagrams, icons, social cards, QR codes). Triggers: 'get the OG tags', 'screenshot this page', 'scrape this URL', 'generate a diagram', 'create a social card', 'what does this page say about'."
homepage: https://www.opengraph.io
metadata: {"clawdbot":{"emoji":"🔗","requires":{"bins":["npx"],"env":["OPENGRAPH_APP_ID"]},"primaryEnv":"OPENGRAPH_APP_ID"}}
---

# OpenGraph.io

![OpenGraph.io - Extract, Screenshot, Scrape, Query, Generate](https://raw.githubusercontent.com/securecoders/opengraph-io-skill/main/examples/opengraph-hero.jpg)

Extract web data, capture screenshots, and generate AI-powered images via OpenGraph.io APIs.

## Pricing & Requirements

| Feature | Free Tier | Paid Plans |
|---------|-----------|------------|
| Site/Unfurl | ✅ 100/month | Unlimited |
| Screenshot | ✅ 100/month | Unlimited |
| Scrape | ✅ 100/month | Unlimited |
| Extract | ✅ 100/month | Unlimited |
| Query (AI) | ❌ | ✅ |
| **Image Generation** | ✅ **4/month** | Unlimited |

> 💡 **Try image generation free!** Get 4 premium image generations per month on the free plan — no credit card required.

Sign up at [dashboard.opengraph.io](https://dashboard.opengraph.io/register)

## Quick Setup

1. **Sign up** at [dashboard.opengraph.io](https://dashboard.opengraph.io/register) — free trial available
2. Configure (choose one):

**Option A: Clawdbot config** (recommended)
```json5
// ~/.clawdbot/clawdbot.json
{
  skills: {
    entries: {
      "opengraph-io": {
        apiKey: "YOUR_APP_ID"
      }
    }
  }
}
```

**Option B: Environment variable**
```bash
export OPENGRAPH_APP_ID="YOUR_APP_ID"
```

## Available Tools

### Web Data Extraction

| Tool | What it does |
|------|--------------|
| **Site (Unfurl)** | Extract OpenGraph tags, Twitter cards, meta tags from any URL |
| **Scrape** | Fetch raw HTML with JavaScript rendering |
| **Screenshot** | Capture webpage screenshots (multiple sizes) |
| **Extract** | Pull specific HTML elements (h1, h2, p, etc.) |
| **Query** | Ask AI questions about any webpage |

### AI Image Generation

| Tool | What it does |
|------|--------------|
| **Generate Image** | Create illustrations, diagrams, icons, social cards, QR codes |
| **Iterate Image** | Refine/modify existing generated images |
| **Inspect Session** | View session history and asset metadata |
| **Export Asset** | Save generated images to local filesystem |

## Usage Examples

### Extract OpenGraph data
```
"Get the OG tags from https://example.com"
"What's the title and description for this URL?"
```

### Screenshot a webpage
```
"Screenshot https://securecoders.com"
"Capture this page as an image"
```

### Ask about a webpage
```
"What services does this company offer?" (with URL)
"Summarize the pricing on this page"
```

### Generate diagrams
```
"Create a premium architecture diagram with professional styling"
"Generate a stunning Mermaid flowchart: graph TD; A-->B-->C"
```

### Create social cards
```
"Generate a premium OG image for my blog post about AI"
"Create a professional Twitter card with modern SaaS aesthetic"
```

### Generate icons
```
"Create a premium app icon with glass morphism effects"
"Generate a professional finance app icon with modern styling"
```

### Generate QR codes & app marketing
```
"Create a premium app marketing card with iPhone mockup and QR code"
"Generate an App Store download card with QR code and device preview"
```

### Scrape with proxy
```
"Scrape https://weather.com with proxy enabled"
"Fetch the HTML from this geo-blocked site using a proxy"
```

## MCP Integration (for other AI clients)

For Claude Desktop, Cursor, VS Code, etc., use the MCP server directly:

```bash
# Interactive installer
npx opengraph-io-mcp --client cursor --app-id YOUR_APP_ID

# Or configure manually in your client's MCP config:
{
  "mcpServers": {
    "opengraph": {
      "command": "npx",
      "args": ["-y", "opengraph-io-mcp"],
      "env": {
        "OPENGRAPH_APP_ID": "YOUR_APP_ID"
      }
    }
  }
}
```

See [references/mcp-clients.md](references/mcp-clients.md) for client-specific setup.

## Image Generation Details

See [references/image-generation.md](references/image-generation.md) for:
- Aspect ratio presets (og-image, twitter-card, instagram-story, etc.)
- Style presets (github-dark, vercel, stripe, neon-cyber, etc.)
- Diagram templates (auth-flow, microservices, ci-cd, etc.)
- Quality options and pricing
