# North Line Property Services — demo site

Full-site demo rebuild of [northlinepropertyservice.com](https://northlinepropertyservice.com/)
by [60 Minute Sites](https://60minutesites.com). Static HTML/CSS/JS — host anywhere
(Netlify, GitHub Pages, any static host).

**46 pages**: home · about · contact · reviews · gallery · projects (+10 case studies)
· 5 service pages · 22 city service-area pages · sitemap · thank-you · 404.
Every page of the original site is preserved.

## Preview locally

```bash
python3 -m http.server 8477
```

then open http://localhost:8477

## How it was built

Generated from a complete scrape of the live site (copy, reviews, photos, videos)
by `../northline-assets/generator/build.py`. To regenerate all pages:

```bash
python3 "../northline-assets/generator/build.py"
```

Hand-edits to `assets/css/main.css`, `assets/js/main.js`, and `assets/js/chatwidget.js`
survive a rebuild; page HTML is overwritten.

**Read `DEMO-NOTES.md` for demo wiring (forms, chat, videos) and the list of
deliberate content fixes.**
