# NearDo website

Landing page and Android downloads for NearDo, a to-do list that reminds you when you are near the place where you can do the task.

- Website, at two addresses with the same content:
  - https://neardo-app.pages.dev (Cloudflare Pages, project `neardo-app`)
  - https://freddydaniel.me/neardo-site (GitHub Pages, from this repo's `main` branch; updates on every push)
- Downloads: each version's `NearDo.apk` is attached to a [GitHub Release](../../releases). The site's download buttons always point to the latest release.

## Publishing a new version

1. Build the APK: `npx eas-cli@latest build -p android --profile preview` (in the app repo).
2. Create a release here with the APK named exactly `NearDo.apk`:

   ```bash
   gh release create v0.1.1 NearDo.apk --repo freddy-daniel/neardo-site --title "NearDo 0.1.1" --notes "What changed"
   ```

## Updating the website

GitHub Pages updates by itself when you push to `main`. Cloudflare Pages doesn't: deploy the site files after pushing.

```bash
mkdir -p /tmp/neardo-site && cp index.html logo.svg /tmp/neardo-site/
npx wrangler@4 pages deploy /tmp/neardo-site --project-name neardo-app --branch main
```

Deploy only the site files (not the whole repo) so `.git` and this README stay off the site. Run `npx wrangler@4 login` first if Wrangler says you're not logged in.
