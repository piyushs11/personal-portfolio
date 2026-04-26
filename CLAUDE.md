# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server (Vite HMR at localhost:5173)
npm run build     # Production build to dist/
npm run preview   # Preview the production build locally
npm run lint      # Run ESLint
```

There are no tests in this project.

## Architecture

Single-page React app (Vite + React 19) with no routing — all sections live on one scrollable page. `App.jsx` composes the full layout in order: `Navbar → Hero → About → Experience → Projects → Contact → Footer → BackToTop`.

**Section navigation** uses anchor links (`#hero`, `#about`, `#experience`, `#projects`, `#contact`) with `scroll-behavior: smooth` on `html`. Each section component owns its `id` attribute.

**Styling** is co-located: every component has a paired `.css` file (e.g. `Navbar.jsx` + `Navbar.css`). There is no CSS framework or utility library — all styles are hand-written. Global resets and shared keyframe animations live in `src/index.css`. Component-level animations are defined locally in each component's CSS.

**Design system** is documented in `DESIGN_SYSTEM.md`. The visual language is dark-mode glassmorphism:
- Primary gradient: `#667eea → #764ba2` (purple)
- Dark backgrounds: `#0a0a1a / #0f0c29 / #1a1a2e`
- Cards use `rgba` + `backdrop-filter: blur(10px)` for the glass effect
- Breakpoints: 768px (tablet), 1024px (desktop)

**Content is hardcoded** directly in component files as plain JS arrays/objects — there is no CMS, API, or data file layer. To update projects or experience entries, edit the `projects` / `experiences` arrays in `Projects.jsx` and `Experience.jsx` respectively.

**Static assets** are served from `public/`: `profile.png`, `pp.svg`, and `resume.pdf` (linked from Hero as a download).

**ESLint** is configured for React with `react-hooks` and `react-refresh` plugins. The `no-unused-vars` rule ignores variables matching `/^[A-Z_]/` (constants/components).
