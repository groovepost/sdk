# Packages and versions

All packages are public on GitHub Packages under the `@groovepost` scope. Setup is in
[getting started](getting-started.md). The table lists the latest published versions
(checked December 20, 2026); examples pin these versions through `versions.json`.

| Package                   | Version | Purpose                                                     |
| ------------------------- | ------- | ----------------------------------------------------------- |
| `@groovepost/app-sdk`     | 0.9.0   | REST client, hosted widgets, data/session operations        |
| `@groovepost/app-package` | 0.4.7   | Current app build contracts and tooling                     |
| `@groovepost/ui`          | 0.3.20  | Shared web controls, tenant theming and styles              |
| `@groovepost/app-native`  | 0.2.2   | Native tab/Post List rendering                              |
| `@groovepost/cli`         | 0.12.0  | Developer login, package upload/promotion and content tools |
| `@groovepost/mcp`         | 0.9.0   | Explicit REST-backed MCP tools                              |

Only the `@groovepost` scope is needed. `@groovepost/app-web` is a private application
package, not a public SDK dependency.

## Import boundaries

- REST and hosted definitions: `@groovepost/app-sdk`.
- Theme foundations: `@groovepost/ui`.
- React controls: `@groovepost/ui/web`.
- Control/font styles: `@groovepost/ui/controls.css`.
- CLI binary: `groovepost`; MCP binary: `groovepost-mcp`.

Do not import internal `src` paths or depend on private platform files.

## Forms image contract

The greenfield platform cleanup introduces the app-sdk 0.6.0 and CLI 0.9.0
contracts. Form submission responses expose `images`; direct clients use
`uploadImage` and `getImage`, hosted clients use `forms.uploadImage` and
`forms.image`, REST paths use `/images/{slot}`, and the CLI uses `image-upload`.
Attachments accept JPEG, PNG and WebP images and normalize them to JPEG.

Update and rebuild affected consumers together with the platform. Registry
installation and CI checks do not establish hosted customer-flow acceptance.

## Framework boundaries

The REST client is framework-independent. Hosted widgets and shared React controls
target the web. Native Expo apps use the separate app-native tab/Post List renderer;
shared web components are not React Native components. Upgrading a native app requires
checking that boundary as well as updating its package pins and explicit API origin.

The package runtime serves photo bytes through the authorized API. `getImage` returns an ArrayBuffer; hosted `forms.image` retains that same byte contract. Generic CLI/MCP operation adapters return `{mimeType,dataBase64}`. Storage endpoints and signed storage links are not exposed by these photo operations. These contracts are included in the package-only release above.

## Released toolkit

The table and versions.json record verified published packages. The configuration binding,
separate operation discovery entry point, optional logging and ES-module extension builds
are available in this package set. Hosted behavior still depends on the configured environment.

This release retires tab-types, defineTabType/createGroovePostApp and the UI root groovePostTheme export. Use canonical App Builder compositions, defineWidget, and tenant settings. Next.js is required only for Next-specific publishing UI entrypoints; basic extension controls do not require the Next peer.

## Dependency audit status

On November 27, 2026, `npm audit` reports no vulnerabilities in the documentation
build or REST example. The documentation build uses patched Vite 6.4.6. The countdown
and controls examples override DOMPurify to patch release 3.4.17, removing their
critical advisory; the native lockfile refresh removes its high-severity findings.

The published CLI/countdown and controls dependency trees still report high-severity
transitive advisories, while the native example retains moderate advisories. Affected
chains include publishing-core → Payload/Lexical, CLI → Vite, and app-package → Zod.
Further remediation requires reviewed changes and new releases from the owning package
repositories, followed by clean consumer installation and compatibility checks. This
update does not claim those packages are vulnerability-free or force incompatible upgrades.
Run `npm audit` in the exact example directory for current advisory details.
