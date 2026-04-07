---
title: Google Vision API
created: 2026-04-07
updated: 2026-04-07
type: entity
tags: [google-cloud, ocr, vision-api]
sources: []
---

# Google Vision API

## Overview
Cloud service for image analysis, including OCR (TEXT_DETECTION/DOCUMENT_TEXT_DETECTION). High accuracy for handwriting/printed, multilingual (EN/ES).

Used in [[family-recipes-app]] for [[ocr-recipe-extraction-feature]].

## Key Facts
- Pricing: ~$1.50/1000 images.
- Auth: Service account JSON in GOOGLE_APPLICATION_CREDENTIALS.

## Relationships
- Integrates with: Cloudinary (storage), Node.js (client).