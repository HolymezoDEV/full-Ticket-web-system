# Holymezo MezoHelpdesk

A modern helpdesk and ticket management system built with Nuxt 4, featuring two separate applications:

- **Team Portal** — A dashboard for managing support tickets, users, and settings (Port 3000).
- **Public Support Page** — A customer-facing interface for submitting and tracking support tickets (Port 3001).

The team portal is based on the [Nuxt UI Dashboard Template](https://github.com/nuxt-ui-templates/dashboard) (Nuxt UI v4), using the colors and design tokens of the shadcn preset `b1Yo1b01Q`.

## ✨ Features

- Modern and responsive dashboard
- Public support ticket submission
- Personal ticket tracking links
- Two-way customer communication
- Email notifications
- SMTP and Resend integration
- User authentication and registration
- Role-based access control (Admin & Agent)
- Team management
- Configurable mail server settings

## 📸 Screenshots

### Team Dashboard

![Ticket counts by status, daily ticket volume, and queue activity in the team portal](docs/screenshots/team-dashboard.png)

### Public Ticket Form

![Customer support form with contact details, topic, subject, and message fields](docs/screenshots/ticket-form.png)

### Team Sign-In

![Team sign-in page with email and password fields and a language selector](docs/screenshots/sign-in.png)

## 🚀 Getting Started

### Team Portal

Open your first terminal and run:

```bash
cd apps/portal
corepack pnpm install
corepack pnpm dev --host 127.0.0.1 --port 3000
```

### Public Support Page

Open a second terminal and run:

```bash
cd apps/intake
corepack pnpm install
corepack pnpm dev --host 127.0.0.1 --port 3001
```

### Local URLs

| Application | URL |
|-------------|-----|
| Team Portal | http://127.0.0.1:3000 |
| Ticket Form | http://127.0.0.1:3001 |

## 🎫 Ticket Workflow

The public support page submits requests to its own Nuxt server, which forwards them server-side to the portal's `POST /api/public/v1/tickets` endpoint.

The portal stores incoming tickets in `apps/portal/.data/tickets.json`. The `GET /api/tickets` endpoint reads from the same file to populate the team inbox.

Customers receive a randomly generated personal access token. Only its SHA-256 hash is stored.

The personal access link allows customers to:

- View their ticket history
- Read support responses
- Send additional messages

API access is validated using the personal access token. The token is never exposed through the team API.

> [!WARNING]
> File-based storage is intended for local development and a single, continuously running Node.js server.
> Before deploying to production or running multiple instances, migrate to a shared database such as Supabase or PostgreSQL.
> Review authentication and access controls before exposing the application publicly.

## 📧 Email Configuration

Ticket data is saved even when email delivery is not configured. When using Resend, an email is only marked as sent once Resend has successfully accepted it.

Add the following environment variables to `apps/portal/.env`:

```env
RESEND_API_KEY=
MAIL_FROM=
SUPPORT_EMAIL=
NUXT_PUBLIC_INTAKE_URL=http://127.0.0.1:3001
```

| Variable | Description |
|----------|-------------|
| `RESEND_API_KEY` | Your Resend API key |
| `MAIL_FROM` | Verified sender email address |
| `SUPPORT_EMAIL` | Email address receiving support notifications |
| `NUXT_PUBLIC_INTAKE_URL` | URL of the public support application |

> [!IMPORTANT]
> The sender domain must be verified with Resend.

`SUPPORT_EMAIL` receives notifications whenever customers send messages.

For the separate intake application, you can configure `apps/intake/.env`:

```env
NUXT_TICKET_API_URL=http://127.0.0.1:3000
```

By default, the application connects to port 3000 in local development.

## 🔐 Authentication

When accessing the portal for the first time, users are redirected to the registration page.

The first registered account is automatically assigned the **Admin** role. All subsequent accounts receive the **Agent** role.

### User Roles

| Role | Description |
|------|-------------|
| **Admin** | Manages team members, roles, registration, and mail server settings |
| **Agent** | Handles support tickets and customer communication |

Under **Settings → Team**, administrators can:

- Disable self-registration
- Change user roles
- Remove user accounts

User accounts are stored in `apps/portal/.data/users.json`.

Passwords are hashed using `scrypt`.

## 📬 Mail Server

Email delivery can be configured under **Settings → Mail Server**.

This section is available to administrators only.

### Supported Email Providers

- SMTP
  - Gmail
  - Outlook
  - IONOS
  - Strato
  - Custom SMTP servers
- Resend

The **Send Test Email** button sends a test message to the administrator's own email address.

Mail server settings are stored in `apps/portal/.data/mail-settings.json` and take precedence over values defined in `.env`.

## 🎨 Interface & Theme

The interface is built with Nuxt UI v4 and customized using the shadcn design preset `b1Yo1b01Q`.

### Theme Configuration

| Property | Value |
|----------|-------|
| Framework | Nuxt 4 |
| UI Library | Nuxt UI v4 |
| Primary Color | Blue |
| Neutral Color | Mauve |
| Font | Inter |
| Border Radius | `0.625rem` |
| Button Cursor | Pointer |
| shadcn Preset | `b1Yo1b01Q` |
| Style | `base-nova` |

### Configuration Files

- `apps/portal/app/app.config.ts`
- `apps/portal/app/assets/css/main.css`

The `shadcn init --template vite` command generates a React project and cannot be used directly with Nuxt. Its design tokens have therefore been manually adapted for Nuxt UI.

## 📁 Project Structure

```text
apps/
├── portal/                    # Team portal
│   ├── app/                   # Frontend application
│   ├── server/                # Server-side API
│   ├── .data/                 # Local data storage
│   │   ├── tickets.json       # Support tickets
│   │   ├── users.json         # User accounts
│   │   └── mail-settings.json # Mail configuration
│   └── .env                   # Environment variables
│
└── intake/                    # Public support page
    ├── app/                   # Customer-facing interface
    ├── server/                # Server-side API forwarding
    └── .env                   # Environment variables
```

## 🛠️ Tech Stack

- [Nuxt 4](https://nuxt.com/)
- [Nuxt UI v4](https://ui.nuxt.com/)
- [Vue.js](https://vuejs.org/)
- [Node.js](https://nodejs.org/)
- [pnpm](https://pnpm.io/)
- [Resend](https://resend.com/)
- SMTP
- JSON-based local storage

## License

MezoHelpdesk is licensed under the [GNU General Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html) (`GPL-3.0-only`). See [LICENSE](LICENSE) for the full text.

## Contributors

- [HolymezoDEV](https://github.com/HolymezoDEV) — Project creator and maintainer
- [Codex](https://github.com/codex) — README, screenshots, and license setup
