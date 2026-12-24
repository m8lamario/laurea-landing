# laurea-landing

A custom landing page created for a graduation celebration.

**Live demo:** [https://laurea-nine.vercel.app](https://laurea-nine.vercel.app)

The site is a single-page Next.js app in Italian. It presents the celebration, a photo gallery, a dedication, and a footer with the event date.

## Features

- Responsive layout with a viewport meta tag and CSS breakpoints for smaller screens
- Hero section with the degree title, graduate name, celebration date, and a link to the gallery
- Photo gallery (`Archivio ricordi`) split into **Famiglia** and **Amici** groups
- Lightbox viewer with previous/next controls, keyboard navigation, swipe gestures on smaller screens, and focus handling
- External Google Photos links for the full family and friends albums
- Dedication section with a scroll-reveal animation that respects `prefers-reduced-motion`
- Footer with the event date, a digital signature, and a decorative barcode
- Search-engine indexing disabled via page metadata (`noindex`, `nofollow`)

Gallery images are listed in `src/data/gallery.ts`. At build time, the gallery includes only files that exist under `public/`.

## Tech stack

Versions below are the ones locked in `package-lock.json`. `package.json` declares compatible ranges (`^`).

| Technology | Version |
| --- | --- |
| Next.js (App Router) | 16.3.4 |
| React | 19.2.8 |
| React DOM | 19.2.8 |
| TypeScript | 7.0.2 |
| CSS Modules | via Next.js |

Additional implementation details:

- Google Fonts loaded with `next/font`: Roboto Condensed, Courier Prime, and Caveat
- Path alias `@/*` mapped to `src/*`
- Next.js image optimization disabled (`images.unoptimized: true`)
- Optional static export when `NEXT_EXPORT=true`
- Next.js 16.3.4 requires Node.js `>=20.9.0`

## Project structure

```text
src/
  app/                 App Router entry, layout, global styles, favicon
  components/          Page sections and shared UI
    Hero/
    Gallery/
    Lightbox/
    Dedication/
    Footer/
    RevealOnScroll.tsx
  data/gallery.ts      Site copy and gallery image metadata
  styles/variables.css Design tokens
public/
  images/laurea/       Gallery photos (`amici/`, `parenti/`)
  images/firma-digitale/
  logo/                Decorative SVG used in the hero
project-plan/          Early static prototype and design notes
```

`Album` and `Prescription` exist under `src/components/` but currently render nothing and are not used on the page.

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Production build

```bash
npm run build
npm start
```

To emit a static export into `out/`:

```bash
NEXT_EXPORT=true npm run build
```
