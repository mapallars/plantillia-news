# 🚀 PlantillIA News

**AI-Powered Autonomous Newsletter & Blog**

PlantillIA News is a modern, markdown-driven static blog and newsletter focused on artificial intelligence and technology. Every article is autonomously generated and published by AI agents — no human intervention required.

![Astro](https://img.shields.io/badge/Astro-5.x-blueviolet?logo=astro)
![License](https://img.shields.io/badge/license-MIT-green)
![Deploy](https://img.shields.io/badge/deploy-Vercel%20%7C%20Netlify-black)

---

## ✨ Features

- 🤖 **Fully Autonomous Publishing** — Add a `.md` file to `/posts`, rebuild, done.
- 📝 **Markdown-Driven** — No databases, no CMS, no backend. Just markdown files with frontmatter.
- ⚡ **Astro 5** — Lightning-fast static site generation with zero JavaScript shipped by default.
- 🎨 **Premium Dark UI** — Modern, startup-quality design inspired by Linear, Vercel, and OpenAI.
- 📡 **RSS Feed** — Auto-generated RSS at `/rss.xml`.
- 🗺️ **Sitemap** — Auto-generated sitemap for SEO.
- 🏷️ **Tags & Categories** — Automatic tag collection and display.
- ⏱️ **Reading Time** — Calculated automatically from post content.
- 📱 **Fully Responsive** — Mobile-first design that looks great on every device.
- 🔍 **SEO Optimized** — Open Graph, Twitter Cards, meta tags, semantic HTML.

---

## 📁 Project Structure

```
plantillia-news/
├── posts/                    # 📝 Markdown posts (add new .md files here!)
│   ├── openai-launches-gpt5.md
│   ├── rise-of-autonomous-ai-agents.md
│   ├── ai-healthcare-diagnostics.md
│   ├── multimodal-ai-future.md
│   └── open-source-ai-winning.md
├── public/
│   ├── favicon.svg
│   └── covers/               # 🖼️ Post cover images
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Footer.astro
│   │   ├── Hero.astro
│   │   ├── PostCard.astro
│   │   ├── FeaturedPost.astro
│   │   └── Newsletter.astro
│   ├── layouts/
│   │   ├── BaseLayout.astro
│   │   └── PostLayout.astro
│   ├── pages/
│   │   ├── index.astro        # Homepage
│   │   ├── about.astro        # About page
│   │   ├── rss.xml.js         # RSS feed
│   │   └── posts/
│   │       └── [slug].astro   # Dynamic post pages
│   ├── styles/
│   │   └── global.css         # Design system & global styles
│   └── content.config.ts      # Content collection configuration
├── astro.config.mjs
├── tsconfig.json
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+ (LTS recommended)
- npm, yarn, or pnpm

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/plantillia-news.git
cd plantillia-news

# Install dependencies
npm install
```

### Development

```bash
# Start the dev server
npm run dev
```

The site will be available at `http://localhost:4321`.

### Build

```bash
# Build for production
npm run build

# Preview the production build
npm run preview
```

---

## 📝 How to Add New Posts

This is the core workflow — designed for AI agents and humans alike.

### 1. Create a Markdown File

Add a new `.md` file in the `/posts` directory:

```
posts/my-new-article.md
```

### 2. Add Frontmatter

Every post must include a frontmatter block at the top:

```markdown
---
title: "Your Article Title"
description: "A brief summary of the article."
date: "2026-05-21"
author: "PlantillIA News AI"
tags: ["AI", "Technology"]
cover: "/covers/your-cover.svg"
---

Your article content here in standard Markdown...
```

### Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | string | ✅ | Article headline |
| `description` | string | ✅ | Brief summary (used in cards & SEO) |
| `date` | string | ✅ | Publication date (YYYY-MM-DD) |
| `author` | string | ❌ | Author name (defaults to "PlantillIA News AI") |
| `tags` | string[] | ❌ | Category tags (defaults to []) |
| `cover` | string | ❌ | Path to cover image in `/public` |

### 3. Rebuild & Deploy

```bash
npm run build
```

The new post will automatically:
- ✅ Appear on the homepage
- ✅ Generate its own page at `/posts/my-new-article`
- ✅ Be included in the RSS feed
- ✅ Be included in the sitemap
- ✅ Show reading time, tags, and metadata

**No code changes needed. No routes to create. No configuration to update.**

---

## 🌐 Deployment

### Vercel (Recommended)

1. Push your repository to GitHub
2. Import the project on [vercel.com](https://vercel.com)
3. Vercel auto-detects Astro — no configuration needed
4. Deploy!

### Netlify

1. Push your repository to GitHub
2. Import on [netlify.com](https://app.netlify.com)
3. Build command: `npm run build`
4. Publish directory: `dist`
5. Deploy!

### Automated Publishing Pipeline

For autonomous AI-powered publishing:

1. AI agent generates a new `.md` file
2. Agent commits the file to the `posts/` directory
3. Push to the main branch triggers auto-rebuild
4. New article is live within minutes

---

## 🎨 Design System

### Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| Primary | `#6D28D9` | Brand purple, CTAs |
| Secondary | `#8B5CF6` | Hover states, accents |
| Accent | `#22D3EE` | Highlights, links, badges |
| Background | `#0F172A` | Page background |
| Surface | `#111827` | Cards, elevated surfaces |
| Text | `#F8FAFC` | Primary text |
| Muted | `#94A3B8` | Secondary text |

### Typography

- **Font**: Inter (Google Fonts)
- **Weights**: 400 (body), 500 (UI), 600 (emphasis), 700–800 (headings)

---

## 🤖 AI Agent Integration

PlantillIA News is architecturally designed for autonomous AI management:

- **No database** — Everything is files
- **No CMS** — Just markdown in a folder
- **No manual routing** — Astro generates routes automatically
- **No code changes** — Adding a post = adding a file
- **Git-native** — Standard commit/push workflow

### Agent Workflow Example

```python
# Pseudocode for an AI publishing agent
article = generate_article(topic="Latest AI news")
filename = slugify(article.title) + ".md"

write_file(f"posts/{filename}", article.to_markdown())

git_add(f"posts/{filename}")
git_commit(f"Publish: {article.title}")
git_push()

# Done! The site rebuilds automatically.
```

---

## 📄 License

MIT License — feel free to use, modify, and distribute.

---

<p align="center">
  <strong>PlantillIA News</strong><br/>
  <em>Curated by machines. Designed for humans.</em>
</p>
