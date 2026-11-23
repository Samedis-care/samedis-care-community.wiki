# Firewall configuration

**For IT departments:** Samedis.care is a web application (SaaS). Nothing is installed on your servers or clients, and Samedis.care never needs inbound access, VPN or remote access to your network. All you need to do is allow **outbound HTTPS (TCP 443)** to the domains below.

> **Good to know**
> - **Allowlist by domain, not by IP.** Samedis.care has no static IP range. Our IPs can change without notice.
> - **HTTP is redirected.** Requests on TCP 80 are redirected to HTTPS. All connections use TLS 1.3.
> - **Emails** are sent from `samedis.care` and `ident.services`. Please allow these senders in your spam filter.
> - **Restricting access to your networks** (optional): on request, Samedis.care can limit access to your facility to specific IP ranges of your organisation. We explicitly do not recommend this.

---

## 1. Samedis.care

### Required

These domains are needed for Samedis.care to work.

| Domain | Purpose |
|---|---|
| `app.samedis.care` | Main application |
| `my.samedis.care` | End-user portal |
| `ident.services` | Identity management (sign-in) |
| `www.samedis.care` | Website and content for the application |
| `samedis-care-master.s3.eu-central-1.amazonaws.com` | Images and documents |
| `identity-management-master.s3.eu-central-1.amazonaws.com` | Identity management images and documents |

### Recommended

| Domain | Purpose |
|---|---|
| `tutorial.samedis.care` | Documentation and user guides |
| `status.samedis.care` | Current service status |

Video tutorials are available on our YouTube channel: [youtube.com/@samedis-care](https://www.youtube.com/@samedis-care). Watching them requires access to YouTube.

---

## 2. Optional third-party services

Only needed if the feature is used. The providers do not officially document these domains, so they may change.

### Stripe – billing

Only needed for the users who manage billing and subscriptions.

| Domain |
|---|
| `api.stripe.com` |
| `js.stripe.com` |
| `hooks.stripe.com` |
| `merchant-ui-api.stripe.com` |
| `m.stripe.com` |
| `m.stripe.network` |
| `r.stripe.com` |

### Power BI – custom reports

Only needed if your organisation uses custom Power BI reports.

| Domain |
|---|
| `app.powerbi.com` |
| `appsource.powerbi.com` |
| `content.powerapps.com` |
| `pbipweu2-westeurope.pbidedicated.windows.net` |
| `pbivisuals.powerbi.com` |

---

Questions? Contact **support@samedis.care**.