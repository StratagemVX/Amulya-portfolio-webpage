# Amulya Portfolio Webpage (`Amulya-portfolio-webpage`)

A responsive personal portfolio website built with React, TypeScript, Vite, Tailwind CSS, and shadcn/ui.

> **Status:** Active frontend web application (`npm run lint` and `npm run build` verified passing).

---

## Table of Contents

- [Overview](#overview)
- [Routes & Stack](#routes--stack)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Verification](#verification)
- [Attribution](#attribution)

---

## Overview

`Amulya-portfolio-webpage` presents a single-page portfolio experience (`/` -> `src/pages/Index.tsx`) with a fallback `NotFound` route (`*`), styled with Tailwind CSS and Radix/shadcn UI primitives.

---

## Routes & Stack

| Route | Component | Purpose |
|---|---|---|
| `/` | `src/pages/Index.tsx` | Main portfolio landing page |
| `*` | `src/pages/NotFound.tsx` | 404 fallback view |

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui, `lucide-react`
- **Config:** `supabase/config.toml` present (no active Edge Functions or SQL migrations in `supabase/`)

---

## Project Structure

```text
Amulya-portfolio-webpage/
├── public/
├── src/
│   ├── components/
│   ├── hooks/
│   ├── pages/
│   │   ├── Index.tsx
│   │   └── NotFound.tsx
│   ├── App.tsx
│   └── main.tsx
├── supabase/config.toml
├── package.json
└── README.md
```

---

## Setup & Run

```bash
npm ci
npm run dev
```

Build and lint:
```bash
npm run lint
npm run build
npm run preview
```

---

## Verification

Verified on Node `v22.14.0`:
- `npm ci` — **Passed**
- `npm run lint` — **Passed** (`0` errors, `7` warnings)
- `npm run build` — **Passed** (`dist/` built in `18.04s`)

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
