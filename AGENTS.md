# AGENTS.md

## Project Overview
- Single-package Astro static portfolio site (`astro` v7, `tailwindcss` v4 via `@tailwindcss/vite` plugin in `astro.config.mjs`).
- Styles entrypoint: `src/styles/global.css` using `@import "tailwindcss";`. Import this stylesheet in pages or layout components when adding UI.

## Environment & Prerequisites
- Node: `>=22.23.4` (configured in `package.json` engines).
- Package manager: `npm`.

## Developer Commands

### Dev Server
Astro dev server supports native background mode. Use these exact commands:
- Start dev server: `npx astro dev --background` (or `npm run astro -- dev --background`)
- Check status: `npx astro dev status`
- View logs: `npx astro dev logs` (or `npx astro dev logs --follow`)
- Stop server: `npx astro dev stop`

### Build & Verification
- Build production bundle: `npm run build` (outputs static files to `dist/`). Always run this to verify TypeScript/Astro compilation and asset bundling.
- Preview build: `npm run preview`
- Note: Neither `@astrojs/check` nor a test runner is installed; verification relies on `npm run build`.
