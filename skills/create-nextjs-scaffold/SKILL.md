---
name: create-nextjs-scaffold
description: Use when the user wants to create a clean Next.js + React + Tailwind v4 + shadcn/ui scaffold from a project, or bootstrap a new project from the bundled scaffold zip. Triggers on phrases like "create scaffold", "reset to scaffold", "make a template", "clean project", or "new Next.js project".
---

# Create Next.js Scaffold

## Overview

Two ways to get a clean scaffold:

1. **From current project** — strip business code back to framework skeleton
2. **From bundled zip** — unzip the pre-built scaffold shipped alongside this SKILL.md

## From Current Project (strip down)

### What to delete

Everything directly under `components/` **except** `components/ui/` (that's shadcn/ui):

```bash
ls components/*.tsx components/*.ts 2>/dev/null
```

### What to reset

Overwrite `app/page.tsx` to:

```tsx
export default function Page() {
  return null
}
```

### Clean build artifacts

```bash
rm -rf node_modules .next
```

## From Bundled Zip (bootstrap new)

Unzip `nextjs-scaffold.zip` located in the same directory as this SKILL.md into the target project directory. No specific commands needed — just extract it.

## Keep vs Delete

| Keep | Delete |
|------|--------|
| `components/ui/` (shadcn) | `components/*.tsx` at root |
| `app/layout.tsx` | `app/page.tsx` content |
| `lib/` | `node_modules/` |
| `public/` | `.next/` |
| All config files | |
| `package.json` / lockfile | |

## Common Mistakes

- **Deleting `components/ui/`** — that's shadcn/ui, part of the scaffold. Only delete files directly under `components/`.
- **Deleting `lib/`** — typically contains `utils.ts` from shadcn init, needed.
- **Forgetting to reset `app/page.tsx` imports** — old imports reference deleted components; overwrite the entire file, don't edit.
