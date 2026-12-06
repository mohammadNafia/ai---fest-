# AI Developers Festival 2026 — event website

The public website for an AI festival in Baghdad: event overview, speakers, agenda,
partners, and a contact form. It is bilingual, English and Arabic, with a full
right-to-left layout for Arabic, and has light and dark themes.

Built with React 18, TypeScript and Vite. An earlier build, from when the event was
called Baghdad AI Summit 2026, is deployed at
[baghdad-ai-fest.vercel.app](https://baghdad-ai-fest.vercel.app).

## Pages

| Route | Content |
| :--- | :--- |
| `/` | Hero, key figures, speakers |
| `/about` | About the event |
| `/agenda` | Session schedule |
| `/ecosystem` | Partners and the contact form |
| `/404` | Not found; every unknown path redirects here |

## How it works

- **Bilingual content.** All copy lives in [`src/data/translations.ts`](src/data/translations.ts)
  under `en` and `ar` keys. [`LanguageContext`](src/contexts/LanguageContext.tsx) switches
  the language, remembers the choice, and sets `<html dir="rtl">` for Arabic so the whole
  layout mirrors.
- **Content as data.** Speakers, agenda, partners and testimonials are typed arrays in
  [`src/data/`](src/data/), so updating the programme does not touch components.
- **Contact form.** The `/ecosystem` form (name, email, message) is sent from the browser
  with [EmailJS](https://www.emailjs.com/), so the site needs no backend.
  The EmailJS IDs in `EcosystemPage.tsx` are public client keys by design; restrict them to
  the site's domain in the EmailJS dashboard.
- **Help widget.** A floating assistant answers common questions (date, location,
  registration, speaking, partnership) from pre-written answers in both languages.
- **Performance and resilience.** Pages are lazy-loaded per route, wrapped in an error
  boundary, and errors are reported to Sentry when `VITE_SENTRY_DSN` is set.
- **SEO.** Meta and keyword tags in [`index.html`](index.html), plus `robots.txt` and
  `sitemap.xml` in [`public/`](public/).

## Stack

React 18 · TypeScript · Vite 6 · Tailwind CSS 3 · React Router 7 · Framer Motion ·
EmailJS · Sentry · Vitest + Testing Library

## Project structure

```
src/
  pages/        route components (Home, About, Agenda, Ecosystem, NotFound)
  components/   UI: forms, charts, shared and common components, chatbot, SEO
  contexts/     language and theme providers
  data/         speakers, agenda, partners, testimonials, translations
  layout/       page layout and transitions
  router/       route table (AppRouter.tsx)
  services/, api/, repositories/, workers/
                registration, admin and analytics modules (see Status)
```

## Run locally

Requires Node.js 22.

```bash
npm install
npm run start:dev     # Vite dev server on http://localhost:8080
npm test              # Vitest
npm run lint
npm run build         # production build into dist/
```

Optional environment variables (`.env.local`):

| Variable | Purpose |
| :--- | :--- |
| `VITE_SENTRY_DSN` | Enables Sentry error reporting |
| `VITE_APP_VERSION` | Release name reported to Sentry |

## Deployment

The app is a static build served by [`serve`](https://www.npmjs.com/package/serve):

- **Docker:** the multi-stage [`Dockerfile`](Dockerfile) builds on `node:22-alpine` and
  serves `dist/` on `$PORT` (default 8080).
- **Platform buildpacks** (for example DigitalOcean App Platform): [`Procfile`](Procfile)
  runs `npm start`, which serves the production build.

## Status

The public site above is complete. `src/services`, `src/api`, `src/repositories` and
`src/workers` also contain registration, admin-dashboard and analytics modules from an
earlier plan that included a backend, along with `SEO.tsx` and `TestimonialsSection.tsx`.
They are not wired into the current pages, and the form repository stores data in
`localStorage` as a stand-in for that backend. A few strings (the logo's alt text and
some translations) still use the earlier "Baghdad AI Summit" name.

## Credits

Built by Mohammed Nafia, who wrote most of the code (79 of 84 commits), with
contributions from Muammal A. Fadhil and aeham23449.
