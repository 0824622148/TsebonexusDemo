# Tsebo Nexus website

Static single-page site for **https://tsebo-nexus.co.za** (GitHub Pages, DNS at GoDaddy; moved there
8 Oct 2026 from tsebonexus.co.za, which is on a Plesk host we don't control). The contact email is still
`thabo.lebina@tsebonexus.co.za`. `site/` is the whole
deployable: a Claude Design static export (`index.html` + `support.js`/`image-slot.js` runtime), optimised
images in `uploads/`, partner logos in `assets/`, favicon set, `manifest.json` and an IIS `web.config`.

The previous React/Vite site was retired at go-live; it is in git history up to commit `884df4c`.

## Working on the site

```sh
npm install
npm run serve          # http://localhost:3000 — static preview of ./site
```

Edit `site/index.html` directly. The site is positioned as a technology partner (Start · Optimise · Integrate), with
security built into every stage. The home page runs: hero → What we do (the three pathways) → Our approach → Security,
built in (with the partner strip) → Industries → Insights → final CTA. The main call to action site-wide, including the nav
button, is "Find your business stage" (`./solutions/find-your-stage/`). The Cyber Risk Assessment (`./assessment/`) is
linked from the security section, the final CTA, the security cards on the pathway pages and the security articles.
Contact details (`tel:` / `mailto:`) are in the line under the CTA and in the footer.

The partner strip ("Trusted technology partners") currently has the four security vendors. Add new partners' logos to
`site/assets/` and add a `.tn-partner` block for each.

## Cyber Risk Assessment

`site/assessment/index.html` is a self-contained page (plain HTML, styles from `insights/article.css` plus a
page `<style>` block, inline vanilla JS). There are 10 questions from `Cyber Readiness Questions.docx`.
Each radio's `data-points` holds its score (0–10), and each `<fieldset>`'s `data-area`/`data-advice` feed the
"top 3 improvement areas". The score bands (High Risk 0–39, Developing 40–59, Moderate 60–79, Strong 80–100) and
their recommended services are in the `BANDS` array in the script.

Visitors give their contact details before seeing their score. The submission is emailed via
[Web3Forms](https://web3forms.com): set `WEB3FORMS_KEY` at the top of the script (and the hidden
`access_key` input, used when JS is off) to a key created with **thabo.lebina@tsebonexus.co.za**. Leads go to
whichever address created the key. Results still show if sending fails, and the visitor is then pointed to
the WhatsApp consultation button, which is prefilled with their score.

Keep `site/.image-slots.state.json` (`{}`) — the image runtime fetches it on boot and logs a 404 if
it is missing.

## Technology Solutions (Start · Optimise · Integrate)

Rebuilt in the site's branding from the client's Lovable concept (grow-stage-tech-compass.lovable.app). Plain HTML pages
styled by `insights/article.css` + `solutions/solutions.css`:

- `site/solutions/`: landing page (pathways, stage-finder teaser, "we grow with you")
- `site/solutions/start/`, `optimise/`, `integrate/`: one page per pathway (signs, solutions, outcomes, next stage)
- `site/solutions/find-your-stage/`: 3-question stage finder. Yes = 2, Somewhat = 1, No = 0; the highest score wins
  and ties go to the earlier stage. The stage data for the results screen is the `STAGES` object in the page script.
  If you change a pathway's solutions, update them there too.
- `site/contact/`: consultation form. It's emailed through Web3Forms with the same key as the assessment, and
  `?stage=start|optimise|integrate` preselects the stage.

The stage colours are three steps of the brand teal (`.stage-start` / `.stage-optimise` / `.stage-integrate` in
`solutions.css`). Images reuse the existing `uploads/` photos (advisory-conversation, working-on-laptop, team-meeting-standing, upward-architecture). The home page has a `#solutions` section,
and every nav/footer has a "Solutions" link. "Contact" now goes to `/contact/`.

## Privacy notice

`site/privacy/index.html` is the client's POPIA privacy notice (supplied as `privacy-notice.doc`, an HTML file,
generated with popiacheck.co.za). The wording is theirs; edit it in place and change the "Last updated" date. Every
footer links to it ("Privacy notice" next to the copyright line), and so do the consent checkboxes on the contact
form and the Cyber Risk Assessment.

## Insights articles

Articles live at `site/insights/<slug>/index.html` with a listing at `site/insights/index.html`; all share
`site/insights/article.css` and are plain HTML (no `support.js` runtime). Each page carries its own
title/description/canonical/OG tags, Article JSON-LD, numbered `[n]` citations that link to a References
list, a "How Tsebo Nexus helps" callout and the free-review CTA. Every statistic must trace to a URL in that
article's References list.

To add an article: copy an existing folder, use the card image from `site/uploads/`, add the card to
`site/insights/index.html` and to the `#insights` section of `site/index.html`, and add the URL to
`site/sitemap.xml`.

## Deploying

### Live (GitHub Pages → https://tsebo-nexus.co.za)

```sh
npm run deploy         # publishes ./site to the gh-pages branch of 0824622148/TsebonexusDemo
```

The script adds `CNAME` (tsebo-nexus.co.za) and `.nojekyll`, and includes dotfiles so
`.image-slots.state.json` is published. GoDaddy DNS: four `A @` records → `185.199.108.153`,
`185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `CNAME www` → `0824622148.github.io`.
HTTPS is GitHub's certificate ("Enforce HTTPS" in repo Settings → Pages). `web.config` is ignored on Pages.

### Legacy: Plesk / IIS at hostserv.co.za (old tsebonexus.co.za)

Credentials go in `.env` (git-ignored) — copy `.env.example`. The FTP account is chrooted straight
into the tsebonexus.co.za web root, so `FTP_REMOTE_DIR=/`.

```sh
npm run deploy:live:list           # connect and print the remote tree (read-only)
npm run deploy:live -- --dry-run   # list what would be uploaded, no connection
npm run deploy:live                # remove old site files (keeps Plesk's .user.ini + App_Data), upload ./site
```

Each deploy writes a listing of the previous remote contents to `scratch/` (git-ignored).

`site/web.config` is the Plesk-generated file (custom error pages, ASP.NET temp dir) with the static-site
settings added at the top: default document, `.json`/`.svg` MIME types, 7-day asset cache
(10 minutes for `index.html`), `nosniff` and `Referrer-Policy` headers. If Plesk regenerates
`web.config` on the server, re-merge rather than overwrite.

## Hosting notes

- **SSL**: at go-live the domain was serving Plesk's default self-signed certificate (expired 2020).
  Install a free Let's Encrypt certificate in Plesk (Websites & Domains → tsebonexus.co.za →
  SSL/TLS Certificates), covering `www` as well, then enable the HTTP→HTTPS redirect + HSTS.
- HTTP already 301s to HTTPS at the Plesk level; no rewrite rule is needed in `web.config`.
