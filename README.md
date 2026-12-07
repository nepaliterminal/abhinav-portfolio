# Abhinav’s portfolio

A one-page static portfolio featuring Lernvane and Pocket Spin. No JavaScript, dependencies, tracking, account system, or build step.

## Run locally

```sh
python3 -m http.server 4175 --bind 127.0.0.1 --directory public
```

## Deploy a preview

Use Vercel’s **Other** framework preset, no install or build command, and `public` as the output directory. Deploy the PR branch as **Preview**, not Production. The configuration and page both prevent indexing while this is a preview. Keep crawling allowed in `robots.txt` so search engines can read those `noindex` directives; a crawl block can leave a discovered URL listed in results.

For the connected Vercel MCP API, explicitly use `target: "staging"` for previews: omitting `target` unexpectedly selected Production for the first upload, despite the tool’s documented preview default. The corrected preview uses the explicit staging target. Production routes were replaced with a 404-only placeholder, so no production domain serves the portfolio. Do not promote the portfolio without approval.

## Content

- Lernvane’s CTA opens https://lernvane.krynolux.work/demo.
- Screenshots come from signed-out live demos and contain only synthetic data. See `SCREENSHOTS.md` for provenance.
- Pocket Spin links to its public, silent preview. No Spotify login is required and no audio plays in that preview.
- The optional Local Shop Sites project is omitted; no fictional work is represented as client work.
- The “What I did” wording is included for preview review and still needs Abhinav’s confirmation before any production publication.
- This repository is separate from Lernvane and does not modify the existing `portfolio` repository or Vercel project.

All browser assets live in `public/`. Keep captures optimized and self-hosted. Before production publication, confirm the role wording and intentionally remove both preview indexing controls if indexing is wanted.
