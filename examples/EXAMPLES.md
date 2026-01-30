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

---

## 2. Architecture Diagram

**Prompt:**
> "Clean, professional enterprise architecture diagram. Crisp white background with blue (#0071CE) as primary color and yellow (#FFC220) accents. Horizontal flow: Left shows 'AI Assistant' card with Claude, Cursor, VSCode. Center shows 'MCP Server Tool Router' hub. Right shows 5 API service cards: Unfurl, Screenshot, Scrape, Query, Image Gen. Clean blue connecting lines with subtle yellow spark highlights at connection points. Flat design, minimal shadows, professional corporate aesthetic."

**Settings:**
- kind: `social-card`
- aspectRatio: `og-image` (1200×630)
- stylePreset: `corporate`
- brandColors: `["#0071CE", "#FFC220", "#FFFFFF"]`
- quality: `high`

**Result:**

![Architecture Diagram](architecture-diagram.png)

---

## 3. Gig-Economy Promo Card

**Prompt:**
> "Premium OpenGraph card for DashDrop grocery delivery app signup promotion. Fresh, clean aesthetic with vibrant green gradient background. Friendly delivery person carrying a paper grocery bag with fresh vegetables visible. Bold 'DashDrop' wordmark at top. Headline 'First 10 Deliveries FREE' prominently displayed. Include subtle illustrations of fresh produce (carrots, apples, leafy greens). Modern app-style design with rounded corners and soft shadows. Warm, inviting, and trustworthy feel."

**Settings:**
- kind: `social-card`
- aspectRatio: `og-image` (1200×630)
- stylePreset: `startup`
- brandColors: `["#0AAD05", "#FF7009", "#003D29"]`
- quality: `high`

**Result:**

![DashDrop Promo Card](dashdrop-card.jpg)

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

---

## 5. Web Scraping with Proxy

**Task:** Scrape weather.com through a residential proxy to avoid geo-blocking

**Request:**
```
"Scrape https://weather.com with proxy enabled"
```

**API Call:**
```
GET /scrape/https%3A%2F%2Fweather.com?app_id=XXX&use_proxy=true
```

**Response (truncated):**
```json
{
  "htmlContent": "<!DOCTYPE html><html lang=\"en-US\"><head><meta charset=\"utf-8\"/>...",
  "url": "https://weather.com/",
  "statusCode": 200,
  "contentType": "text/html; charset=utf-8",
  "contentLength": 2830768
}
```

**Use Cases:**
- Scraping sites with geo-restrictions
- Avoiding rate limiting on high-volume requests
- Accessing region-specific content
- Bypassing bot detection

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
