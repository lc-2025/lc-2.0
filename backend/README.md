# LC 2.0 — Backend

Headless CMS studio and content API layer for **LC 2.0**, built with **Sanity Studio v4**, **React 19**, **TypeScript**, and **GraphQL**.

[![LC 2.0 CI](https://github.com/lc-2025/lc-2.0/actions/workflows/ci.yml/badge.svg)](https://github.com/lc-2025/lc-2.0/actions/workflows/ci.yml) [![LC 2.0 CD](https://github.com/lc-2025/lc-2.0/actions/workflows/cd.yml/badge.svg)](https://github.com/lc-2025/lc-2.0/actions/workflows/cd.yml)

**Sanity Studio:** [lcv3.sanity.studio](https://sanity.studio) · **Root Monorepo:** [LC 2.0](../README.md)

---

## Overview

The `backend` workspace hosts the **Sanity Studio v4** editorial environment, custom content schemas, and **GraphQL / GROQ** API definitions that power the Next.js frontend independently from client deployments.

### Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Headless CMS & Studio** | Sanity v4.6 (`sanity`, `@sanity/vision`), React 19.1, Styled Components 6 |
| **API & Query Layer** | GraphQL Schema Deployment, GROQ |
| **Language & Tooling** | TypeScript 5.8, ESLint 9 (`@sanity/eslint-config-studio`), Prettier 3 |
| **CI/CD & Hosting** | Husky, GitHub Actions, Sanity Cloud |

---

## Scripts & Workflows

Run commands from the **`backend/`** directory (or from the monorepo root by appending `-w backend`):

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the local **Sanity Studio** development server with hot reload (`sanity dev`). |
| `npm run build` | Compiles the static production bundle for Sanity Studio (`sanity build`). |
| `npm run start` | Serves the built Sanity Studio locally (`sanity start`). |
| `npm run deploy` | Deploys the Sanity Studio application to **Sanity Cloud** (`sanity deploy`). |
| `npm run deploy-graphql` | Generates and deploys updated **GraphQL** API definitions (`sanity graphql deploy`). |

---

## Deployment

Content schemas, GraphQL definitions, and Studio builds are validated and shipped via **GitHub Actions** workflows directly to **Sanity Cloud** ([lcv3.sanity.studio](https://sanity.studio)), decoupling editorial updates from frontend Vercel releases.

---

## Copyright & Disclaimer

**All Rights Reserved (`UNLICENSED`).** Published solely for portfolio demonstration and technical evaluation purposes. No license is granted for commercial use, redistribution, or derivative works.
