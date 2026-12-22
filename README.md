# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.

## Deployment (Cloudflare Pages)

Pushes to `main` deploy automatically to Cloudflare Pages via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) using `wrangler.toml` (`pages_build_output_dir = "./dist"`).

- **CDN caching & security headers:** [`public/_headers`](public/_headers) caches hashed `/assets/*` bundles immutably (`max-age=31536000, immutable`), revalidates HTML entrypoints (`max-age=0, must-revalidate`), and sets baseline security headers.
- **Redirects & SPA fallback:** [`public/_redirects`](public/_redirects) rewrites `/standalone` and `/p/*` to `/standalone.html` (`200`) and falls back unknown paths to `/index.html` (`200`).
- **Build command:** `npm run build` (outputs to `dist/`).

### Required one-time setup (Cloudflare & GitHub)

1. Ensure GitHub Actions secrets are set in the repository: `CLOUDFLARE_API_TOKEN` (Pages Edit permission) and `CLOUDFLARE_ACCOUNT_ID`.
2. In Cloudflare Pages (`webpet` project) → **Custom domains**, attach `webpet.dev` (and optionally `pets.webpet.dev`) with HTTPS/TLS enabled (Universal SSL).
3. If using `www.webpet.dev`, configure a `301` redirect to `https://webpet.dev` via Cloudflare Redirect Rules (host-based redirects are not supported in `_redirects`).

