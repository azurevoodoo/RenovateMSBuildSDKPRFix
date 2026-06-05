# Scenario: Import Sdk element

SDK referenced on an `<Import>` element with `Sdk` and `Version` attributes.

**File:** `Sample.csproj`

**Expected Renovate dep:**

- `depName`: `Microsoft.Build.NoTargets`
- `depType`: `msbuild-sdk`
- `currentValue`: `3.4.0`
- `versioning`: `semver`

**Expected update:** minor bump to `3.7.134` (or newer) on nuget.org.

**PR branch:** `renovate/microsoft.build.notargets-3.x` (grouped with scenarios 02–03)
