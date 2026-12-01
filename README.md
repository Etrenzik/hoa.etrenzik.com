# hoa.etrenzik.com

Etrenzik Community Lighting: a single-page site comparing a 10-year LED street lighting lease with a Georgia Power lighting agreement, for HOAs, schools and governments.

- `index.html` is the whole site (no build step, no dependencies).
- The cost model lives in the `<script>` block at the bottom of `index.html`. Per-light cost items are in `ITEMS`; lease, energy and upkeep assumptions are the constants just below it; Georgia Power comparison prices are in `GP`.
- Sources for every Georgia Power figure are listed in the Sources tab.

## Custom domain

Hosted on GitHub Pages. To serve it at `hoa.etrenzik.com`, add a DNS record `CNAME hoa -> etrenzik.github.io` (DNS only, not proxied, until the certificate is issued), then set the custom domain in the repository's Pages settings.
