# ClearPool and Garden Services

Website for [clearpool.es](https://clearpool.es): pool and garden maintenance in Jávea, Moraira and Teulada (Marina Alta, Spain).

It is a static site (HTML, CSS and JavaScript, with no dependencies and no build step), hosted on GitHub Pages. The site content is in Spanish.

## Structure

| Path | Contents |
|---|---|
| `index.html` | Home page: hero, services, about us, service area and contact form |
| `*-javea/index.html` | One landing page per service (pools, gardens, palm tree pruning, plot clearing, residential communities and second homes) |
| `styles.css` | All styles, shared by every page |
| `script.js` | Scroll animations and sending the contact form via WhatsApp |
| `fonts/` | Self-hosted Bricolage Grotesque (headings) and Instrument Sans (text), with their OFL licences |
| `sitemap.xml`, `robots.txt` | For search engines |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `og-image.jpg` | Icons and the social sharing image |

`fondo.avif`, `fondo2.jpg` and `fondo3.jpg`–`fondo5.jpg` are unused original photos; they are kept in the repo but not published.

## Run the site locally

From the repo folder:

```bash
python3 -m http.server 8000
```

then open <http://localhost:8000>. You need a server (rather than opening the file directly) because the landing pages use paths that start with `/`.

## Publishing changes

Everything merged into `main` is published automatically by the `.github/workflows/deploy.yml` workflow. It copies the site into `_site`, leaving out the unused photos and the repo's internal files, and uploads it to GitHub Pages.

In **Settings → Pages**, the **Source** must be **GitHub Actions**. If it is set to "Deploy from a branch", GitHub also publishes the whole repo.

### When you change `styles.css` or `script.js`

Bump the version number in the link on **all 7 pages** (for example, `styles.css?v=23` → `styles.css?v=24`). Otherwise browsers may keep showing the old cached version.

## Adding a new service

1. Copy a landing page folder (for example, `poda-palmeras-javea/`) under the new name and update its content, `<title>`, description and the `canonical` and `og:url` URLs.
2. Add its card to the services section of `index.html`.
3. Add its link to the "Servicios en detalle" list in the footer of **every** page.
4. Add its card to the "Otros servicios en Jávea" block on the other landing pages.
5. Add its URL to `sitemap.xml`.

## Design system

The tokens live at the top of `styles.css`:

- **Colour (3):** `--blanco` #ffffff (background), `--tinta` #0e2a47 (text), `--azul` #1e56a0 (accent). Lines, alternate backgrounds and secondary text are mixes of these three.
- **Type scale:** perfect fourth (×1.333) on 17 px: 13 · 15 · 17 · 23 · 30 · 40 · 54 · 72 · 127 px (`--fs-xs` … `--fs-4xl`); the larger steps are fluid with `clamp()`.
- **Spacing:** 4 px base: 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128 px (`--s-1` … `--s-10`).
- Facts the business has not provided yet are marked with `<span class="pendiente">Pendiente</span>`.
