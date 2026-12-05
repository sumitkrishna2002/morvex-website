# MORVEX Technologies Private Limited
Intelligence meets innovation

## Run locally (Windows PowerShell)
Install Node.js 22.12+ (22 LTS recommended), then open this folder in VS Code.

```powershell
npm install
npm start
```
Open http://localhost:4200. Production build: `npm run build`. Output: `dist/morvex-website/browser`.

## Configuration
Edit `src/app/content.ts` to set verified company information and API base URL. The original logo is in `public/assets/branding/logo.jpeg`. No backend is included; forms validate locally and explicitly report that no data is sent until a backend is configured. Portfolio entries are illustrative. Technology and industry claims need approval. Legal pages are drafts, not publishable policies.

## Scope and verification
Angular 20.3 is the selected baseline, not a claim that it is the latest version. This is a client-rendered first release. SSR/prerender, sitemap, automated tests, full SEO metadata, backend, admin panel, and production security validation are future work. npm registry DNS was unavailable in the creation environment, so dependencies could not be installed and compilation/browser tests could not be executed. Run the build and checklist before deployment.

See `docs/architecture.md` and `docs/deployment.md`.
