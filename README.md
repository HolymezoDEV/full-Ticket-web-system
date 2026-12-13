Holymezo MezoHelpdesk
Two Nuxt 4 applications: the team portal running on port 3000 and the public support page running on port 3001. The portal is based on the Nuxt UI dashboard template (nuxt-ui-templates/dashboard, Nuxt UI v4) and uses the colors and design tokens from the shadcn preset b1Yo1b01Q.
Getting Started
In the first terminal, run:
cd apps/portal
corepack pnpm install
corepack pnpm dev --host 127.0.0.1 --port 3000
In a second terminal, run:
cd apps/intake
corepack pnpm install
corepack pnpm dev --host 127.0.0.1 --port 3001
Team Portal: http://127.0.0.1:3000
Ticket Form: http://127.0.0.1:3001
Ticket Workflow
The public support page submits requests to its own Nuxt server, which forwards them server-side to the portal's POST /api/public/v1/tickets endpoint.

The portal stores incoming requests in apps/portal/.data/tickets.json. The GET /api/tickets endpoint reads from the same file to populate the team inbox.

Customers receive a randomly generated personal access token. Only its SHA-256 hash is stored. The personal access link allows customers to view their ticket history and send additional messages. API access is validated using the token, which is never exposed through the team API.
[!WARNING]
File-based storage is intended for local development and a single, continuously running Node.js server. Before deploying to production or running multiple instances, migrate to a shared database such as Supabase or PostgreSQL.

The team interface in this local version does not yet include authentication or role-based access control. Do not deploy it publicly.

Email
Ticket data is saved even when email delivery is not configured. An email is only marked as sent once Resend has successfully accepted it.

Add the following environment variables to apps/portal/.env. The sender domain must be verified with Resend.
RESEND_API_KEY=
MAIL_FROM=
SUPPORT_EMAIL=
NUXT_PUBLIC_INTAKE_URL=http://127.0.0.1:3001
SUPPORT_EMAIL receives notifications whenever customers send messages.

For the separate intake application, NUXT_TICKET_API_URL can be configured in apps/intake/.env. By default, it points to port 3000 in local development.
Authentication
When accessing the portal for the first time, users are redirected to the registration page.

The first registered account is automatically assigned the Admin role. All subsequent accounts receive the Agent role.

Under Settings → Team, administrators can:
- Disable self-registration
- Manage user roles
- Remove user accounts
User accounts are stored in apps/portal/.data/users.json, with passwords securely hashed using scrypt.
Mail Server
Email delivery can be configured under Settings → Mail Server. This section is available to administrators only.

Supported delivery methods include:
- SMTP with built-in configuration presets for Gmail, Outlook, IONOS, and Strato
- Resend
Clicking Send Test Email sends a test message to the administrator's own email address.

Mail server settings are stored in apps/portal/.data/mail-settings.json and take precedence over the values defined in .env.
Interface and Theme
The theme is configured in apps/portal/app/app.config.ts and apps/portal/app/assets/css/main.css.
Property	Value
Primary color	Blue
Neutral color	Mauve
Font	Inter
Border radius	0.625rem
Button cursor	Pointer
shadcn preset	b1Yo1b01Q
Style	base-nova


The design matches the shadcn preset b1Yo1b01Q using the base-nova style.

The shadcn init --template vite command generates a React project and cannot be used directly with Nuxt. Its design tokens have therefore been manually adapted for Nuxt UI.
