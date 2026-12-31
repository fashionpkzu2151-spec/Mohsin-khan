# Nexora Digital — Premium Digital Product Studio

A complete, responsive marketing website for **Nexora Digital**, built with React, Vite and modern CSS. The site showcases the studio's services, projects, process and team, and includes a validated contact form with service-aware subject prefill.

## Pages

| Route | Page | Highlights |
| --- | --- | --- |
| `/` | Home | Hero with analytics illustration, stats, client logos, services, featured work, about preview, process, testimonials and CTA |
| `/about` | About Us | Story, stats, values, expertise, milestones and team |
| `/services` | Services | Six detailed service cards, engagement models, process, technology marquee and CTA |
| `/projects` | Our Projects | Filterable project grid and an accessible live-demo preview modal |
| `/contact` | Contact Us | Contact channels, validated contact form and FAQ accordion |
| `*` | 404 | Friendly not-found page with clear routes back |

## Tech stack

- **React 19** with JavaScript (ES6+) and React Hooks
- **React Router 7** for client-side routing, query parameters and hash links
- **Vite 8** for development and production builds
- **Lucide React** for icons, with custom SVG brand marks
- **Local variable fonts** (`@fontsource-variable/inter`, `@fontsource-variable/manrope`)
- **Hand-written modular CSS** with custom properties, grid/flex layouts and reduced-motion support

No backend, database or external API is required. All images and fonts are bundled locally.

## Getting started

```bash
npm install
npm run dev
```

Open the URL printed by Vite (by default `http://localhost:5173`).

```bash
npm run build     # create an optimized production build in dist/
npm run preview   # preview the production build locally
```

## Project structure

```text
SAME PROJECT/
├─ public/
│  └─ favicon.svg
├─ src/
│  ├─ assets/images/        # Local project and studio imagery
│  ├─ components/           # Reusable UI, layout and feature components
│  ├─ data/                 # Services, projects and site content
│  ├─ pages/                # Home, About, Services, Projects, Contact, 404
│  ├─ styles/               # Global, layout and page-specific stylesheets
│  ├─ App.jsx               # Router, page shell, scroll management
│  └─ main.jsx              # Entry point
├─ index.html
├─ package.json
└─ vite.config.js
```

## Features

- Fully responsive layouts for mobile, tablet and desktop (verified from 320px to 1440px)
- Dark premium visual system with electric blue and violet gradients, glass surfaces and subtle motion
- Animated, accessible mobile navigation (closes on route change, Escape, logo click and outside interactions)
- Scroll-reveal animations via `IntersectionObserver`, with a `prefers-reduced-motion` fallback
- Mouse-tracked hero parallax and card spotlight effects on pointer devices
- Project category filters with live counts and `aria-pressed` state
- Accessible "Live Demo" preview modal: portal rendering, focus trap, Escape/backdrop close, focus restoration and scroll lock
- Contact form with inline validation, error focus management, message counter, loading state, success panel and reset
- Service links prefill the contact subject, e.g. `/contact?service=Frontend%20Development`
- FAQ accordion with connected `aria-expanded` / `aria-controls` attributes
- Skip-to-content link, semantic landmarks and keyboard-friendly controls
- 404 fallback route

## Notes

- The contact form is a front-end demonstration only: submissions are simulated locally and no data is transmitted or stored.
- Project "Live Demo" buttons open a rich in-page preview of the case study rather than linking to external demo sites.
- All contact details, project metrics and client names are sample content for this website concept.
