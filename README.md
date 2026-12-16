# Orma website (formerly NearDo)

Landing page and Android downloads for Orma (ഓർമ), a to-do list that reminds you when you are near the place where you can do the task.

- Website, at two addresses with the same content:
  - https://orma-app.pages.dev (Cloudflare Pages, project `orma-app`). The old address, https://neardo-app.pages.dev (project `neardo-app`), only sends visitors to the new one.
  - https://freddydaniel.me/orma-site (GitHub Pages, from this repo's `main` branch; updates on every push)
- Downloads: each version's `Orma.apk` is attached (from 0.7.0; earlier versions used `NearDo.apk`, which is still attached as a copy so old links keep working) to a [GitHub Release](../../releases). The site's download buttons always point to the latest release.

## Publishing a new version

1. Build the APK: `npx eas-cli@latest build -p android --profile preview` (in the app repo).
2. Create a release here with the APK named exactly `Orma.apk`, plus a copy named `NearDo.apk` for old links:

   ```bash
   gh release create v0.7.1 Orma.apk NearDo.apk --repo freddy-daniel/orma-site --title "Orma 0.7.1" --notes "What changed"
   ```

## Updating the website

GitHub Pages updates by itself when you push to `main`. Cloudflare Pages doesn't: deploy the site files after pushing.

```bash
mkdir -p /tmp/orma-site && cp index.html logo.svg /tmp/orma-site/
npx wrangler@4 pages deploy /tmp/orma-site --project-name orma-app --branch main
```

Deploy only the site files (not the whole repo) so `.git` and this README stay off the site. Run `npx wrangler@4 login` first if Wrangler says you're not logged in.
