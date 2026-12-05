# Architecture
```mermaid
flowchart TD
 A[main.ts] --> B[app.component.ts]
 B --> C[app.routes.ts]
 C --> D[home.component.ts]
 C --> E[page.component.ts]
 C --> F[enquiry.component.ts]
 D --> G[content.ts]
 E --> G
 F --> G
 F --> H[Future HTTPS API]
 H --> I[Future database]
```
Routes are lazy loaded. The shell owns navigation and footer. Content is centralized. Reactive forms validate user input before HttpClient submission.

## API contract
POST /api/v1/contact and POST /api/v1/enquiries accept JSON with name, company, email, phone, service, message, budget, timeline, consent. Return 2xx only after successful acceptance, 4xx for validation, 429 for rate limiting, 5xx for server failure. Backend must validate, limit spam, protect personal data and configure CORS if cross-origin. Never put secrets in frontend configuration.
