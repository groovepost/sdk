# Getting started

## Requirements

Use Node 22+ and npm. Have a Groovepost tenant and the configured API origin.

## Configure the registry

GroovePost packages are public on GitHub Packages under one scope. Add this `.npmrc` to your app:

```ini
@groovepost:registry=https://npm.pkg.github.com
```

GitHub Packages asks every npm client for a token, even for public packages. Create a
GitHub personal access token (classic) with only `read:packages`, then sign in once:

```sh
npm login --scope=@groovepost --auth-type=legacy --registry=https://npm.pkg.github.com
```

Use your GitHub username and the token as the password. Keep the token out of repository files.

## Install the SDK

```sh
npm install @groovepost/app-sdk
```

See [packages](./packages.md) for the other packages. The SDK is ESM and ships declarations.

## Make a call

```ts
import { createGroovePostClient } from "@groovepost/app-sdk";
const api = createGroovePostClient({
  apiUrl: configuredApiUrl, // includes /api/v1
  tenantSlug: configuredTenant,
  environment: "development",
});
const session = await api.createCustomerSession();
```

API URL and tenant values come from your environment configuration. There is no
production-domain fallback. Creating a session needs a reachable configured
platform and may require anti-abuse configuration. Persist the returned customer
capability appropriately for your application. See [sessions](./data-and-sessions.md).

For an offline first run, use the [REST example](./examples.md). It injects a
fixture fetch and verifies request scoping without writing tenant data.

## Build and upload an app

Follow [local packages and promotion](app-packages.md): build locally, verify and upload one archive to Development. Import layout defaults explicitly, publish and test before promoting the exact package and published layout to Production. No repository connection or custom workflow is required. Publication and hosted acceptance are separate prerequisites.
