# Ward Rain&Sun — Official Website

Static website with zero build dependencies. Deploys directly to Vercel.

## File Structure

```
/
├── index.html              首页 Home
├── warranty.html           保修激活（人工邮件登记） Manual Email Registration
├── warranty-success.html   旧在线表单成功页 Legacy Form Success Page
├── support.html            售后支持 Support & FAQ
├── css/
│   └── style.css           共用样式 Shared Styles
└── vercel.json             Vercel config
```

---

## 🚀 Deploy to Vercel (5 minutes)

1. Push this folder to a GitHub repository
2. Go to vercel.com → New Project → Import your GitHub repo
3. Click Deploy (no build settings needed — it's static HTML)
4. Bind your custom domain: wardrainsun.com

---

## Current Warranty Registration Workflow

The production warranty page does not submit to a backend or N8N.

1. The customer sends the following to `support@wardrainsun.com` within 30 days of purchase:
   - Amazon Order ID
   - One clear product photo
2. Support checks for duplicates and reviews the information.
3. Support records the registration in the existing Google Sheet.
4. The warranty becomes active only after Support sends a confirmation email.

Requests received after 30 days are not automatically rejected. Support may approve them case by case, but this exception is an internal rule and is not advertised on the customer page.

The `mailto:` button cannot attach a photo automatically, so the page explicitly reminds customers to attach it before sending.

## Warranty V2 Status

Warranty V2 is paused because the Zeabur-hosted N8N service is unavailable. Its implementation history, previews, reports and latest handoff are preserved on:

- Branch: `codex/warranty-v2-stage6a`
- Tag: `warranty-v2-paused-2026-11-30`

Do not merge that branch into production while the project is paused. Resume only after N8N has been migrated, affected credentials have been rotated, and the full end-to-end test suite can be repeated.

## Before Publishing

1. Verify the `mailto:` button opens a message to `support@wardrainsun.com`.
2. Verify the subject is `Warranty Registration`.
3. Test the page at desktop and mobile widths.
4. Confirm the support team can access the mailbox and existing Google Sheet.
5. Keep the support email and copyright year current across all public pages.

---

## 🎨 Brand Colors

| Name        | HEX     | Usage                    |
|-------------|---------|--------------------------|
| Navy        | #0C2340 | Backgrounds, text        |
| Gold        | #C9A96E | Accents, CTA buttons     |
| Cream       | #F5F0E8 | Light backgrounds        |
| Slate       | #4A6080 | Secondary text           |

Fonts: Playfair Display (headings) + DM Sans (body) — loaded from Google Fonts.

---

## 📱 Mobile

All pages are mobile-first. The warranty page navigation is intentionally minimal
(no links out) to keep users focused on completing the form.
