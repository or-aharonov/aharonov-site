# aharonov.co.il

Static landing page for the Aharonov family businesses. Hebrew, right-to-left, single page.

## The businesses

| Business | What they do | Site |
|---|---|---|
| הפקות 9.9 | Event photography and video | [99p.co.il](https://www.99p.co.il/) |
| PIC4YOU | Photo printing on wood, glass and canvas | [pic4you.co.il](https://www.pic4you.co.il/) |
| MagnetCenter | Equipment and supplies for magnet photographers | [magnetcenter.co.il](https://www.magnetcenter.co.il/) |
| TalPress | WordPress development and automation | [talpress.co.il](https://www.talpress.co.il/) |

Each business card has a link to its site and a **WhatsApp** button. There is no separate contact section; WhatsApp is the contact method.

## Structure

```
index.html          the page (inline CSS and JS, no build step)
accessibility.html  accessibility statement (SI 5568 / WCAG 2.2 AA)
assets/             card background illustrations (original SVG line art)
  lens.svg            הפקות 9.9
  magnet-block.svg    PIC4YOU
  printer.svg         MagnetCenter
  code.svg            TalPress
robots.txt          allows all crawlers, points to the sitemap
sitemap.xml         list of public pages
CNAME               custom domain for GitHub Pages
.github/workflows/static.yml   deploys the repo root to GitHub Pages
```

## Editing

- **Add or change a business:** copy an existing `<article class="card ...">` in `index.html`, add an accent colour (`--c-...` and a `.card.<name>` rule) and an illustration in `assets/`, and update the count wording ("ארבעה") in the hero, section subtitle, about text and meta descriptions.
- **WhatsApp buttons:** all use the shared inline icon (`#wa-icon`) and the "WhatsApp" label.
- **Fonts:** Rubik (hero title), Frank Ruhl Libre (headings), Heebo (body), loaded from Google Fonts.
- **Illustrations:** drawn for this project, so there is nothing to license or credit. They are white strokes at low opacity over each card's accent colour.
- After adding a page, add it to `sitemap.xml`.

## Deployment

Hosted on GitHub Pages with a custom domain (`aharonov.co.il`, DNS at JetServer: four A records to GitHub's Pages IPs and a `www` CNAME). Pages is set to the **GitHub Actions** source.

Every push to `main` runs the workflow and deploys in about a minute. Preview locally by opening `index.html` in a browser.

If a deploy fails with "No artifacts named github-pages were found", it is usually a transient GitHub API delay. Start a new run from the Actions tab with **Run workflow**. Do not use "Re-run failed jobs": it uploads a second artifact and fails with "Multiple artifacts".
