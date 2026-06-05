# Scenario: Sdk element in csproj

SDK declared as `<Sdk Name="..." Version="..." />` under `<Project>` (not the `Project Sdk` attribute form).

**File:** `Sample.csproj`

**Expected Renovate dep:**

- `depName`: `Microsoft.Build.NoTargets`
- `depType`: `msbuild-sdk`
- `currentValue`: `3.4.0`
- `versioning`: `semver`

**Expected update:** minor bump to `3.7.134` (or newer) on nuget.org.

**PR branch:** `renovate/microsoft.build.notargets-3.x` (grouped with scenarios 03–04)
