# Family Recipes App README.md
Captured: 2026-04-07 from https://raw.githubusercontent.com/gercamjr/family-recipes-app/main/README.md

## Overview
Secure, invite-only web app for family recipes. Role-based access (Admin/Editor/Viewer), bilingual (EN/ES), mobile PWA.

## Features
- Role-based access
- Bilingual support
- PWA (offline)
- Recipe CRUD/search/share (ingredients, instructions, media)
- Social: comments, favorites, PDF/email share
- JWT auth, invite-only

## Tech Stack
- Frontend: React 18, Vite, Tailwind, i18next, Redux Toolkit, React Router 6, React Hook Form
- Backend: Node 20+, Express, Prisma/PostgreSQL, Passport+JWT, Zod
- Storage: Cloudinary
- Testing: Jest/Supertest (BE), Vitest/RTL/MSW (FE)
- PWA: vite-plugin-pwa
- Deploy: Vercel, GitHub Actions

## Structure
- frontend/
- backend/
- docker/
- docs/
- package.json (monorepo)

## Setup
Clone, npm install, .env setup (DB, JWT, Cloudinary, email), Prisma migrate/seed, npm run dev.

Docker option available.

## Phases
1-5 complete ✅, Phase 6 post-launch.
See docs/software-development-plan.md

## Scripts
npm test, dev, build, docker:up/down, db:seed

Comprehensive testing docs in docs/TESTING_*.md