# Copilot Instructions - Full Stack McDonald's

## Project Overview

**Fullstack McDonald's** is a Next.js 15 full-stack application with TypeScript, Prisma ORM, and PostgreSQL. It's being built as a restaurant management/ordering platform with support for multiple restaurants, menu categories, and (implied) menu items.

### Tech Stack
- **Frontend**: Next.js 15 (App Router), React 19, Tailwind CSS, TypeScript
- **Backend**: Next.js API routes, Prisma 6.2.1
- **Database**: PostgreSQL (via Prisma)
- **Styling**: Tailwind CSS 3.4.1 with custom CSS variables
- **Dev Tools**: ESLint (Next.js config), TypeScript strict mode, PostCSS

## Architecture & Key Patterns

### Database Schema (Prisma)
Located in [prisma/schema.prisma](../prisma/schema.prisma):
- **Restaurante** model: Core restaurant entity (uuid id, name, slug, description, avatar/cover images, timestamps)
- **MenuCategory** model: Categories within restaurants (incomplete - has missing field definitions)
  - ⚠️ **Known Issue**: Schema has incomplete definitions (missing `restaurantId`, incomplete relation field `ret`)

When adding new models, follow the pattern:
- Use `uuid()` for IDs with `@default(uuid())`
- Include `createdAt` with `@default(now())` and `updateAt` with `@updatedAt` directives
- Use descriptive field names and proper relationships with `@relation`

### Next.js App Structure
[src/app/](../src/app/) directory uses Next.js 13+ App Router:
- `layout.tsx`: Root layout with Geist font configuration and metadata
- `page.tsx`: Home page (currently bootstrap template)
- `globals.css`: Global styles imported in layout

When creating new pages/routes:
- Use file-based routing in `src/app/` directory
- Export `metadata` from layouts for SEO
- Use server components by default; add `'use client'` only when needed (client state, hooks)

### Styling Convention
- **Tailwind CSS** is primary styling approach
- CSS variables defined in `globals.css` for theme values (--background, --foreground)
- Path alias `@/*` resolves to `src/*` for cleaner imports

## Development Workflows

### Getting Started
```bash
npm install
npm run dev      # Start development server (port 3000)
```

### Building & Running
```bash
npm run build    # Production build
npm start        # Run production build
npm run lint     # ESLint check
```

### Database Setup
- Configure `DATABASE_URL` in `.env` (PostgreSQL connection string)
- Prisma schema in `prisma/schema.prisma`
- Run migrations (command not shown - likely `npx prisma migrate dev`)

## Critical Patterns & Conventions

### TypeScript
- **Strict mode enabled** - all type safety features are on
- Use explicit return types for exported functions
- Use `type` for type aliases, `interface` for extendable contracts
- Path alias example: `import Component from '@/components/Component'`

### Component Structure
- Prefer functional server components in `src/app/`
- Use directory-based route grouping for organization
- Metadata exports for pages needing custom SEO/titles

### Prisma Usage
- Always define relations bidirectionally where needed
- Fix incomplete schema before running migrations
- Use meaningful model names (PascalCase)
- Include proper timestamps for audit trails

## Common Tasks

### Adding a New Page
1. Create file in `src/app/` following Next.js routing convention
2. Export React component as default export
3. Export `metadata` if SEO needed
4. Use Tailwind classes for styling

### Adding a Database Model
1. Define model in `prisma/schema.prisma` following existing patterns
2. Include proper relationships and timestamps
3. Run `npx prisma migrate dev` (or appropriate migration command)
4. Regenerate Prisma client (`npm run prisma:generate` if script exists)

### API Routes
- Create routes in `src/app/api/` using Next.js API route convention
- Use TypeScript for type safety
- Prisma client available via `import { prisma } from '@/lib/prisma'` (if centralized - verify setup)

## Important Notes

- **Schema needs fixing**: MenuCategory model has incomplete relation definition - address before deployment
- **No client-side state library visible**: If needed, discuss Next.js Server Components approach first
- **ESLint configured for Next.js**: Respect linting rules; avoid overriding
- **Fonts optimized via next/font**: Use for custom fonts (already configured with Geist)

## References

- [Next.js 15 Docs](https://nextjs.org/docs)
- [Prisma Docs](https://www.prisma.io/docs/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
