# OpenGraph.io Skill Examples

Real examples generated with the OpenGraph.io skill.

---

## 1. Social Card Generation

**Prompt:**
> "A modern social media card for OpenGraph.io - a web data extraction and AI image generation API. Show icons for link/URL, screenshot camera, code brackets, and sparkles for AI. Use a dark gradient background with blue and purple accents."

**Settings:**
- kind: `social-card`
- aspectRatio: `og-image` (1200×630)
- stylePreset: `vercel`
- quality: `high`

**Result:**

![OpenGraph.io Social Card](social-card.jpg)

**Cost:** ~$0.15 | **Time:** ~30 seconds

---

## 2. Architecture Diagram

**Prompt:**
```mermaid
graph TD
    subgraph Client[AI Assistant]
        A[Claude/Cursor/VSCode]
    end
    subgraph MCP[OpenGraph MCP Server]
        B[Tool Router]
    end
    subgraph APIs[OpenGraph.io APIs]
        C[Site/Unfurl]
        D[Screenshot]
        E[Scrape]
        F[Query]
        G[Image Gen]
    end
    A -->|MCP Protocol| B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
```

**Settings:**
- kind: `diagram`
- diagramSyntax: `mermaid`
- stylePreset: `github-dark`
- quality: `high`

**Result:**

![Architecture Diagram](architecture-diagram.png)

**Cost:** ~$0.01 | **Time:** ~10 seconds

---

## 3. Branded Company Card

**Prompt:**
> "A professional cybersecurity social media card. Dark background with a shield icon, lock symbol, and digital circuit patterns. Text: SecureCoders - Expert Cybersecurity Services. Colors: deep blue (#0A192F), electric blue (#64FFDA)."

**Settings:**
- kind: `social-card`
- aspectRatio: `og-image`
- stylePreset: `corporate`
- brandColors: `["#0A192F", "#64FFDA"]`
- quality: `high`

**Result:**

![SecureCoders Card](securecoders-card.jpg)

**Cost:** ~$0.15 | **Time:** ~30 seconds

---

## 4. Web Data Extraction

**Task:** Extract metadata and capture screenshot from SecureCoders.com

### OpenGraph Data
```json
{
  "title": "SecureCoders - Expert Cybersecurity Services & Penetration Testing",
  "description": "Protect your business with expert cybersecurity services...",
  "image": "https://securecoders.com/sc-icon-large.webp",
  "type": "website"
}
```

### Screenshot
![SecureCoders Screenshot](https://og-screenshots-prod.s3.amazonaws.com/1366x768/light/banner_block/partial_page/80/40776f4af51dec793046ffb507fefac2197ec353b5921864d2edb616275e897e/none/none.jpeg)

**Cost:** ~$0.001 per request

---

## Try These Prompts

### Social Cards
- "Create a launch announcement card for a new AI product"
- "Generate a blog post header about machine learning"
- "Design a Twitter card for a tech conference"

### Diagrams
- "Create a CI/CD pipeline diagram: Code → Build → Test → Deploy → Monitor"
- "Generate an OAuth2 authentication flow"
- "Design a microservices architecture for an e-commerce app"

### Icons
- "A modern app icon for a productivity tool"
- "A minimalist logo for a cloud storage service"
- "A fintech app icon with a dollar sign"

### QR Codes
- "Generate a QR code for https://opengraph.io with tech styling"
- "Create a branded QR code with gradient background"

---

## Iteration Example

Start with a basic icon, then refine:

1. **Initial:** "A simple cloud icon"
2. **Iterate:** "Add a gradient from blue to purple"
3. **Iterate:** "Make it more 3D with subtle shadows"
4. **Iterate:** "Add small sparkles around it"

Each iteration builds on the previous asset, maintaining consistency while improving.
