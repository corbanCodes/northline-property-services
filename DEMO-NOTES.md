# Demo notes — read before the client call

## Demo wiring (all clearly disclosed on-site)

- **Demo banner** on every page links to 60minutesites.com and pricing.html;
  footer repeats the attribution. Every page is `noindex` + `robots.txt` blocks
  crawlers, so this demo can never compete with Dylan's live site in search.
- **Forms** post to the 60MS Formspree test form (`xojeqvng`), auto-redirect to
  `/thank-you.html`, honeypot included. A visible note under each form says
  submissions go to 60minutesites.com for testing.
- **Chat widget** is bundled (`assets/js/chatwidget.js`) and currently runs in
  **offline mode**: it renders, chats, and captures name/phone → posts to the
  same Formspree test form with a transcript. To flip on **live AI mode**:
  1. Deploy the backend (60minutesites-backend) with `OPENAI_API_KEY` set on Railway.
  2. HQ → **Chat** → create a widget for "Northline Property Service", set phone
     `(616) 302-5267`, email, accent `#2A572A`, cap 50/month.
  3. In the site's chat script tag set `data-chat="<slug from HQ>"` and
     `data-host="https://<your-backend-host>"` (one attribute each, every page —
     or set them in `generator/build.py` chrome and rebuild).
  Toggling the widget off in HQ hides it on the site with no site changes.
- **Videos are hotlinked** from Dylan's current ImageKit CDN (his 12 real videos:
  10 customer testimonials + 2 promos). Local copies + the full URL list for the
  Cloudflare Stream upload are in `../northline-assets/videos/` and
  `../northline-assets/videos-list.md`. After uploading to Stream, swap the URLs
  in `generator/build.py` (VIDEOS / PROMO_LONG / PROMO_SHORT) and rebuild.

## Deliberate content fixes (vs. the live site)

1. **"Elmhurst, Illinois" template leftovers removed** — the live site says
   "Proudly serving Elmhurst, Illinois", "your Elmhurst home", and the About
   title says Elmhurst, IL. All Michigan-ized here. ⚠️ One customer review
   (Connor B.) also says "the Elmhurst area" — changed to "the Grand Rapids
   area" in this demo. **Confirm with Dylan that this review is legit before
   the real launch** (it has a Google review ID, but the wording is suspicious).
2. **Review count** — demo matches the live site's "50+ five-star reviews"
   claim (per Corban). Heads-up: the site platform holds 29 written reviews
   (20 Google-imported + 9 manual) plus 9 on Facebook and 10 videos — worth
   confirming the 50+ math with Dylan sometime before launch.
3. **Positioning** — headlines lead with fencing + junk removal instead of
   "Property Management Services" (SEO term that confuses buyers); the phrase
   still appears in body copy, nothing rewritten.
4. **Customer street addresses removed** — the live site's project map data
   exposes exact customer addresses; demo shows town names only.
5. **"North Line  Property Services" double-space** (in every live title) fixed.
6. Service-area hero photos are their real photos but are **not town-matched**
   (the originals aren't either — they're generic).
7. Two projects carry Elmhurst, IL addresses on the live site (timber-frame,
   wood-post-repair) — kept, with no town tag. **Ask Dylan where they were.**

## Things to collect from Dylan (each one unlocks a trust upgrade)

- License number / insurance statement (site claims "Licensed & Insured LLC" —
  print the specifics; every serious competitor does).
- Any workmanship warranty (even 1 year) — cheapest trust upgrade available.
- Google Business Profile link (his current site's "Find us here too" buttons
  literally link to plain google.com — the review badge here links to /reviews).
- Real Instagram (footer points at `dynasty_woodshop`) and NextDoor is still
  "Dylan's Waste Removal" — rebrand or drop.
- A booking link (Calendly etc.) if he wants "Book" to be a real fourth channel.
- Whether to publish an address/hours (nothing published today).
- A branded email (dylanswoodworks@yahoo.com works but looks off-brand).
