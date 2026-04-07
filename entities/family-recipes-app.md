---
title: Family Recipes App
created: 2026-04-07
updated: 2026-04-07
type: entity
tags: [react, nextjs, node, prisma, postgresql, ocr, google-vision-api, github]
sources: [raw/articles/family-recipes-app-github.md, raw/articles/family-recipes-app-readme.md]
---

# Family Recipes App

## Overview
Public GitHub repository ([[gercamjr]]) at https://github.com/gercamjr/family-recipes-app.

Full-stack monorepo PWA for hosting/viewing family recipes. Invite-only, role-based (Admin/Editor/Viewer), bilingual (English/Spanish), mobile-responsive.

Latest commit: Mar 26, 2026 (Merge PR #36 week-3 database impl). 130 commits on main.

## Key Facts
- Stars/Forks: 0 (new project)
- Tech: React/Vite/Tailwind/Redux (FE), Node/Express/Prisma/PostgreSQL/Zod/JWT (BE), Cloudinary storage, Vercel deploy.
- Phases 1-5 complete: Setup, Backend, Frontend, Integration/Testing/Security, Deploy/CI.
- Ongoing: Phase 6 post-launch, including [[ocr-recipe-extraction-feature]].

## Relationships
- Owner: [[gercamjr]]
- Key Feature: [[ocr-recipe-extraction-feature]] (Week 1 schema added: RecipeImages, OcrResult, OcrProcessingLog)
- Docs: software-development-plan.md, TESTING_*.md
- GitHub Issues: #29-40 for OCR weeks 1+

## Status
Production-ready core, active OCR image upload development (6-week plan).