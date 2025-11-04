# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Astro-based site presenting David Ogilvy's "Divine Discontent" as an interactive book with chapter navigation. The site uses Astro's Content Collections for both blog posts and book chapters.

## Development Commands

- `npm run dev` - Start dev server at localhost:4321
- `npm run build` - Build production site to ./dist/
- `npm run preview` - Preview production build locally
- `npm run astro ...` - Run Astro CLI commands (e.g., `npm run astro check` for type checking)

## Architecture

### Content Collections

Two collections are defined in `src/content.config.ts`:

**Blog Collection:**
- **Content location**: `src/content/blog/` as `.md` or `.mdx` files
- **Schema**: Posts require `title`, `description`, `pubDate`, and optionally `updatedDate` and `heroImage`

**Book Collection:**
- **Content location**: `src/content/book/` as `.md` files containing 11 chapters of "Divine Discontent"
- **Schema**: Chapters require `title`, `chapter` (number), and optionally `description`
- **Structure**: 11 chapters organized sequentially (01-introduction through 11-appendix)
- **Usage**: Use `getCollection('book')` and sort by `chapter` number for sequential display

### Routing & Pages

**Book Routes:**
- **Table of contents**: `src/pages/book/index.astro` displays all chapters with "Start Reading" CTA
- **Dynamic chapter routes**: `src/pages/book/[...slug].astro` handles individual chapter pages with prev/next navigation
- **Homepage**: `src/pages/index.astro` introduces the book with link to table of contents

**Blog Routes:**
- **Dynamic blog routes**: `src/pages/blog/[...slug].astro` handles all blog post pages using `getStaticPaths()`
- **Blog listing**: `src/pages/blog/index.astro` displays all posts
- **RSS feed**: `src/pages/rss.xml.js` generates RSS feed from blog collection
- **Static pages**: `src/pages/about.astro`

### Layouts & Components

- **BookChapter layout**: `src/layouts/BookChapter.astro` provides book-like reading experience with:
  - Responsive design (mobile and desktop optimized)
  - Chapter number, title, and description display
  - Previous/Next navigation buttons at bottom
  - Link back to table of contents
  - Optimized typography for reading (line-height, spacing, blockquotes, tables)
- **BlogPost layout**: `src/layouts/BlogPost.astro` provides consistent structure for blog posts
- **Reusable components**: Header, Footer, BaseHead (SEO metadata), FormattedDate, HeaderLink
- **Global constants**: `src/consts.ts` contains `SITE_TITLE` and `SITE_DESCRIPTION`

### Configuration

- **Astro config**: `astro.config.mjs` configures MDX and sitemap integrations
- **TypeScript**: Uses strict mode (`astro/tsconfigs/strict`) with `strictNullChecks` enabled
- **Site URL**: Currently set to `https://example.com` in astro.config.mjs (update for production)

## Key Patterns

**Working with book chapters:**
1. Access chapters via `getCollection('book')` and sort by `chapter` number
2. For navigation, calculate previous/next chapters based on sorted array index
3. Render chapter content using `await render(chapter)` to get `Content` component
4. Pass chapter data plus navigation props to BookChapter layout
5. Chapter URLs follow pattern: `/book/{chapter.id}/` (e.g., `/book/01-introduction`)

**Working with blog posts:**
1. Access posts via `getCollection('blog')` from `astro:content`
2. Render post content using `await render(post)` to get `Content` component
3. Pass post data to BlogPost layout: `<BlogPost {...post.data}>`
4. Blog post URLs follow pattern: `/blog/{post.id}/`
