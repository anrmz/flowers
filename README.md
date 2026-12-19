# Flowers for Someone

A charming, animated web experience for gifting flowers to someone you love.

Pure HTML, CSS & JavaScript — no frameworks, no build step.

## 🌟 Quick Summary

Open the page, click the button, and watch a beautiful CSS-animated bouquet bloom while "I LOVE U" types itself out letter by letter. No backend, no dependencies, no build tools — just open and enjoy.

## 📋 What is this?

**Flowers for Someone** is a tiny, self-contained website you can send to someone special. It opens on a quiet, starry night scene with a single glowing button. One click reveals a bouquet built entirely from CSS — petals, stems, leaves and lights — while a message types itself out letter by letter.

> **No tracking, no cookies, no personal data. Completely private.**

## ✨ Features

- 🌙 Starry night background atmosphere
- 🌺 Pure CSS flower animation (no Canvas, no SVG sprites, just CSS `@keyframes`)
- 💬 Message types out character by character
- 💖 "I LOVE U" text effect
- 📱 Fully responsive — works on mobile and desktop
- 🚀 No build step, no installation — just open HTML files
- 🔒 Private — no analytics, no tracking, no external requests

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" width="32"> | Semantic markup and structure |
| <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" width="32"> | All animation, gradients, and the flower itself |
| <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" width="32"> | Title animation and typing effect |

## 🚀 How to Use

1. **Clone or download** this repository
2. **Open `index.html`** in any modern browser
3. **Click "Open"** and watch the magic happen!

> **Pro tip:** For local development, you can use any static server:
> ```bash
> npx serve .
> # or: python3 -m http.server 8000
> ```
> Then visit `http://localhost:8000` and click **Open**.

## 🌐 Deploy to Vercel (Free)

Want to share it with someone via a public link for free? It's easy:

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"** → **"Import Git Repository"**
3. Select this repository
4. Vercel will automatically detect it's a static HTML site
5. Click **Deploy**

Your site will be available at a `.vercel.app` link, absolutely free, forever.

## 📁 Project Structure

```
flowers-for-someone/
├── index.html            # Landing page ("I Have Something")
├── flower.html           # The animated bouquet + "I LOVE U"
├── css/
│   ├── index.css         # Landing page styles
│   └── style.css         # Flower animation styles
├── scss/
│   └── style.scss        # Source for style.css
├── js/
│   ├── index.js          # Staggered title animation
│   └── main.js           # Typing effect for the message
├── images/
│   └── gift.png          # Favicon
└── docs/                 # README screenshots
```

## 🎨 Customize It

Want to make it your own? A few one-line tweaks:

| What | Where | Change |
| :--- | :--- | :--- |
| The message | `js/main.js` | `('I LOVE U')` → your own text |
| The intro line | `js/index.js` | `I Have Something` → your own text |
| Typing speed | `js/main.js` | the `setTimeout(..., 300)` delay |
| Colors | `scss/style.scss` | recompile to `css/style.css` |

## 📄 License

Released under the **MIT License** — free to use, modify, and share for personal or commercial projects.

This project is maintained with ❤️ for the web community.

---

<div align="center">

Made by **Anouar Mezgualli**

</div>

*An open, accessible project for everyone. No donations requested or required. Just enjoy the flowers!*