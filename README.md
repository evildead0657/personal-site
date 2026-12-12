# Personal Site & Portfolio

[![Live Site](https://img.shields.io/badge/Live-Vercel-black?style=flat-square&logo=vercel)](https://personal-site-sigma-ivory.vercel.app)
[![Built with Astro](https://img.shields.io/badge/Built%20with-Astro-BC52EE?style=flat-square&logo=astro)](https://astro.build)

Personal blog, portfolio, and project showcase built with **Astro** and deployed on **Vercel**.

## Architecture

- **Private Backend (`private/`):** Unpublished drafts, project roadmaps, and personal notes (excluded from public builds).
- **Public Frontend (`src/`):** Home, About, Articles, Projects, Contact, and Privacy Policy with interactive canvas/hover effects.
- **WordPress Sync (`wordpress-public/` + `.github/workflows/sync-wordpress.yml`):** Optional automated publishing pipeline to WordPress via REST API.

## Commands

```bash
pnpm install
pnpm dev      # Start local dev server
pnpm build    # Build static site to dist/
```
