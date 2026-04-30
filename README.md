# nx-catalog-affected-repro

Reproduction of `projectsAffectedByDependencyUpdates: "auto"` missing affected projects when a pnpm catalog entry's **specifier** changes but the **resolved version** stays the same.

## Setup

```
pnpm-workspace.yaml  -- defines `catalog: { lodash: ^4.17.21 }`
apps/app1            -- uses `"lodash": "catalog:"` 
apps/app2            -- uses `"lodash": "4.17.21"` (direct pin, not catalog)
nx.json              -- projectsAffectedByDependencyUpdates: "auto"
```

## Reproduce

```bash
pnpm install
git add -A && git commit -m "baseline"

# Change catalog specifier from pinned to range (same resolved version)
sed -i 's/lodash: 4.17.21/lodash: ^4.17.21/' pnpm-workspace.yaml
pnpm install

# pnpm-lock.yaml diff: ONLY catalogs.default.lodash.specifier changes
# importers.apps/app1 is UNCHANGED (still version: 4.17.21)
git diff pnpm-lock.yaml

# Bug: nx returns [] — app1 should be affected
./node_modules/.bin/nx show projects --affected --uncommitted
```

Expected: `["@repro/app1"]`  
Actual:   `[]`

## Root Cause

`packages/js/src/plugins/project-graph/affected/lock-file-changes.ts` only checks `change.path[0] === 'importers'`. When the resolved version doesn't change, only `catalogs.default.<pkg>.specifier` changes in the lockfile — `importers` is identical, so 0 projects are detected.

## Fix

When `change.path[0] === 'catalogs'`, record the changed packages. After the diff loop, read the current lockfile's `importers` section and mark any importer whose dep has `specifier: 'catalog:'` (or `catalog:<name>`) for a changed package.

See the PR for the TypeScript fix.
