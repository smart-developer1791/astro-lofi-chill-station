<div align="center">

# 🌙 Lofi Chill Station

**A relaxing anime-themed lofi hip-hop station with procedural falling snow.**

[![Astro](https://img.shields.io/badge/Astro-6.1.2-FF5D01?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.2.2-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Sitemap](https://img.shields.io/badge/SEO-Sitemap_Ready-67E8F9?style=for-the-badge)](https://docs.astro.build/en/guides/integrations-guide/sitemap/)
[![Netlify](https://img.shields.io/badge/Netlify-Deploy-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://netlify.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

<br/>

*Immerse yourself in a cozy, relaxing atmosphere designed for studying, coding, or just taking a break. Featuring a custom procedural snow animation on a canvas backdrop and royalty-free lofi beats to help you focus.*

</div>

---

## ✨ Highlights

- **Procedural Canvas Animation:** Custom vanilla JavaScript implementation of soft falling snow that reacts to window resizing, creating a calming visual without heavy libraries.
- **Royalty-Free Audio Player:** Integrated chill lofi beats player, perfectly synchronized with the aesthetic to maintain focus and relaxation.
- **Anime Aesthetic:** Dark mode lofi color palette utilizing Tailwind CSS v4, setting a moody, cozy evening vibe.

---

## 🧭 Pages

- `/` - Main landing page with the lofi station and canvas background
- `/robots.txt` - Crawler rules generated dynamically
- `/sitemap-index.xml` - Auto-generated sitemap

---

## 🛠️ Tech Stack

| Layer | Technology |
|------|------------|
| Framework | Astro |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| SEO | `@astrojs/sitemap`, canonical metadata, robots.txt |
| Hosting | Static deployment ready (Netlify optimized) |

---

## 🚀 Local Development

### 📦 Install

```bash
npm install
```

### ▶️ Run dev server

```bash
npm run dev
```

### 🏗️ Build

```bash
npm run build
```

---

## 📁 Project Structure

```text
astro-lofi-chill-station/
├── public/
│   ├── favicon.svg
│   └── og.svg
├── src/
│   ├── components/
│   │   ├── AudioPlayer.astro
│   │   └── SnowCanvas.astro
│   ├── config/
│   │   └── site.ts
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   └── robots.txt.ts
│   └── styles/
│       └── global.css
├── .gitignore
├── astro.config.mjs
├── LICENSE
├── netlify.toml
├── package-lock.json
├── package.json
├── README.md
└── tsconfig.json
```

---

## 🌐 Deployment

### 🌐 Netlify (Recommended)

1. Push your code to GitHub
2. Connect repository to Netlify
3. Build settings are auto-configured via `netlify.toml`
4. Deploy

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)

---

## 📄 License

MIT License. See `LICENSE`.
