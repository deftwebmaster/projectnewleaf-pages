# Project Newleaf

Project Newleaf is an independent recovery initiative by Matt Livingston and John Hyder. This homepage introduces the mission and connects visitors to the Newleaf Recovery Companion App, Newleaf Gather, and Newleaf Library.

## Local preview

From the repository root, start a static server.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local homepage](http://127.0.0.1:8000/). Serve the site from the root of a hostname for the root-relative asset paths to work. The homepage uses system fonts and first-party assets. JavaScript updates the copyright year. The navigation and all project links also work with JavaScript disabled.

## Cloudflare Pages

The [`projectnewleaf-pages` Pages project](https://projectnewleaf-pages.pages.dev/) is connected to the [GitHub repository](https://github.com/deftwebmaster/projectnewleaf-pages). Cloudflare Pages is configured to deploy pushes to `main` to production. The canonical domain is `projectnewleaf.net`.

### Git integration

1. Connect the repository in **Workers & Pages** and select the branch you want to publish.
2. Choose no framework preset. Leave the build command blank and use `.` as the build output directory. Leave the root directory at its default.
3. Deploy and check the generated `pages.dev` URL.

[Cloudflare Pages build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/)

### Direct Upload

For a Direct Upload project, upload a folder or ZIP with the following items at its root. The folder should include `assets/`, `index.html`, `favicon.svg`, `robots.txt`, `sitemap.xml`, and `_headers`.

[Cloudflare Pages Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/)

### Custom domain

In the Pages project's **Custom domains** tab, add `projectnewleaf.net`. Cloudflare must manage the apex domain's nameservers. Wait for the custom domain and TLS certificate to become active. Verify that the HTTPS homepage, `/robots.txt`, `/sitemap.xml`, and `/assets/images/social-card.png` respond successfully on the custom domain.

[Cloudflare Pages custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/)

## Maintenance

- Edit the copy, project destinations, and page metadata in `index.html`. Each project appears in the main project grid and in the footer.
- Edit the design tokens and layout in `assets/css/styles.css`. The SVG illustrations and social card live in `assets/images/`. The sharing card is a 1200 × 630 PNG. Keep `favicon.svg` and `assets/icons/brand.svg` in sync when revising the mark.
- The supplied Newleaf Library destination, `https://newleafbook.com`, had no address record during verification. Check that it resolves and serves the intended Library site before announcing the homepage.
