---
title: OCR Recipe Extraction Feature
created: 2026-04-07
updated: 2026-04-07
type: concept
tags: [ocr, google-vision-api, recipe-model, image-upload, multilingual, planning]
sources: [raw/articles/family-recipes-app-readme.md]
---

# OCR Recipe Extraction Feature

## Definition
AI-powered upload of recipe images (handwritten/printed, EN/ES) for automatic text extraction into structured recipe data using [[google-vision-api]].

## Current State
- 6-week implementation plan created (Mar 2026).
- Week 1 complete: Specs for upload component (React), backend endpoint (/api/recipes/ocr), DB schema (RecipeImages, OcrResult, OcrProcessingLog). GitHub issues #29-33/#38-40.
- Backend schema/migrations/seeds/tests added (commit bba3724e).
- GCP Vision API setup pending (credentials in .env).

## Key Components
- Frontend: Drag-drop/camera upload -> Cloudinary -> OCR endpoint.
- Backend: Vision API integration, parsing ingredients/instructions, confidence scores, retry logic.
- DB: Track images, results, logs (costs/debug).
- UX: Edit low-confidence extractions.

## Open Questions
- Cost monitoring ($1.50/1000 images)?
- Spanish/handwriting accuracy?
- Integration with existing recipe CRUD.

## Related
- [[family-recipes-app]]
- [[google-vision-api]]