# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

- `npm run dev` - Start development server with Turbopack (runs on http://localhost:3000)
- `npm run build` - Build the application for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint to check code quality

## Project Architecture

This is a Next.js 15 application using the App Router with TypeScript and Tailwind CSS. The project follows modern React patterns with:

### Key Technologies
- **Next.js 15** with App Router and Turbopack for fast development
- **React 19** with TypeScript for type safety
- **Tailwind CSS v4** for styling with custom CSS variables
- **shadcn/ui** components configured (see components.json)
- **Lucide React** for icons

### Project Structure
- `app/` - Next.js App Router pages and layouts
  - `layout.tsx` - Root layout with Geist fonts
  - `page.tsx` - Homepage component
  - `globals.css` - Global styles and Tailwind imports
- `lib/utils.ts` - Utility functions including `cn()` for className merging
- `components.json` - shadcn/ui configuration with aliases set up

### Component Patterns
- Uses shadcn/ui "new-york" style with RSC support
- Import aliases configured: `@/components`, `@/lib`, `@/hooks`, etc.
- `cn()` utility function combines clsx and tailwind-merge for conditional styling

### Styling
- Tailwind CSS with CSS variables enabled
- Neutral base color scheme
- Dark mode support built into components
- Geist Sans and Geist Mono fonts loaded via next/font