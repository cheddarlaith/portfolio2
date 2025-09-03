# Cheddarness — Static Site

This is a clean, hand-coded static rebuild of **https://www.cheddarness.com** without Squarespace.
It includes a video hero on the homepage and five subpages: Photos, Music, Videos, About Me, and Contact.

## Structure

```
cheddarness-static/
  index.html
  photos.html
  music.html
  videos.html
  about.html
  contact.html
  css/
    style.css
  js/
    main.js
  assets/
    logo.png           ← replace with your logo (export from Squarespace)
    hero-poster.png    ← replace with your fallback image (Capture.PNG)
    hero.mp4           ← replace with your background video (Background Website_1.mp4)
```

## Replace Assets

1. **Logo:** Save your Squarespace logo as `assets/logo.png`.
2. **Hero fallback:** Save your `Capture.PNG` as `assets/hero-poster.png`.
3. **Hero video:** Save `Background Website_1.mp4` as `assets/hero.mp4`.

> Tip: In your browser, right-click each asset on your Squarespace site and choose **Save Image/Video As…**

## Run Locally

Open `index.html` in your browser. No build step is required.

> If your video doesn’t autoplay locally, some browsers block autoplay on file:// URLs.
> You can run a tiny local server instead:
>
> **Python 3:**
> ```bash
> cd cheddarness-static
> python3 -m http.server 8080
> ```
> Then open http://localhost:8080

## Deploy

- **GitHub Pages:** push this folder to a repo and enable Pages → set the branch to `main` and folder to `/`.
- **Netlify / Vercel:** drag-and-drop the folder in their dashboard, or connect your repo.
- **Your own host:** upload the folder via FTP. Set the site root to this folder.

## Customization

- Edit colors, sizes, and layout via `css/style.css`.
- Mobile navigation is in `js/main.js`. It’s accessible (Escape to close, aria-expanded states).
- Update SEO and social meta in each HTML file’s `<head>`.

## Notes

- We intentionally **removed** Squarespace scripts/config to keep things fast and maintainable.
- This is 100% static. If you later want **easy editing** without touching HTML, we can convert this into:
  - a **static site generator** (11ty / Hugo) with Markdown content, or
  - a **headless CMS** (Sanity / Contentful) feeding this front-end, or
  - a classic **WordPress** theme with the same look.
