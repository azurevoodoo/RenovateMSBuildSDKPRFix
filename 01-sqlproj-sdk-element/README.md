# Scenario: Sdk element in sqlproj

Typical SSDT layout: SDK is declared as a child element, not `Project Sdk="..."`.

**File:** `Database.sqlproj`

**Expected Renovate dep:**

- `depName`: `Microsoft.Build.Sql`
- `depType`: `msbuild-sdk`
- `currentValue`: `0.1.19-preview`
- `versioning`: `semver` (valid semver pin; non-standard NuGet strings fall back to `semver-coerced`)

**Expected update:** major bump to `2.2.0` (or newer) on nuget.org.

**PR branch:** `renovate/microsoft.build.sql-2.x`
