# Scenario: global.json msbuild-sdks

Central SDK version pinning via `global.json` (alternative to per-project `<Sdk>` elements).

**Files:**

- `global.json` — pinned `Microsoft.Build.Sql` version
- `Sample.csproj` — ordinary project file (SDK version comes from global.json at build time)

**Expected Renovate dep** (from `global.json`):

- `depName`: `Microsoft.Build.Sql`
- `depType`: `msbuild-sdk`
- `currentValue`: `0.1.10-preview`
- `versioning`: `semver`

**Expected update:** major bump to `2.2.0` (or newer) on nuget.org.

**PR branch:** `renovate/microsoft.build.sql-2.x` (grouped with scenarios 01, 06)
