# LC 2.0

![LC 2.0](./docs/tagline.svg "LC 2.0")

Interactive CLI & retro-modern portfolio (Commodore 64 / Unix Bash dual-mode) built with Next.js 15, TypeScript, GSAP, Sanity CMS, and Cypress in an NPM Workspaces monorepo.

[![LC 2.0 CI](https://github.com/lc-2025/lc-2.0/actions/workflows/ci.yml/badge.svg)](https://github.com/lc-2025/lc-2.0/actions/workflows/ci.yml) [![LC 2.0 CD](https://github.com/lc-2025/lc-2.0/actions/workflows/cd.yml/badge.svg)](https://github.com/lc-2025/lc-2.0/actions/workflows/cd.yml)

**Live Demo:** [lucatide.vercel.app](https://lucatide.vercel.app)

![LC 2.0 Preview](./docs/preview.gif "LC 2.0 Preview")

---

## Overview

**LC 2.0** reimagines the personal engineering portfolio as a dual-mode command-line web application, switching seamlessly between a Commodore 64 light theme and a Unix Bash dark theme while maintaining **>95% Lighthouse scores** and WCAG compliance.

### Core Capabilities

- **Dual-Mode Terminal UI:** Interactive shell featuring custom command parsing, keyboard shortcuts, command history, and system-aware theme switching between C64 and Bash modes.
- **Motion & Retro Choreography:** Fluid transitions and terminal typing effects powered by **GSAP**, **Typed.js**, and **C64.js**, paired with accessible **Headless UI** primitives.
- **Headless Content Architecture:** Portfolio case studies, career milestones, and metadata managed via **Sanity CMS** and queried through **GraphQL**.
- **Privacy & Accessibility:** Built-in GDPR cookie consent management and full keyboard-first navigation.

---

## Architecture & Tech Stack

The repository is structured as an **NPM Workspaces monorepo** decoupling the interactive Next.js client from the headless Sanity Studio backend:

```text
lc-2.0/
├── frontend/           # Next.js 15, React, TypeScript, Tailwind CSS, GSAP, GraphQL, Jest, Cypress
├── backend/            # Sanity CMS Studio, content schemas & GraphQL API definitions
├── docs/               # Documentation assets and preview media
└── .github/workflows/  # Automated CI (lint, unit/E2E tests, build) & CD pipelines
```

### Engineering Trade-offs

- **Interactive CLI vs. Traditional Static Portfolio:** Replaces standard scroll layouts with an authentic command-line experience while preserving semantic HTML structure, keyboard accessibility, and SEO crawlability via Next.js server rendering.
- **Headless CMS Decoupling:** Separates Sanity Studio into a dedicated workspace so content updates deploy independently without rebuilding or redeploying the frontend bundle.
- **End-to-End Quality Gates:** Enforces stylelint, ESLint, Prettier, Jest unit tests, and Cypress E2E suites via Husky hooks and GitHub Actions prior to shipping to **Vercel** and **Sanity**.

```

### Engineering Trade-offs

- **Interactive CLI vs. Traditional Static Portfolio:** Replaces standard scroll layouts with an authentic command-line experience while preserving semantic HTML structure, keyboard accessibility, and SEO crawlability via Next.js server rendering.
- **Headless CMS Decoupling:** Separates Sanity Studio into a dedicated workspace so content updates deploy independently without rebuilding or redeploying the frontend bundle.
- **End-to-End Quality Gates:** Enforces stylelint, ESLint, Prettier, Jest unit tests, and Cypress E2E suites via Husky hooks and GitHub Actions prior to shipping to **Vercel** and **Sanity**.

---

## Documentation

For workspace-specific environment setup (`.env.dist`), content schemas, GraphQL configurations, and testing workflows, refer to the dedicated guides:

- **[Frontend Documentation](./frontend/README.md)** — Next.js 15 / React 19 SPA, GSAP choreography, interactive CLI, Jest & Cypress E2E.
- **[Backend Documentation](./backend/README.md)** — Sanity CMS Studio, content schemas, and GraphQL API deployment.

---

## Getting Started

Run all workspace commands from the repository root:

- **Install dependencies across all workspaces:**

```bash
npm run setup
```

- **Run linter and formatting checks across all workspaces:**

```bash
npm run lint
```

- **Execute CI test suites across all workspaces:**

```bash
npm run test
```

- **Build production bundles for all workspaces:**

```bash
npm run build
```

- **Deploy the Backend workspace to Sanity:**

```bash
npm run deploy
```

---

## Copyright & Disclaimer

**All Rights Reserved (`UNLICENSED`).** The source code in this repository is the original work of the author and is published solely for portfolio demonstration and technical evaluation purposes. No license is granted for commercial use, redistribution, or derivative works.

All third-party trademarks, logos, brand assets, and external website references displayed in the application or preview media belong to their respective owners. The author claims no ownership or affiliation with those entities.
