# Delvyen Media — Landing Page

https://delvyenmedia.netlify.app/

A single-page marketing site for **Delvyen Media**, a Delhi-based influencer marketing agency connecting brands with creators for pan-India campaigns.

## Overview

This is a static, dependency-free landing page built with plain HTML, CSS, and vanilla JavaScript — no build step or framework required. Just open `index.html` in a browser or deploy it as-is.

## Features

- **Responsive single-page layout** with a fixed nav bar and slide-out mobile menu
- **Sections:** Hero, Services (full-funnel influencer marketing), Process, Industries & Creator Niches, Results/Stats, Creator recruitment band, Contact
- **Scroll-reveal animations** via `IntersectionObserver`
- **Animated stat counters** that count up when scrolled into view
- **Contact form → WhatsApp integration**: form submissions are packaged into a pre-filled message and opened directly in WhatsApp (no backend needed)
- **Custom styling** using Google Fonts (`Bebas Neue`, `DM Sans`, `Space Mono`) and a dark, red-accented visual theme defined via CSS custom properties

## Tech Stack

- HTML5
- CSS3 (custom properties / CSS variables, no framework)
- Vanilla JavaScript (no dependencies)
- [Google Fonts](https://fonts.google.com/)

## Getting Started

No installation needed.

```bash
# Clone the repo
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Open directly in a browser
open index.html   # macOS
# or just double-click index.html
```

For local development with live reload, you can optionally serve it with any static server, e.g.:

```bash
npx serve .
```

## Configuration

- **WhatsApp number:** update the number in the form submit handler in the `<script>` section at the bottom of `index.html`:
  ```js
  window.open('https://wa.me/918303947115?text=' + txt, '_blank');
  ```
- **Logo:** the script replaces any `img[src="LOGO_PLACEHOLDER"]` with a logo source — update the `LOGO` variable to point to your actual logo asset.
- **Colors/branding:** adjust the CSS custom properties in `:root` at the top of the `<style>` block (`--black`, `--red`, `--white`, etc.) to re-theme the site.

## Deployment

Since this is a static file, it can be deployed on any static hosting provider, e.g.:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

For GitHub Pages: push to your repo, then enable Pages in **Settings → Pages** and point it at the branch/root containing `index.html`.

## License

Add a license of your choice (e.g., MIT) if you plan to open-source this project.
