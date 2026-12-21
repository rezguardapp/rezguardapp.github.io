# Rez Guard — official website

Source of the official Rez Guard website, published with GitHub Pages from this repository.

- **Live site:** https://rezguardapp.github.io/
- **Persian version:** https://rezguardapp.github.io/fa/
- **Repository owner:** [rezguardapp](https://github.com/rezguardapp) (Reza Donyavi)
- **Publishing:** GitHub Pages, branch `main`, folder `/` (root), static HTML/CSS/JS — no build step, no GitHub Actions, no server.

## Pages

| URL | File | Notes |
| --- | --- | --- |
| `/` | `index.html` | English (primary language) |
| `/fa/` | `fa/index.html` | Persian, RTL |
| `/404.html` | `404.html` | Not-found page (GitHub Pages serves it automatically) |

## Files

- `index.html`, `fa/index.html` — hand-written, dependency-free pages.
- `css/styles.css` — the only stylesheet.
- `js/main.js` — mobile menu and header state (small progressive enhancement).
- `assets/logo.webp`, `assets/favicon*`, `assets/icon-*.png`, `assets/apple-touch-icon.png` — derived from the official Rez Guard emblem in the `rez-guard-releases` repo.
- `assets/og-image.jpg` — 1200×630 Open Graph / Twitter image.
- `assets/screenshots/` — optimized WebP copies of official screenshots from `rez-guard-releases` (`docs/screenshots/`).
- `robots.txt`, `sitemap.xml`, `site.webmanifest`, `.nojekyll`.

No executable, installer, token, key or password is stored in this repository. The website only links to the official release files on `rezguardapp/rez-guard-releases`.

## Releasing a new version on the website

All content is static. When a new version (for example 2.20) is published in `rezguardapp/rez-guard-releases`:

1. Search both `index.html` and `fa/index.html` for the current version string (`2.19` / `۲.۱۹`) and replace:
   - download URLs containing `/releases/download/v2.19/` and the file names `REZ-GUARD-2.19-...`;
   - version badge, section titles, facts strip, spec card, footer version line;
   - SHA-256 hashes, file sizes and the public key fingerprint (only if they changed);
   - the “New in 2.19” block and FAQ answers that mention the release.
2. Update the visible release date and `datePublished` / `dateModified` in the JSON-LD blocks.
3. Update `lastmod` in `sitemap.xml`.
4. Refresh screenshots if the UI changed (optimize to WebP, keep the same file names or update the `src`/`alt` text).
5. Commit and push to `main`; GitHub Pages redeploys automatically (usually under a minute).

Verify after deploying:

```powershell
# Pages status (HTTP 200 expected)
curl.exe -sI https://rezguardapp.github.io/

# Both installers must resolve to HTTP 200
curl.exe -sIL https://rezguardapp.github.io/ | Select-String "HTTP/"
curl.exe -sIL "https://github.com/rezguardapp/rez-guard-releases/releases/download/v2.19/REZ-GUARD-2.19-x64-setup.exe" | Select-String "HTTP/"
curl.exe -sIL "https://github.com/rezguardapp/rez-guard-releases/releases/download/v2.19/REZ-GUARD-2.19-x64-portable.exe" | Select-String "HTTP/"
```

## SEO setup (summary)

- Canonical URLs: `https://rezguardapp.github.io/` and `https://rezguardapp.github.io/fa/`.
- `hreflang`: `en`, `fa`, `x-default` in both pages, `sitemap.xml`, and HTTP `Link` headers are not needed because the HTML covers it.
- Structured data: `SoftwareApplication` + `WebSite` + `FAQPage` (JSON-LD). No invented ratings, reviews or download counts.
- Primary keyword: **NPV for Windows**. Supporting: NPV Windows, NPVT for Windows, NPVS for Windows, NPV Configuration Manager, Rez Guard Download, Rez Guard Latest Version.
- `robots.txt` allows everything and points to the sitemap.
- After major content changes, request indexing in Google Search Console for `/` and `/fa/`.

## Google Search Console

Search Console is not connected by code in this repository. To connect it:

1. Open <https://search.google.com/search-console> while signed in as `rezguardapp`.
2. Add a **URL prefix** property: `https://rezguardapp.github.io/`.
3. Verify ownership with either method:
   - **HTML file:** download the verification file Google gives you, commit it to this repository root, push, wait for Pages, then click Verify; or
   - **HTML tag:** add the `<meta name="google-site-verification" ...>` tag Google gives you to the `<head>` of `index.html` (and `fa/index.html`), push, then click Verify.
4. Submit `https://rezguardapp.github.io/sitemap.xml` under Sitemaps.
5. Use **URL Inspection → Request indexing** for `https://rezguardapp.github.io/` and `https://rezguardapp.github.io/fa/`.

## License and content

Rez Guard is proprietary freeware, not open source. The site content and brand assets belong to Reza Donyavi. The EULA v1.1 and third-party notices are linked from the footer and live in the official release assets of `rez-guard-releases`.
