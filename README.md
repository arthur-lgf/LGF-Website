# LGF Marketing Site

Marketing website for **LGF** — the real-time sales-performance dashboard by **High Thrive LLC**
(live leaderboards, KPI tracking, achievement badges, commission forecasting, department views).

Structurally modeled on the TalentPortal marketing site; visually themed to match the
[`lgf-dashboard-react`](../lgf-dashboard-react) product (dark "luxury data" green + gold).

## Stack

- React 18 + Vite 6 + TypeScript
- Tailwind CSS v4 (`@tailwindcss/vite`) + a single global `src/app.css` design system
- React Router (5 routes: Home, Features, Pricing, Contact, 404)
- `react-hook-form` + `zod` for the contact form

## Run

```bash
npm install
npm run dev        # http://localhost:5174
npm run build      # tsc -b && vite build → dist/
npm run preview
npm run typecheck
```

## Product screenshots

The hero/feature displays live in [`public/screenshots/`](public/screenshots) and are real captures
of the live dashboard at `dashboard.stallionly.com`, taken with Playwright. They render inside a dark
`UiMock` browser frame. If a screenshot file is missing, `UiMock` shows a graceful placeholder so the
build never breaks — drop the real PNG in to replace it.

Expected files: `executive-overview.png`, `closers-leaderboard.png`, `stat-cards.png`,
`achievement-badges.png`, `forecasting-calculator.png`, `department-nav.png`, `closer-profile.png`,
`admin-panel.png`, `vault-login.png`.

## Contact form

The contact form is **demo mode**: it validates input (react-hook-form + zod), simulates a send, and
shows a success state with a local `LGF-XXXX` reference. It does **not** deliver email yet.

To wire up real delivery later, the form already POSTs JSON — point the `fetch` in
`src/components/contact/ContactForm.tsx` at either:

- **Formspree** — set the URL to `https://formspree.io/f/<your-id>` (delivers to highthriveva@gmail.com), or
- **A serverless function** — add `api/contact.ts` (e.g. Resend) and point the `fetch` at `/api/contact`,
  plus restore a `/api` dev proxy in `vite.config.ts`.

---

© High Thrive LLC.
# LGF-Website
