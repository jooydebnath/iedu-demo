# iEducation — Demo

A demo education platform website ("i-education") built with Next.js: course catalog, teacher profiles, books, free videos/resources, student reviews, and an affiliate-style sidebar layout.

## Features

- Hero slider and marketing sections (Features, Quick Access, App Download)
- **Courses**, **Books**, and **Teachers** listings
- Student reviews and video testimonials, with skeleton loading states
- Free videos and free resources sections
- Auth shell and route protection via `middleware.ts` (`lib/auth.ts`)
- Shopping cart context (`lib/cart.tsx`) and toast notifications (`lib/toast.tsx`)

## Tech stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 3 · Framer Motion · Lucide icons

## Getting started

```bash
npm install
npm run dev        # http://localhost:3000
```

Production: `npm run build && npm start`. Lint: `npm run lint`.

## Project structure

```
app/          App Router pages
components/   Sections (Hero, Courses, Teachers, Navbar, Footer, ...)
components/affiliate/  Affiliate topbar/sidebar layout pieces
lib/          auth.ts, cart.tsx, toast.tsx, utils.ts
middleware.ts Route middleware
public/       Static assets (logo, images)
```

## License

Private demo project — all rights reserved.
