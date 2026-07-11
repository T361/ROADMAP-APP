# FAST Roadmap v2.0 ("Emergent Atlas")

The definitive academic navigation platform for **FAST-NU** students — a curated, interactive roadmap through the CS/SE curriculum, built on real course codes, community-vetted resources, and senior advice instead of generic study guides.

> **Note:** the actual Next.js application lives under [`Desktop/TOOL/emergent-atlas/`](./Desktop/TOOL/emergent-atlas) — that nested path is where the project was originally developed and hasn't been flattened to the repo root.

## What it is

- A course-by-course roadmap (e.g. `CS1004` Object-Oriented Programming, `SE1001` Intro to Software Engineering, `CS2001` Data Structures) mapping each course to **curated, verified learning resources** — YouTube playlists, archived courses, community-recommended channels — rather than a generic list of links.
- A **"Senior's Advice" / Reddit wisdom** feature surfacing real guidance from the FAST-NU community about specific courses and instructors.
- **Progress tracking** across the curriculum, with a searchable, filterable course grid.
- A distinctive **"Zen Dark" / cyber UI** — 3D backgrounds (`three.js` / `@react-three/fiber`), glassmorphism cards, and smooth motion (`framer-motion`).

See [`CRITICAL_UPDATES_2024-12-23.md`](<./Desktop/TOOL/emergent-atlas/CRITICAL_UPDATES_2024-12-23.md>) and [`CURRICULUM_UPDATE_2024-12-23.md`](<./Desktop/TOOL/emergent-atlas/CURRICULUM_UPDATE_2024-12-23.md>) for the history of resource corrections and curriculum additions that shaped the current data.

## Architecture

Built with **Next.js**, **React**, **TypeScript**, **Tailwind CSS**, and **MongoDB**, following an atomic-design component structure:

```
src/components/
├── atoms/        # Badge, Button, ProgressBar, Tooltip
├── molecules/     # CourseCard, SearchInput, RoadmapPhaseItem, FailurePointItem, ResourceLink
├── organisms/     # Header, Sidebar, AtlasGrid, CourseDetailPanel, GlobalAdviceCard, PortalGate
├── templates/     # DashboardTemplate
├── three/         # CyberBackground (3D scene)
├── ui/            # GlassCard, MeshBackground
└── mobile/        # MobileHeader, BottomNavBar
```

API routes live under `src/app/api/subjects`. Testing is set up with **Jest** (unit) and **Playwright** (e2e, including mobile viewport projects).

## Getting started

```bash
cd Desktop/TOOL/emergent-atlas
npm install
npm run dev
```

Other scripts (run from the same directory):

```bash
npm run build          # production build
npm run test            # Jest unit tests with coverage
npm run test:e2e         # Playwright e2e tests
npm run test:mobile      # Playwright mobile-viewport projects
npm run lint
```

Deployment notes live in [`DEPLOYMENT_GUIDE_SIMPLE.md`](<./Desktop/TOOL/emergent-atlas/DEPLOYMENT_GUIDE_SIMPLE.md>), [`DEPLOYMENT_CHECKLIST.md`](<./Desktop/TOOL/emergent-atlas/DEPLOYMENT_CHECKLIST.md>), and [`FINAL_DEPLOYMENT_GUIDE.md`](<./Desktop/TOOL/emergent-atlas/FINAL_DEPLOYMENT_GUIDE.md>).

## Related project

This is the v2 rewrite of [`FAST-ROADMAP-v2`](https://github.com/T361/FAST-ROADMAP-v2), moving from a React (Vite) SPA to a Next.js 14 application with a "Zen Obsidian" UI direction.
