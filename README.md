<p align="center">
  <a href="https://automatenexuscrm.com/open-source/community">
    <img src="./.github/assets/logo.svg" width="88" alt="AutomateNexus CRM logo" />
  </a>
</p>

<h2 align="center">The open-source GoHighLevel alternative</h2>

<p align="center">
  <a href="https://automatenexuscrm.com/open-source/community"><img src="./.github/assets/icons/globe.svg" width="12" height="12"/> Website</a> ·
  <a href="https://automatenexuscrm.com/docs"><img src="./.github/assets/icons/book-open.svg" width="12" height="12"/> Documentation</a> ·
  <a href="https://automatenexuscrm.com/roadmap"><img src="./.github/assets/icons/map.svg" width="12" height="12"/> Roadmap</a> ·
  <a href="https://automatenexuscrm.com/changelog"><img src="./.github/assets/icons/newspaper.svg" width="12" height="12"/> Changelog</a> ·
  <a href="https://www.facebook.com/groups/automatenexuscrm"><img src="./.github/assets/icons/users.svg" width="12" height="12"/> Community</a> ·
  <a href="https://automatenexuscrm.com/tour"><img src="./.github/assets/icons/rocket.svg" width="12" height="12"/> Product tour</a>
</p>

<p align="center">
  <a href="./LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-2c53f0?style=flat-square"></a>
  <a href="https://automatenexuscrm.com/open-source/community"><img alt="Edition: Community" src="https://img.shields.io/badge/edition-Community-16171c?style=flat-square"></a>
  <a href="https://automatenexuscrm.com/open-source/community"><img alt="Self-hosted with Docker" src="https://img.shields.io/badge/self--hosted-Docker%20Compose-2c53f0?style=flat-square&logo=docker&logoColor=white"></a>
  <a href="https://www.facebook.com/groups/automatenexuscrm"><img alt="Join the community" src="https://img.shields.io/badge/community-join%20us-16171c?style=flat-square&logo=facebook&logoColor=white"></a>
  <a href="https://www.youtube.com/@AutomateNexusCRM"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-@AutomateNexusCRM-16171c?style=flat-square&logo=youtube&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://automatenexuscrm.com/open-source/community">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/banner-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="./.github/assets/banner-light.png" />
      <img src="./.github/assets/banner-light.png" alt="AutomateNexus CRM: the open-source GoHighLevel alternative" />
    </picture>
  </a>
</p>

<br />

# Why AutomateNexus CRM

A hosted CRM rents you access to your own customers. AutomateNexus CRM hands you the keys.

The **Community edition** is the open-source core of AutomateNexus CRM. Run it on your own servers with **white-label**, **Karrie and her AI team**. AI usage runs on your own provider key. Webinars and cold email are Cloud only. Run it on any server you choose, in any country, behind your own firewall. Your contacts, deals and conversations stay in your own database and nowhere else. No per-seat bill, ever.

- <img src="./.github/assets/icons/server.svg" width="14" height="14"/> **Your servers.** One `docker compose up` on your own machine or cloud account.
- <img src="./.github/assets/icons/shield-check.svg" width="14" height="14"/> **Your data.** It stays in your own database, with downloads in open formats and a REST API.
- <img src="./.github/assets/icons/code.svg" width="14" height="14"/> **Your code.** Read every line, change what you need, and keep running it for good under AGPL-3.0.

<a href="https://automatenexuscrm.com/open-source/community"><img src="./.github/assets/icons/star.svg" width="14" height="14"/> Read more about the Community edition</a>

<br />

> [!NOTE]
> **The code opens here by December 31, 2026.** Star and watch this repository (**Watch → Custom → Releases**) to hear the moment the first release lands, and [join the community](https://www.facebook.com/groups/automatenexuscrm) to help shape what comes first.

<br />

# Get started

### <img src="./.github/assets/icons/globe.svg" width="16" height="16"/> Hosted

The fastest way to start. Pick a plan at [automatenexuscrm.com/pricing](https://automatenexuscrm.com/pricing) and have a workspace in a minute: nothing to install, always up to date, from $49 a month. Webinars and cold email are Cloud only; [see Cloud plans](https://automatenexuscrm.com/pricing), starting at $49/month.

### <img src="./.github/assets/icons/server.svg" width="16" height="16"/> Self-hosted

Everything runs on your server: the CRM, its database, sign-in, files and server functions.

**You need** Docker with Docker Compose 2.24 or later (Linux, macOS, or Windows with WSL 2), and 4 CPU cores, 8 GB of memory and 30 GB of free disk.

```sh
git clone https://github.com/automatenexuscrm/automatenexus-crm.git
cd automatenexus-crm/self-hosted

cp .env.example .env
sh supabase/utils/generate-keys.sh --update-env   # writes fresh secrets into .env

docker compose up -d
```

Then set your address and email server in `.env`. The first start downloads the back end, builds the CRM and sets up the database: allow 10 to 30 minutes. The install guide in `self-hosted/docs/install.md` walks through every setting, updates and backups.

<br />

# Everything you need

Contacts and companies, deals and pipelines, inbox, calling and texting, email campaigns, calendar and booking, forms and websites, quotes and invoices, workflows, reports, the client portal, white-label, and an AI team: all in one place with the Community edition. Webinars and cold email are Cloud only. These are real screens from the product, not mock-ups.

<table align="center">
  <tr>
    <td width="50%">
      <img src="./.github/assets/screens/dashboard.webp" alt="The dashboard: pipeline, revenue and today's schedule" />
      <p align="center"><b>Your day, on one screen.</b><br/>Pipeline, revenue, overdue invoices and today's meetings.</p>
    </td>
    <td width="50%">
      <img src="./.github/assets/screens/pipeline.webp" alt="The deals board" />
      <p align="center"><b>Every deal, on one board.</b><br/>Drag-and-drop stages you define, values and forecasts.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./.github/assets/screens/karrie.webp" alt="Karrie, the AI co-pilot, answering in team chat" />
      <p align="center"><b>Karrie, your AI co-pilot.</b><br/>A ranked brief every morning, answers from your own records.</p>
    </td>
    <td width="50%">
      <img src="./.github/assets/screens/agents.webp" alt="The AI team" />
      <p align="center"><b>The AI team.</b><br/>Sales, support, marketing, ops and research agents that work on a schedule.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./.github/assets/screens/approvals.webp" alt="Approvals waiting for your yes" />
      <p align="center"><b>They wait for your yes.</b><br/>Every email and task the agents draft comes to you first.</p>
    </td>
    <td width="50%">
      <img src="./.github/assets/screens/invoices.webp" alt="Invoices with a pay link" />
      <p align="center"><b>Quotes and invoices with a pay link.</b><br/>Outstanding, overdue and paid at a glance.</p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://automatenexuscrm.com/features"><img src="./.github/assets/icons/sparkles.svg" width="14" height="14"/> All features</a> ·
  <a href="https://automatenexuscrm.com/integrations"><img src="./.github/assets/icons/plug.svg" width="14" height="14"/> Integrations</a> ·
  <a href="https://automatenexuscrm.com/developers"><img src="./.github/assets/icons/code.svg" width="14" height="14"/> API, webhooks and MCP</a> ·
  <a href="https://automatenexuscrm.com/white-label"><img src="./.github/assets/icons/palette.svg" width="14" height="14"/> White-label</a>
</p>

<br />

# Your AI, your way

Karrie and the AI team run on **your own key** from the provider you choose: Anthropic, OpenAI, Google or DeepSeek, or local models on your own computer. Usage is billed by your provider, never by us. By default, every agent waits for your yes before anything goes out.

<br />

# Community, Self-Hosted or Cloud

Run Community for free, add a Self-Hosted licence for extra features on your servers, or let us run the CRM for you on Cloud.

| | **Community** | **Licensed Self-Hosted** | **Cloud** |
|---|:---:|:---:|:---:|
| Price | Free | One-time purchase | [From $49/month](https://automatenexuscrm.com/pricing) |
| Licence | AGPL-3.0 | Commercial | Hosted subscription |
| Core CRM | Included | Included | Included |
| White-label | Included | Included | Included |
| Karrie and the AI team | Included; use your own AI key | Included; use your own AI key | Included; use your own AI key or buy AI credits |
| Premium agents: AI SDR, buying signals, website visitor identification | Not included | Included | AI SDR included; check plan details for the other features |
| SSO, SCIM, custom roles, exportable audit log | Not included | Included | Enterprise |
| Reseller rights | Not included | Agency licence | Agency and Enterprise |
| Webinars | Not included | Not included | Included |
| Cold email | Not included | Not included | Included |
| Updates | Public releases | 5 years | Managed by us |
| Support | [Community](https://www.facebook.com/groups/automatenexuscrm) | 12 months of priority support | Varies by plan |

<a href="https://automatenexuscrm.com/open-source"><img src="./.github/assets/icons/rocket.svg" width="14" height="14"/> Compare the self-hosted licences</a>

<br />

# Stack

- <a href="https://www.typescriptlang.org/">TypeScript</a> and <a href="https://react.dev/">React</a>, built with <a href="https://vite.dev/">Vite</a>, styled with <a href="https://tailwindcss.com/">Tailwind CSS</a> and <a href="https://ui.shadcn.com/">shadcn/ui</a>
- <a href="https://supabase.com/">Supabase</a>, self-hosted: <a href="https://www.postgresql.org/">PostgreSQL</a>, sign-in, file storage, realtime, and server functions on <a href="https://deno.com/">Deno</a>
- <a href="https://docs.docker.com/compose/">Docker Compose</a> to run it all on one server

<br />

# Contributing

The code is open for anyone to read, run and change. Development itself stays in-house: **we don't accept outside code contributions**, so the product stays consistent and its quality is ours to answer for.

What we'd love from you:

- <img src="./.github/assets/icons/bug.svg" width="14" height="14"/> **Bug reports**: [open an issue](../../issues/new/choose) with the steps to see it.
- <img src="./.github/assets/icons/lightbulb.svg" width="14" height="14"/> **Feature ideas**: [start a discussion](../../discussions) or add to the [public roadmap](https://automatenexuscrm.com/roadmap).
- <img src="./.github/assets/icons/message-circle.svg" width="14" height="14"/> **Help each other** in the [community](https://www.facebook.com/groups/automatenexuscrm).

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the details.

<br />

# Security

Found a vulnerability? Please don't open a public issue. Report it privately as described in [SECURITY.md](./SECURITY.md).

<br />

# License

The Community edition is licensed under the [GNU Affero General Public License v3.0](./LICENSE). You can run it for your own business, read the code and change it, free. If you offer a changed copy to other people as a hosted service, the AGPL asks you to publish your changes too. That keeps the project open for everyone.

The paid features are under a commercial licence and come with a [self-hosted licence](https://automatenexuscrm.com/open-source). "AutomateNexus" and the focus-frame logo are trademarks: see [TRADEMARK.md](./TRADEMARK.md).

<br />

# Join the community

<p>
  <a href="../../stargazers"><img src="./.github/assets/icons/star.svg" width="12" height="12"/> Star the repo</a> ·
  <a href="https://www.facebook.com/groups/automatenexuscrm"><img src="./.github/assets/icons/users.svg" width="12" height="12"/> Community group</a> ·
  <a href="../../discussions"><img src="./.github/assets/icons/lightbulb.svg" width="12" height="12"/> Feature ideas</a> ·
  <a href="https://automatenexuscrm.com/changelog"><img src="./.github/assets/icons/newspaper.svg" width="12" height="12"/> Changelog</a> ·
  <a href="https://www.youtube.com/@AutomateNexusCRM"><img src="./.github/assets/icons/rocket.svg" width="12" height="12"/> YouTube</a> ·
  <a href="https://x.com/amcrm_"><img src="./.github/assets/icons/message-circle.svg" width="12" height="12"/> X</a> ·
  <a href="https://www.linkedin.com/company/automatenexus-crm"><img src="./.github/assets/icons/globe.svg" width="12" height="12"/> LinkedIn</a>
</p>
