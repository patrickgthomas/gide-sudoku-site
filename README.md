# Inspector Quill’s Sudoku website

The canonical public address is **https://sudoku.gidehub.com/**.

This repo publishes the landing page and marketing trailer player through
GitHub Pages from `main` / root. Its `CNAME` assigns `sudoku.gidehub.com`; the
Cloudflare DNS record points that hostname to `patrickgthomas.github.io`.

## Maintain the page

The authored source is `src/pages/games/sudoku/index.html` in
`patrickgthomas/trustedstranger-site`. Keep the repositories as siblings, then
run these commands from `trustedstranger-site`:

    node build.mjs
    node tools/build-sudoku-site.mjs

The narrow exporter refreshes `index.html`, `CNAME`, `.nojekyll`, `robots.txt`
and `sitemap.xml` here. Do not hand-edit generated files. Commit and publish
this repo after exporting; shared hub navigation changes also require publishing
the source repo. Shared CSS, navigation JavaScript, images and the video use
absolute `https://gidehub.com` URLs. The page's section links remain local.

The old `https://gidehub.com/games/sudoku/` URL forwards to the subdomain with
query/fragment preserved. No App Store download button is shown before the
app's public release.

## Deployment

Initial subdomain export uses website source baseline
`1df440cf6fa3202848ac1594725dcb063ba642fc` with the domain promotion changes.
Pages publishes `main` / root with custom domain `sudoku.gidehub.com`.
Verify the page, HTTPS and trailer before publishing main-hub links or redirects.
The publication record is maintained in `PROJECT_STATUS.md` in the source repo.
