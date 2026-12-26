# Devin Davis — Personal Site

Source for [devdeveloper.ca](https://devdeveloper.ca): a bilingual (EN/FR) Gatsby 5 portfolio with MDX blog posts, project showcases, a book list, and a wallet-connect/Web3 playground. The repo is a `pnpm` workspace monorepo that also hosts a small Hardhat smart-contract package.

## Workspace Layout

```
.
├── apps/
│   └── web/                  # Gatsby 5 site (TypeScript, Theme UI, MDX)
│       ├── content/
│       │   ├── blog/         # 29 .md/.mdx posts (+ assets/)
│       │   ├── projects/     # 14 .mdx case studies (+ assets/)
│       │   ├── tech_logos/   # Logos referenced from project frontmatter
│       │   ├── resumes/      # regular-resume.md
│       │   └── books.json    # Reading list
│       ├── locales/
│       │   ├── en/           # i18next namespaces (common, navigation, one per page)
│       │   └── fr/           # Matching French translations
│       ├── src/
│       │   ├── pages/        # File-based routes (index, about, blog, posts,
│       │   │                 #   projects, contact, climbing, 404)
│       │   ├── templates/    # BlogPostPage, ProjectPage, CategoryPage
│       │   ├── components/   # about, blog, contact, landing, layout, projects,
│       │   │                 #   ui, web3
│       │   ├── hooks/        # use-nav-links, use-external-nav-links, use-toast, …
│       │   ├── theme/        # Theme UI tokens + component variants
│       │   ├── config/       # wagmi/RainbowKit setup (hardhat + sepolia)
│       │   ├── types/        # Shared TypeScript types
│       │   ├── css/          # reset, fonts, prismjs
│       │   └── short-codes.ts # MDX components (Citation, Collapsible, …)
│       ├── e2e/              # Playwright specs + visual snapshots
│       ├── netlify/functions/deploy-status.ts
│       ├── gatsby-config.ts  # Site metadata + plugins
│       ├── gatsby-node.ts    # Programmatic pages, schema, webpack tweaks
│       └── gatsby-browser.tsx
├── packages/
│   └── contracts/            # Hardhat 3 + OpenZeppelin 5 (Solidity 0.8.28)
│       ├── contracts/Guestbook.sol   # Learning-canvas stub
│       └── test/Guestbook.test.js
├── docs/                     # ARCHITECTURE.md, COMPONENT_PATTERNS.md, CONTENT_STRUCTURE.md
├── AGENTS.md                 # Verification commands + workflow constraints for agents
└── CLAUDE.md                 # Monorepo + i18n conventions
```

## Prerequisites

- **Node.js 22** (pinned in `.nvmrc` / `.node-version`; Netlify builds on 22)
- **pnpm 12** (`packageManager` field pins `pnpm@12.11.2` — run `corepack enable` if needed)

## Quick Start

```bash
pnpm install
pnpm develop        # http://localhost:8000
```

Production build and preview:

```bash
pnpm build
pnpm serve
```

## Root Scripts

All commands are run from the repository root; they fan out to the relevant workspace package.

| Command | Description |
| --- | --- |
| `pnpm develop` / `pnpm start` | Gatsby dev server for `apps/web` |
| `pnpm build` | Production Gatsby build |
| `pnpm serve` | Serve the built site |
| `pnpm clean` | Clear Gatsby cache and `public/` |
| `pnpm typecheck` | `tsc --noEmit` for `apps/web` |
| `pnpm test` | Jest unit tests (`apps/web`) |
| `pnpm test <path>` | Run a single Jest test file; path is relative to `apps/web`, e.g. `pnpm test src/components/projects/ProjectCard.test.tsx` |
| `pnpm test:e2e` | Playwright end-to-end tests (Chromium, Firefox, WebKit) |
| `pnpm build:contracts` | Compile Solidity contracts |
| `pnpm test:contracts` | Hardhat contract tests |
| `pnpm biome:lint` | Biome lint + format check across the monorepo |
| `pnpm biome:fix` | Apply Biome fixes |

For sub-package specific scripts, prefer `pnpm --filter <package> <script>` over `cd`-ing into the package.

## Content Authoring

### Blog Posts

Add `.md` / `.mdx` files to `apps/web/content/blog/`:

```yaml
---
title: "Post Title"
date: "2025-02-14T15:13:45.129Z"
category: "mind"
draft: false
thumbnail: "assets/thumbnail.png"   # resolved relative to the file
keywords: "some, keywords"
---
```

- Drafts (`draft: true`) are excluded from page generation, category pages, and the feed.
- The slug is derived from the file path; set a `path` frontmatter field to override it.
- Each post gets a page at `/blog/{slug}` via `BlogPostPage.tsx`; categories get `/blog/{category}` via `CategoryPage.tsx`.
- Posts can use the MDX components registered in `src/short-codes.ts` (`Citation`, `Collapsible`, `ImageWrapper`, `Reference`, `ReferenceList`, `ExternalLink`).

### Projects

Add `.mdx` files to `apps/web/content/projects/`:

```yaml
---
title: "Project Name"
draft: false
githubURL: "https://github.com/owner/repo"
image1: "assets/project-1.png"
image2: "assets/project-2.png"
image3: "assets/project-3.png"
technologies:
  - name: "Azure"
    category: "cloud"
    image: "../tech_logos/azure.png"
---
```

- Images are resolved via `@fileByRelativePath` (schema in `gatsby-node.ts`); up to `image5`.
- When `githubURL` is present, the latest 5 commits are fetched from the GitHub API **at build time** and rendered by `CommitLog`.
- Projects render at `/projects/{slug}` via `ProjectPage.tsx`.

### Reading List

Edit `apps/web/content/books.json` — an array of `{ "title", "author", "cover_image" }` entries. Covers are matched by filename (minus extension) against the images in `apps/web/static/assets/book-covers/`. The list is rendered on the index page.

### Internationalization

The site ships English and French. Any user-visible string must exist in both `apps/web/locales/en/` and `apps/web/locales/fr/`:

- Use `useTranslation("<namespace>")` from `gatsby-plugin-react-i18next` and `t()` calls — no hardcoded copy.
- Internal links must use `Link` from `gatsby-plugin-react-i18next` so the `/fr/` prefix is preserved.
- Shared copy goes in `common.json`; page-specific copy in the page namespace (e.g. `projects.json`).

## Environment Variables

`gatsby-config.ts` loads `.env.${NODE_ENV}` via `dotenv`. Create files in `apps/web/` (e.g. `apps/web/.env.development`, `apps/web/.env.production`) — environment files are git-ignored.

| Variable | Purpose |
| --- | --- |
| `GATSBY_WALLETCONNECT_PROJECT_ID` | WalletConnect project ID for RainbowKit (falls back to a placeholder) |
| `NETLIFY_SITE_ID` | Used by `netlify/functions/deploy-status.ts` |
| `NETLIFY_API_TOKEN` | Netlify API token for the deploy-status function |

## Testing

- **Unit tests:** Jest + React Testing Library, colocated as `*.test.ts(x)` under `apps/web/src`. Config in `apps/web/jest.config.js`.
- **End-to-end:** Playwright specs in `apps/web/e2e/`, covering home, about, blog, projects, contact, and navigation, plus a hero screenshot snapshot. `playwright.config.ts` starts `pnpm develop` locally (port 8000) and `pnpm serve` in CI (port 9000).
- **Contracts:** Hardhat Mocha tests in `packages/contracts/test/`.

CI (`.github/workflows/playwright.yml`) installs dependencies, builds the Gatsby site, runs the Playwright suite on push/PR to `main`/`master`, and uploads the report artifact.

## Code Style

- **Biome** handles both linting and formatting (`biome.json`): 2-space indent, double quotes, semicolons, organized imports, `noUnusedImports`/`noUnusedVariables` as errors.
- **Husky + lint-staged** run `biome check --write` on staged JS/JSX/TS/TSX/CSS/JSON files pre-commit.
- TypeScript is strict (`apps/web/tsconfig.json`), with `jsxImportSource: "theme-ui"`.

## Deployment

Configured for Netlify (`netlify.toml`):

- Build command: `pnpm --filter web build`
- Publish directory: `apps/web/public`
- Functions directory: `apps/web/netlify/functions`
- Node version: 22

Pushing to the main branch triggers a deploy. Build-time plugin configuration in `gatsby-config.ts` adds a CSP, sitemap, web manifest, and RSS feed at `/rss.xml`.

## Tech Stack

- **Framework:** Gatsby 5 + React 18, TypeScript
- **Styling:** Theme UI (Tailwind preset), PrismJS, Font Awesome
- **Content:** MDX (`gatsby-plugin-mdx`) with `gatsby-remark-images`, `gatsby-remark-embed-video`, `gatsby-remark-responsive-iframe`
- **i18n:** `gatsby-plugin-react-i18next`
- **Web3:** wagmi + viem + RainbowKit + TanStack Query (Hardhat local chain and Sepolia)
- **Forms / charts:** react-hook-form + yup, recharts
- **Smart contracts:** Hardhat 3, Solidity 0.8.28, OpenZeppelin Contracts 5
- **Quality:** Biome, Husky, Jest, React Testing Library, Playwright
- **Hosting:** Netlify

## Further Reading

- `docs/ARCHITECTURE.md`, `docs/COMPONENT_PATTERNS.md`, `docs/CONTENT_STRUCTURE.md`
- `AGENTS.md` and `CLAUDE.md` for contributor/agent conventions and pre-approved verification commands
