# ytplaylistsorter.com

> 🎵 Official website for **YT Playlist Sorter** — the smart YouTube Music playlist organizer.

This repository contains the static marketing site, legal pages, and `app-ads.txt` for [ytplaylistsorter.com](https://ytplaylistsorter.com).

---

## What's inside

```
├── index.html              Landing page
├── privacy.html            Privacy Policy
├── terms.html              Terms of Use
├── data-deletion.html      Data Deletion instructions
├── 404.html                Custom 404 page
├── styles.css              Design system (editorial dark theme)
├── favicon.svg             Site icon
├── app-ads.txt             AdMob publisher verification
├── robots.txt              Search engine directives
└── sitemap.xml             SEO sitemap
```

## Tech

- **Pure static HTML / CSS** — no framework, no build step
- **Cloudflare Pages** hosting with auto-deploy on push to `main`
- **Custom domain** with automatic HTTPS
- **Font stack**: [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) (display) + [Switzer](https://www.fontshare.com/fonts/switzer) (body)
- **Performance**: ~25 KB total, single CSS file, no JavaScript dependencies

## Deployment

Every push to `main` triggers an automatic Cloudflare Pages deploy. Build settings:

| Setting | Value |
|---|---|
| Framework preset | None |
| Build command | _(none — static)_ |
| Build output directory | `/` |
| Root directory | `/` |

## Local preview

```bash
# Any static server works
python3 -m http.server 8080
# or
npx serve
```

Then open <http://localhost:8080>.

## About the app

YT Playlist Sorter is a mobile app for iOS and Android that helps users organize their YouTube Music playlists — sort, reorder, search, and rediscover. Built with Flutter.

- **Free** with rewarded ads
- **Premium** subscription for ad-free access

## Contact

📧 [omeryasirbagmanci@gmail.com](mailto:omeryasirbagmanci@gmail.com)
🌐 [github.com/OyasPrime](https://github.com/OyasPrime)

## License

[MIT](LICENSE) — for the website code. App-ads.txt and brand assets are property-specific.

---

<sub>Not affiliated with YouTube, YouTube Music, Google LLC, Apple Inc., or any of their subsidiaries.</sub>
