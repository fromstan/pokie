# Releasing POKIE

POKIE uses a local, single-maintainer release process. Packages are versioned independently and
only need a new release when that package itself changes. No CI is required.

## Version policy

- There is no shared-version requirement across `@fromstan/pokie-core`, `@fromstan/pokie-cli`,
  `@fromstan/pokie-studio` and `@fromstan/pokie`.
- Published `@fromstan/*` dependency ranges use caret ranges (`^`) so compatible fixes propagate
  without republishing every wrapper.
- Bump only the package that changed. Publishing the meta package is only necessary when its own
  dependency ranges or wrapper metadata change.

## Before publishing

Run the full checks in each repository:

```bash
# fromstan/pokie-core
npm ci
npm run check:full

# fromstan/pokie-cli
npm install
npm test
npm run build

# fromstan/pokie-studio
npm install
npm test
npm run typecheck
npm run build
npm run test:e2e   # requires the Playwright Chromium install
```

Core, CLI and Studio commit lockfiles. The CLI owns the Studio application/server layer; Studio depends on the CLI and contributes the browser UI.

All repositories consume published packages. When core changes, publish it first; compatible CLI and
Studio releases can then pick it up through their caret ranges without being rebuilt for every core
patch.

## Publish order

1. `@fromstan/pokie-core`
2. `@fromstan/pokie-cli` (depends on core)
3. `@fromstan/pokie-studio` (depends on core and the CLI)
4. `@fromstan/pokie`

```bash
npm publish --access public
```

The `prepack` script builds each package, so `dist/` does not need to be committed.

## Clean-install smoke test

Pack all four packages and install the meta tarball into an empty directory:

```bash
npm pack --pack-destination /tmp/pokie-release   # in each repository
mkdir -p /tmp/pokie-meta-smoke && cd /tmp/pokie-meta-smoke
cat > package.json <<'JSON'
{
  "private": true,
  "dependencies": {
    "@fromstan/pokie": "file:/tmp/pokie-release/fromstan-pokie-<version>.tgz"
  },
  "overrides": {
    "@fromstan/pokie-core": "file:/tmp/pokie-release/fromstan-pokie-core-<version>.tgz",
    "@fromstan/pokie-cli": "file:/tmp/pokie-release/fromstan-pokie-cli-<version>.tgz",
    "@fromstan/pokie-studio": "file:/tmp/pokie-release/fromstan-pokie-studio-<version>.tgz"
  }
}
JSON
npm install
node -e 'import("@fromstan/pokie").then(m => console.log(typeof m.VideoSlotSession))'
npx pokie --version
npx pokie init /tmp/pokie-meta-smoke/game --game-id smoke-slot --no-prepare
```

Start `npx pokie --no-open --port 0` and check the printed health URL before closing it.

## Rollback

If a package is bad, deprecate that exact version and publish a fixed patch in the same order:

```bash
npm deprecate @fromstan/pokie-core@<version> "broken release; use <fixed version>"
```

Do not move tags or delete published versions. The meta package can be rolled back independently by
deprecating it and publishing a version whose dependency ranges select the previous releases.
