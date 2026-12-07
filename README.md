# 🎬 Streamr — Netflix UI Clone

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

A responsive Netflix-style browsing UI clone built with semantic HTML and Tailwind CSS. Static front-end only — all interactivity (hover states, carousels) is CSS; there is no JavaScript in this project.

**Live demo:** [melodious-dragon-63a3ee.netlify.app](https://melodious-dragon-63a3ee.netlify.app/)

## ✨ Features

- **Hero section** with gradient overlay, title, description, and CTA buttons
- **Content carousels** ("Trending Now", "Popular on Streamr") with horizontal scrolling and hover scale/title-reveal effects
- **Sticky navigation** with avatar and themed branding
- **Responsive layout** using Flexbox and utility classes, mobile through desktop
- **Optimized images**: WebP, ~370 KB total for all artwork

## 🏗️ Project Structure

```
Netflx_Clone_Streamr/
├── index.html        # Entire UI (markup + Tailwind utility classes + design tokens)
├── assets/
│   └── images/       # WebP artwork (hero, avatar, posters)
└── README.md
```

## 🚀 Run It

```bash
git clone https://github.com/AshC2004/Netflx_Clone_Streamr.git
cd Netflx_Clone_Streamr
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` directly in a browser.

## 🎨 Design Tokens

```css
:root {
    --primary-color: #e50914;     /* Netflix red */
    --background-color: #141414;
    --text-primary: #ffffff;
    --text-secondary: #b3b3b3;
    --card-background: #2f2f2f;
}
```

Typography: Plus Jakarta Sans (Google Fonts), weights 400–800.

## 🔮 Possible Next Steps

- Carousel navigation arrows and keyboard support (needs JavaScript)
- Lazy loading for below-the-fold images
- Search and login page mockups

---

**Educational project** — not affiliated with Netflix, Inc.

Built by [AshC2004](https://github.com/AshC2004) · [LinkedIn](https://www.linkedin.com/in/chhabra-ashish-be/)