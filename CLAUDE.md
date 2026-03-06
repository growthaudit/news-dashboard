# CLAUDE.md — News Dashboard

This file provides guidance for AI assistants (Claude and others) working on the **news-dashboard** repository. It documents project structure, development workflows, conventions, and anything an assistant needs to work effectively in this codebase.

---

## Project Overview

**news-dashboard** is a web application for aggregating, displaying, and exploring news content. The repository is currently in its initial state — no application code has been committed yet.

- **Repository remote:** `http://local_proxy@127.0.0.1:31099/git/growthaudit/news-dashboard`
- **Active development branch:** `claude/claude-md-mlm58dvkmsruu8b6-5qJwf`

---

## Repository Status

> **Note:** As of 2026-03-06 this repository has no committed application code. When project files are added, this section should be updated to reflect the actual tech stack, directory structure, and dependencies.

---

## Expected Tech Stack (to be confirmed once scaffolded)

Common choices for a news dashboard — update this section once the project is initialized:

| Layer | Likely Technology |
|---|---|
| Framework | Next.js (React) or Vite + React |
| Language | TypeScript |
| Styling | Tailwind CSS or CSS Modules |
| State management | React Query / Zustand / Redux Toolkit |
| Testing | Vitest or Jest + React Testing Library |
| Linting | ESLint + Prettier |
| Package manager | npm or pnpm |

---

## Directory Structure

Once scaffolded, the expected layout is:

```
news-dashboard/
├── CLAUDE.md              # This file
├── README.md              # User-facing documentation
├── package.json
├── tsconfig.json
├── .env.example           # Template for required environment variables
├── .eslintrc.json
├── .prettierrc
├── public/                # Static assets
└── src/
    ├── app/               # Next.js app directory (or pages/)
    ├── components/        # Reusable UI components
    ├── features/          # Feature-scoped modules (feeds, search, etc.)
    ├── hooks/             # Custom React hooks
    ├── lib/               # Shared utilities and API clients
    ├── types/             # TypeScript type definitions
    └── __tests__/         # Test files mirroring src/ structure
```

Update this section as the actual structure is established.

---

## Development Workflow

### Setup

```bash
# Install dependencies
npm install          # or: pnpm install

# Copy env template and fill in values
cp .env.example .env.local

# Start dev server
npm run dev
```

### Common Scripts (update once package.json exists)

```bash
npm run dev          # Start development server
npm run build        # Production build
npm run lint         # Run ESLint
npm run format       # Run Prettier
npm run test         # Run tests
npm run test:watch   # Tests in watch mode
npm run typecheck    # TypeScript type checking
```

### Branch Strategy

- `main` — production-ready code; protected branch
- `claude/...` — AI-assisted feature branches (see naming below)
- Feature branches follow: `<type>/<short-description>`

**Branch naming:**
```
feature/add-source-filter
fix/broken-article-links
claude/claude-md-mlm58dvkmsruu8b6-5qJwf   ← current AI work branch
```

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add RSS feed aggregator
fix: correct date parsing for ISO timestamps
chore: update dependencies
docs: update CLAUDE.md with actual stack
refactor: extract ArticleCard into shared component
test: add unit tests for feed parser
```

- **Scope** is optional but encouraged: `feat(feeds): add pagination`
- Keep subject lines under 72 characters
- Use present tense ("add" not "added")

---

## Code Conventions

### TypeScript

- Strict mode enabled (`"strict": true` in tsconfig)
- Prefer `interface` over `type` for object shapes
- Avoid `any`; use `unknown` + type guards when type is uncertain
- Export types from a central `src/types/` barrel file where practical

### React Components

- Functional components only (no class components)
- Co-locate component-specific styles and tests with the component
- Name files with PascalCase for components: `ArticleCard.tsx`
- Name files with camelCase for hooks/utilities: `useFeed.ts`

### Styling

- Follow whatever CSS approach is configured (Tailwind classes or CSS Modules)
- No inline `style` props except for truly dynamic values
- Responsive-first design — mobile breakpoints before desktop overrides

### API / Data Fetching

- All external API calls go through `src/lib/` utilities — never call `fetch` directly in components
- Use React Query (or equivalent) for server state; keep component state for UI-only concerns
- Define response types explicitly; never trust raw API responses as `any`

### Error Handling

- Always handle loading and error states in data-fetching components
- Surface user-facing errors with meaningful messages, not raw error objects
- Log unexpected errors to the console in development; integrate an error reporting service in production

---

## Environment Variables

Document required variables in `.env.example`. Never commit secrets. Example:

```env
# News API key (required)
NEWS_API_KEY=

# Base URL for the application
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Optional: Analytics
NEXT_PUBLIC_ANALYTICS_ID=
```

---

## Testing

- Write tests for all non-trivial logic (utilities, hooks, API helpers)
- Use React Testing Library for component tests — test behavior, not implementation
- Aim for meaningful coverage, not 100% coverage for its own sake
- Tests live alongside source files in `__tests__/` directories or as `*.test.ts(x)` siblings

---

## AI Assistant Guidelines

When working in this codebase as an AI assistant:

1. **Read before editing.** Always read the relevant files before proposing changes. Do not guess at existing code.
2. **Keep changes focused.** Only modify what is necessary for the task. Avoid opportunistic refactors.
3. **Update this file.** If you make architectural decisions, add new conventions, or change the tech stack, update `CLAUDE.md` to reflect the new state.
4. **Branch discipline.** Work only on the designated branch. Never push to `main` without explicit instruction.
5. **Commit often with clear messages.** Small, atomic commits with descriptive messages are preferred over large, hard-to-review blobs.
6. **No secrets in code.** Never hardcode API keys, tokens, or credentials. Use environment variables.
7. **Verify before running commands.** For destructive commands (`rm -rf`, `git reset --hard`, force pushes), confirm with the user first.
8. **Ask when uncertain.** If the task is ambiguous or the right approach is unclear, ask rather than guess.

---

## Updating This File

This file should be kept current. Update it whenever:

- The tech stack or project structure changes
- New conventions are established
- New environment variables are required
- Testing or build processes change
- Onboarding steps change

---

*Last updated: 2026-03-06*
