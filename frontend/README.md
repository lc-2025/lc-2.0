# LC 2.0 — Frontend

Client application for **LC 2.0**, an interactive dual-mode CLI & retro-modern portfolio (**Commodore 64 / Unix Bash**) built with **Next.js 15.3**, **React 19**, **TypeScript**, **Tailwind CSS v4**, and **GSAP**.

[![LC 2.0 CI](https://github.com/lc-2025/lc-2.0/actions/workflows/ci.yml/badge.svg)](https://github.com/lc-2025/lc-2.0/actions/workflows/ci.yml) [![LC 2.0 CD](https://github.com/lc-2025/lc-2.0/actions/workflows/cd.yml/badge.svg)](https://github.com/lc-2025/lc-2.0/actions/workflows/cd.yml)

**Live Production:** [lucati.dev](https://lucati.dev) · **Root Monorepo:** [LC 2.0](../README.md)

![LC 2.0 Preview](../docs/preview.gif 'LC 2.0 Preview')

|                                 Commodore 64 (Light Mode)                                 |                                 Unix Bash (Dark Mode)                                  |
| :---------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------: |
| ![LC 2.0 Preview - Light theme](../docs/preview-light.png 'LC 2.0 Preview - Light theme') | ![LC 2.0 Preview - Dark theme](../docs/preview-dark.png 'LC 2.0 Preview - Dark theme') |

---

## Overview

The `frontend` workspace powers the user-facing web client, fetching structured portfolio content from **Sanity CMS** via **next-sanity** and **GraphQL**, while delivering an accessible, keyboard-driven terminal experience with **>95% Lighthouse scores**.

### Tech Stack

| Layer                    | Technologies                                                              |
| :----------------------- | :------------------------------------------------------------------------ |
| **Core Framework**       | Next.js 15.3 (App Router, Turbopack), React 19, TypeScript 5              |
| **Styling & UI**         | Tailwind CSS v4 (`@tailwindcss/postcss`), Sass, Headless UI               |
| **Motion & Transitions** | GSAP (`@gsap/react`), `next-view-transitions`, Typed.js, C64.js           |
| **CMS & Data Layer**     | Sanity CMS (`next-sanity`, `@sanity/image-url`), GraphQL                  |
| **Testing & QA**         | Jest 30, React Testing Library, Cypress 14 (`@testing-library/cypress`)   |
| **Linting & Formatting** | ESLint 9, Stylelint 16 (SCSS), Prettier 3 (`prettier-plugin-tailwindcss`) |
| **CI/CD & Hosting**      | Husky, GitHub Actions, Vercel                                             |

---

## Environment Setup

Copy `.env.dist` into a local environment file (`.env.local` or `.env`) inside the `frontend/` directory and configure the required keys:

```bash
cp .env.dist .env.local
```

The environment variables configure:

- **Sanity CMS connection:** Project ID, dataset, API version, and GraphQL/CDN endpoints.
- **E2E & Monitoring:** Base URLs and runtime flags required for Cypress suites and analytics.

---

## Scripts & Workflows

Run commands from the **`frontend/`** directory (or from the monorepo root by appending `-w frontend`):

| Command                | Description                                                                              |
| :--------------------- | :--------------------------------------------------------------------------------------- |
| `npm run dev`          | Starts the local Next.js development server with **Turbopack** (`next dev --turbopack`). |
| `npm run build`        | Builds the optimized production bundle (`next build`).                                   |
| `npm run start`        | Serves the compiled production build locally (`next start`).                             |
| `npm run lint`         | Runs Next.js ESLint checks and Prettier formatting/validation.                           |
| `npm run test`         | Launches **Jest** in interactive watch mode for unit and integration tests.              |
| `npm run test:ci`      | Runs the deterministic **Jest** suite used in CI pipelines.                              |
| `npm run cypress:open` | Opens the **Cypress 14** interactive runner for E2E testing.                             |

---

## Deployment

Every push and pull request triggers the **GitHub Actions CI/CD** pipeline (linting, Jest unit/integration tests, and production build checks). Verified builds are automatically deployed to **Vercel** at [lucatide.vercel.app](https://lucatide.vercel.app).

---

## Copyright & Disclaimer

**All Rights Reserved (`UNLICENSED`).** Published solely for portfolio demonstration and technical evaluation purposes. No license is granted for commercial use, redistribution, or derivative works.
