---
name: SocialSphere AI setup quirks
description: Non-obvious build and environment constraints for this project
---

## bcrypt build approval required

`bcrypt` has native bindings — pnpm will warn "Ignored build scripts: bcrypt" and the package won't work until you run `pnpm approve-builds` in the workspace root.

**Why:** Replit's pnpm sandboxes native build scripts by default for security.

**How to apply:** After `pnpm add bcrypt` in api-server, run `pnpm approve-builds` from the workspace root and select bcrypt.

## Stale lib declarations after schema changes

Adding new tables/exports to `lib/db` does NOT automatically update the compiled declarations that `artifacts/api-server` sees. You'll get TS2305 ("Module '@workspace/db' has no exported member X") even though the export exists in source.

**Why:** `lib/db` is a composite lib; leaf packages use its compiled `.d.ts` files.

**How to apply:** Run `pnpm run typecheck:libs` (or `tsc --build`) before running `pnpm --filter @workspace/api-server run typecheck` when you've changed any `lib/*` package.

## Drizzle dynamic query builder loses type narrowing

Assigning a conditional drizzle query to a variable (`let query = db.select()...`) and then reassigning with `.where(...)` loses type compatibility. TypeScript complains about mismatched `Omit<PgSelectBase...>` types.

**Why:** Drizzle's builder methods return progressively narrower types; reassignment breaks the chain type.

**How to apply:** Use ternary inline: `const posts = type ? await db.select()...where()... : await db.select()...`

## Seeding bcrypt hashes from bash

The code_execution sandbox cannot `import('bcrypt')` because it runs from the workspace root where bcrypt is installed only under `artifacts/api-server/`. Use bash instead:

```bash
cd /home/runner/workspace/artifacts/api-server && node --input-type=commonjs -e "const bcrypt = require('./node_modules/bcrypt'); bcrypt.hash('password123', 10).then(h => console.log(h));"
```
