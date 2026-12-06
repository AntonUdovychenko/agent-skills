---
name: kmp-dependency-updates
description: Review and update Gradle dependencies in Kotlin Multiplatform and Compose Multiplatform projects. Use for recurring library refreshes, outdated dependency reports, targeted version bumps, and reviewing dependency bot updates across Android, iOS, Desktop/JVM, JS, and Wasm.
---

# Update Kotlin Multiplatform dependencies

Use repository instructions, build configuration, and CI to determine which versions move together and what evidence each target needs.

## Choose the scope

- For an audit, dry run, or upgrade plan, report candidates and tradeoffs with zero tracked file edits.
- For a routine refresh, apply compatible stable patch and minor library releases. Flag behavior-changing releases, potentially breaking `0.x` updates, major upgrades, and toolchain migrations separately. Follow the project's release-channel policy for dependencies already on a prerelease.
- For a named update, use the requested version or release channel when compatible. Include any required companion changes. If it requires a larger migration outside the request, give the exact requirement and continue with independent updates in scope.
- Review a dependency bot PR using its actual diff, selected versions, and CI. For routine refreshes, reuse the repository's bot or update reports for discovery when available. Avoid duplicating an open PR that already covers the same compatible group. Keep scheduling and remote actions within the user's request.

## Inventory and select

1. Read project instructions and CI. Map the affected source sets, target variants, build wrappers, and build roots. Check settings for included builds and separately built consumers. Locate version catalogs, plugin declarations, convention plugins, BOMs, constraints, locks, and verification metadata that govern the affected coordinates. A composite build can have its own Kotlin plugin pin.
2. Treat bot suggestions and update reports as candidates. Verify exact versions in the project's artifact repositories or Gradle Plugin Portal, and check upstream release notes for compatibility and migration steps. Confirm published Gradle variants for the targets that consume the dependency. A root multiplatform artifact or a successful JVM build alone cannot establish iOS or Wasm support. Use project-configured access for private artifact repositories.
3. Account for repository pins and bot rules. Check the reason for a pin against current upstream evidence before proposing its removal. For a remediation requested by the user, verify the fixed version against the advisory and the resolved graph. Prefer updating the dependency or BOM that brings in the affected artifact, and follow project policy for any temporary transitive constraint.
4. Group candidates by compatibility. Check the following where they apply:

   | Group | What to verify |
   | --- | --- |
   | Kotlin and compiler plugins | Coordinate Kotlin plugin pins across builds that share the toolchain. For Kotlin 2.x, match the Kotlin serialization and Compose compiler plugins to Kotlin where applied. Verify KSP, its processors, Kotlin/Native, Xcode, AGP, Gradle, and the build JDK against current upstream requirements. |
   | Compose and related libraries | Check Compose Multiplatform, Material, Android Compose BOMs, Skiko, and Compose-based libraries as a resolved set. Android and other targets can select different artifacts. Check JS and Wasm separately when both ship. |
   | Shared families and generators | Respect project-defined alignment for families shared across builds. Check runtime, compiler, and driver compatibility for libraries with code generation, such as Room with SQLite. |
   | Platform requirements | Check Android minimum SDK and compile SDK, Apple deployment targets, and any change to target coverage or supported toolchain. Treat product platform changes as separate scope unless already authorized. |

Use the [Kotlin Multiplatform compatibility guide](https://kotlinlang.org/docs/multiplatform/multiplatform-compatibility-guide.html), [Compose compatibility guide](https://kotlinlang.org/docs/multiplatform/compose-compatibility-and-versioning.html), [KSP release notes](https://github.com/google/ksp/releases), and [AGP release notes](https://developer.android.com/build/releases/gradle-plugin) when the relevant toolchain changes.

## Apply and verify

1. Record the existing diff and preserve it. Start with the smallest useful baseline check when upgrades affect the toolchain or an apparent build failure needs attribution. Apply one compatible group at a time. Update the existing source of each version and regenerate affected lock or verification files through the project's normal tooling. Review the generated diff before accepting it.
2. Use each build's wrapper from its own root and prefer the project's CI commands. Run focused compile and test tasks for the affected source sets and consuming builds. If task names are unclear, inspect the build and use `./gradlew tasks --all`. For changes to shared libraries or tooling, select checks for every affected target:

   | Target | Verification |
   | --- | --- |
   | Common metadata and JVM/Desktop | Compile common metadata and run the JVM or Desktop build and tests. Use packaging or a launch smoke test when the changed dependency ships native runtime libraries. |
   | Android | Compile or assemble a relevant variant and run its unit tests. Use a release or minified build for changes affecting packaging, R8, or consumer rules. |
   | iOS / Kotlin Native | Compile the affected targets, link a simulator or device binary as appropriate, and run the existing tests on a supported host. For an app consuming a framework, prefer the project's Xcode build when interop or framework linkage changes. |
   | JS / Wasm | Compile and link or bundle the affected executable. Run existing browser tests or smoke-check a bundle when the update affects runtime interop, rendering, or native web assets. |
   | Other Gradle builds | Run their relevant checks when they share a plugin pin, dependency family, or included build affected by the upgrade. |

3. Where a dependency conflict, BOM, pin, or advisory matters, confirm the selected version and selection reason on the affected compile or runtime configuration with Gradle's [dependencyInsight](https://docs.gradle.org/current/userguide/viewing_debugging_dependencies.html). For transitive fixes, verify the resolved version on every affected runtime classpath. Re-run the affected checks on the combined diff when multiple groups touch the same graph.
4. If a check regresses, isolate the cause and try the smallest in-scope fix or a verified compatible version. If it remains broken, undo only this run's changes for that group and continue with independent updates. When a host, SDK, artifact repository, or existing failure blocks verification, record the failed or unrun command and the pending CI check. Distinguish partial verification from a passing target.

## Report the result

Report old and new versions by group and build, with release or advisory links. Include skipped versions and reasons, exact commands and outcomes, and checks still pending. Distinguish applied changes, candidates awaiting a decision, and updates already covered by a bot PR. If nothing qualifies, report the scope reviewed and why no change was needed.
