# Changelog

## Unreleased

- Packages are public on GitHub Packages; setup needs only the `@groovepost` scope. Remove the retired `@danielmarkland` scope, update docs, examples and generated references to the latest releases (app-sdk 0.9.0, app-package 0.4.7, ui 0.3.20, app-native 0.2.2, cli 0.12.0, mcp 0.9.0).

- Release corrected CLI 0.9.13 design guidance: use the installed manifest for versions, describe supported hero/post layouts, and distinguish offline authoring archives from JSON import. Refresh the verified toolkit inventory, example pins and generated references.

- Refresh documentation, example and Pages workflows to current GitHub Actions releases.

- Patch DOMPurify in the countdown/controls examples, refresh compatible native transitives and document remaining dependency advisories.

- Consolidate site-design guidance and agent workflows in the SDK; add CLI/MCP and generated operation references.
- Refresh registry pins and example locks, validate native examples, correct released-feature status and restore documentation deployment checks.
- Update the documentation Vite override to patched 6.4.5.

- Document the opt-in Save Draft Submissions form policy and read-only administrator draft inspection.

- Pin examples and the package inventory to the verified November 3 toolkit publication, including app-native 0.1.0.

- Document client-safe form discovery and per-widget App Builder form selection, including explicit existing-composition migration.

- Document the released `@groovepost/app-sdk/operations` discovery entry point and removal of client-bound discovery; browser/native imports retain the lightweight typed runtime.

- Document the candidate ES-module extension contract, postal reference API, retired helpers and publication prerequisites; load tenant presentation settings in the native reference consumer.

- Replace connected-repository deployment guidance with single-file Development uploads and explicit package/layout promotion; remove the obsolete GroovePost build workflow. Toolkit packages are published; hosted cutover remains pending.

### Changed

- Consolidated consumer documentation from the platform: onboarding, environment/authentication, widget authoring, data/forms, email/services, commerce, advertising and site design/transfer. Corrected retired workflow guidance and preserved published-version boundaries.

### Changed

- Align package inventory and example pins with the verified production SDK release; document released CLI changelog scaffolding.

### Added

- App changelog maintenance and repository release milestone guidance.
  — developer documentation v1

- Document the six existing SDK/tooling packages and verified registry versions.
- Add installation, architecture, theming, sessions/data, hosted app and tooling guides.
- Distinguish candidate commerce/widget APIs and planned component overrides.
- Add standalone REST, hosted-screen and themed React examples.
- Add documentation CI, opt-in authenticated example smoke and manual Pages deployment.

This entry does not announce an SDK 1.0 release or npmjs availability.

## SDK package publication

- Update verified GitHub Packages inventory and independent examples to the new releases.
- Document released widget/layout APIs and keep hosted Shopify acceptance separate.
- Deploy documentation automatically after main changes.
