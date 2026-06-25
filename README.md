# 🏔 Canyon — Tech News Portal

A lightweight single-page tech news aggregator powered by the **Hacker News Firebase API** (no API key required).

## Features

- **4 smart tabs** — AI & LLMs · System Design · Frameworks & Tools · Tech Trends
- **Keyword-based filtering** from live HN top stories
- **Skeleton loading** cards while fetching
- **Read Insights modal** with image, meta, and direct article link
- **Per-tab caching** — switching tabs doesn't re-fetch
- **Refresh button** — clears cache and reloads
- **Zero backend** — 100% static, works on GitHub Pages

## Deploy to GitHub Pages

```bash
# From the canyon/ folder
git init
git add .
git commit -m "Launch Canyon"
git remote add origin https://github.com/YOUR_USER/canyon.git
git push -u origin main
# Enable Pages → Settings → Pages → Deploy from main branch
```

## API

Uses the free [Hacker News Firebase API](https://hacker-news.firebaseio.com/v0/) — no registration, no key, no rate limits.

## Tech Stack

- HTML5 · Tailwind CSS (CDN) · Vanilla JavaScript
- Hacker News API (CORS-friendly)
- Google Favicons API (source domain icons)
- Unsplash (category background images)
