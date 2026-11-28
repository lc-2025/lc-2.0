# LC 2.0

![LC 2.0](./docs/tagline.svg "LC 2.0")

Interactive dual-mode CLI & retro-modern engineering portfolio (**Commodore 64 / Unix Bash**) built with **Next.js 15**, **React 19**, **TypeScript**, **GSAP**, **Sanity CMS (GraphQL)**, and **Cypress** inside an **NPM Workspaces** monorepo.

[![LC 2.0 CI](https://github.com/lc-2025/lc-2.0/actions/workflows/ci.yml/badge.svg)](https://github.com/lc-2025/lc-2.0/actions/workflows/ci.yml) [![LC 2.0 CD](https://github.com/lc-2025/lc-2.0/actions/workflows/cd.yml/badge.svg)](https://github.com/lc-2025/lc-2.0/actions/workflows/cd.yml)

**Live Production:** [lucatide.vercel.app](https://vercel.app)

![LC 2.0 Preview](./docs/preview.gif "LC 2.0 Preview")

---

## Overview

**LC 2.0** reimagines a personal engineering portfolio as an interactive, keyboard-first command-line web application. It switches seamlessly between a **Commodore 64** light theme and a **Unix Bash** dark theme while maintaining **>95% Lighthouse scores** across Performance, Accessibility, Best Practices, and SEO.

### Key Engineering Highlights

- **Dual-Mode Terminal Engine:** Custom CLI parser supporting command execution, keyboard navigation shortcuts, session command history, and system-aware theme toggling (C64 vs. Unix Bash).
- **Accessible Motion Choreography:** Hardware-accelerated terminal transitions and typing effects powered by **GSAP**, **Typed.js**, and **C64.js**, layered on **Headless UI** primitives with semantic HTML and `prefers-reduced-motion` compliance.
- **Decoupled Headless Content:** Case studies, career milestones, and metadata modeled in **Sanity CMS** and consumed via strongly typed **GraphQL** queries.
- **Automated Quality & Delivery:** Pre-commit **Husky** hooks and **GitHub Actions** CI/CD pipelines enforcing linting, unit tests (**Jest**), E2E suites (**Cypress**), and automated deployments to **Vercel** and **Sanity**.

---

## System Architecture

The repository is organized as an **NPM Workspaces** monorepo separating the interactive Next.js client from the Sanity Studio content layer:

```mermaid
flowchart LR
    subgraph Monorepo ["NPM Workspaces Monorepo"]
        FE["frontend/\nNext.js 15 · React 19 · TS\nGSAP · Tailwind · Headless UI"]
        BE["backend/\nSanity Studio · Schemas"]
    end

    BE -- "GraphQL API" --> FE
    FE -- "CI/CD (GitHub Actions)" --> Vercel["Vercel Edge Network"]
    BE -- "Schema Deploy" --> Sanity["Sanity Cloud"]
```

### Repository Layout

```text
lc-2.0/
├── frontend/           # Next.js 15 App, React 19, TypeScript, Tailwind CSS, GSAP, GraphQL, Jest, Cypress
├── backend/            # Sanity CMS Studio, custom content schemas & GraphQL API definitions
├── docs/               # Architecture assets, SVG branding, and preview media
└── .github/workflows/  # Automated CI (lint, unit & E2E tests, build) and CD pipelines
```

### Architectural Trade-offs

- **Interactive CLI UX without Sacrificing SEO or WCAG:** Emulating a terminal interface often breaks screen readers and search engine crawlers. By pairing **Next.js server rendering** with **Headless UI** primitives, semantic landmarks, and full keyboard focus management, the app preserves >95% Lighthouse accessibility and crawlability alongside custom CLI interactions.
- **Workspace Decoupling (Client vs. CMS):** Isolating Sanity Studio in `backend/` allows content schema updates and editorial publishing to ship independently without triggering full frontend rebuilds.
- **Pragmatic Dependency & Build Strategy:** Uses **NPM Workspaces** with `legacy-peer-deps` resolution (`npm run setup`) to cleanly bridge React 19 with specialized retro/animation libraries (`C64.js`, `Typed.js`, `GSAP`) under strict TypeScript and CI build gates.

---

## Workspace Documentation

For environment configuration (`.env.dist`), content schema definitions, GraphQL codegen/queries, and test runners, see the workspace-level guides:

- **[Frontend Guide](./frontend/README.md)** — Next.js 15 / React 19 architecture, CLI command parser, GSAP choreography, Jest unit tests & Cypress E2E suite.
- **[Backend Guide](./backend/README.md)** — Sanity CMS Studio setup, document schemas, and GraphQL API deployment.

---

## Local Development & Scripts

All root scripts orchestrate workspace tasks via NPM Workspaces:

| Command | Scope | Description |
| :--- | :--- | :--- |
| `npm run setup` | All Workspaces | Installs dependencies across root, `frontend`, and `backend` (`--legacy-peer-deps`). |
| `npm run setup:ci` | All Workspaces | Deterministic clean install for CI environments (`npm ci --legacy-peer-deps`). |
| `npm run lint` | `frontend` | Runs ESLint, Stylelint, and Prettier validation on the client codebase. |
| `npm run test` | `frontend` | Executes the CI unit and integration test suites (`test:ci`). |
| `npm run build` | All Workspaces | Compiles production bundles across both `frontend` and `backend` (`--ws`). |
| `npm run deploy` | `backend` | Deploys updated Sanity Studio schemas and GraphQL definitions. |

---

## Copyright & Disclaimer

**All Rights Reserved (`UNLICENSED`).** The source code in this repository is the original work of the author and is published solely for portfolio demonstration and technical evaluation purposes. No license is granted for commercial use, redistribution, or derivative works.

All third-party trademarks, logos, brand assets, and external website references displayed in the application or preview media belong to their respective owners. The author claims no ownership or affiliation with those entities.
