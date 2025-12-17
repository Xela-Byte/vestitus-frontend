# AI Coding Agent Instructions for Vestitus Frontend

## Project Overview
**Vestitus Frontend** is a Next.js 16 application using React 19, TypeScript 5, and Tailwind CSS 4. This is an early-stage project with a minimal structure currently containing only the default template setup.

**Key Stack:**
- Next.js 16.0.10 (App Router) - Server & client components
- React 19.2.1
- TypeScript 5 (strict mode enabled)
- Tailwind CSS 4
- ESLint 9 with Next.js config

## Architecture & Structure
```
app/                    # Next.js App Router - all pages and layouts
├── layout.tsx         # Root layout with font setup and metadata
├── page.tsx           # Home page (currently boilerplate)
├── globals.css        # Global Tailwind styles
└── favicon.ico        # Site favicon

public/               # Static assets
eslint.config.mjs     # ESLint config using flat config format (v9)
tsconfig.json         # TypeScript strict mode configuration
next.config.ts        # Empty Next.js config (ready for extensions)
```

## Development Workflows

### Running & Building
```bash
npm run dev      # Start dev server (http://localhost:3000, auto-reload)
npm run build    # Production build
npm start        # Start production server
npm run lint     # Run ESLint checks
```

### Important Notes
- **Next.js App Router only** - All routing through `app/` directory, no `pages/` directory
- **TypeScript strict mode** - All files must pass strict type checking
- **Tailwind CSS 4** - Use class-based styling; config is minimal (defaults apply)
- **Auto-formatting**: ESLint uses Next.js config + TypeScript rules (enforce consistent patterns)

## Key Conventions & Patterns

### Component Structure
- Server Components by default in App Router (faster, no JS sent to client)
- Explicitly mark interactive components with `"use client"` directive when needed
- Export metadata for pages: `export const metadata: Metadata = { ... }`
- Use `next/image` for all images (automatic optimization)

### Styling
- **Tailwind-first** approach - inline classes, no separate CSS files except globals.css
- Dark mode support via `dark:` classes (see layout.tsx for setup)
- Responsive design using `sm:`, `md:`, `lg:` breakpoints
- Current example: `"bg-white dark:bg-black"` for theme-aware backgrounds

### TypeScript
- Strict mode enforced - no implicit `any`
- Use `Readonly<>` wrapper for immutable props (see layout.tsx)
- Type imports: `import type { ComponentProps } from "react"`
- Generated types in `next-env.d.ts` (do not edit manually)

## Integration Points & Dependencies

### External Services
- Currently none configured; `next.config.ts` is empty and ready for extensions

### Build & Type Checking
- ESLint runs on save (configured with Next.js core-web-vitals + TypeScript)
- TypeScript compilation via Next.js build pipeline (emits no files, type-check only)
- Watch mode in dev maintains type safety automatically

## Common Tasks

### Adding a New Page
1. Create file: `app/section/page.tsx`
2. Export default component + optional metadata
3. Use relative navigation with `Link` from `next/link`

### Adding Client-Side Interactivity
1. Add `"use client"` at top of file
2. Import React hooks (`useState`, `useEffect`, etc.)
3. ESLint will catch invalid hook usage automatically

### Styling a Component
- Use Tailwind classes inline
- For theme consistency, reference `globals.css` font variables: `font-sans`, `font-mono`
- Test dark mode with browser dev tools: toggle `prefers-color-scheme`

## Debugging & Error Handling

- **Type errors**: Check `next-env.d.ts` is up-to-date; run `npm run build` to regenerate
- **Import errors**: Verify file extensions (`.tsx` for components, `.ts` for utilities)
- **Styling issues**: Inspect with browser DevTools; Tailwind classes apply directly
- **Build failures**: ESLint errors block production builds; run `npm run lint` to check

## Development Tips
- Keep components focused and composable
- Prefer Server Components for data fetching (built-in support in App Router)
- Use `React.ReactNode` type for children props (see layout.tsx pattern)
- The project is minimal - be prepared to establish new patterns as features are added
