# Deployment and verification
Run npm install and npm run build. Serve dist/morvex-website/browser using HTTPS. For Nginx use `try_files $uri $uri/ /index.html;` in the location / block. Configure API routing separately. Do not publish before legal and company information approval.

Manual checks: navigate every page; test 360, 768, 1440px widths; test mobile menu, keyboard focus, portfolio filters, invalid email, quote back/next, consent and preview submission. Configure a test API and verify success and error handling. Audit accessibility, dependencies, security headers and performance. Add SSR/prerender and verified canonical URLs before SEO-focused launch.
