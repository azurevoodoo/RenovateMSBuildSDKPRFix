# Scenario: PackageReference regression

Same file contains both:

1. **msbuild-sdk** — `<Sdk>` element (hybrid semver versioning; proposes SDK updates)
2. **nuget** — `<PackageReference>` (no `versioning` at extract; default NuGet range semantics at lookup)

Verifies the MSBuild SDK fix does not change ordinary NuGet package handling.

**File:** `Sample.sqlproj`

**Expected deps:**

| depName | depType | versioning at extract |
|---------|---------|------------------------|
| `Microsoft.Build.Sql` | `msbuild-sdk` | `semver` |
| `Microsoft.Data.SqlClient` | `nuget` | *(undefined)* |

**PR branch:** `renovate/microsoft.build.sql-2.x` (SDK only; PackageReference unchanged)
