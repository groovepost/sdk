# Troubleshooting

| Symptom                               | Check                                                                                      |
| ------------------------------------- | ------------------------------------------------------------------------------------------ |
| npm 401/403                           | npm login to GitHub Packages with a token that has read:packages                           |
| npm 404 for a Groovepost package      | `@groovepost` scope mapping in .npmrc and the package version                              |
| GitHub CLI is logged in but npm fails | npm package authentication is separate from gh authentication                              |
| Control styles/fonts are absent       | Import controls.css and use a bundler resolving its package imports/assets                 |
| Export missing                        | Check installed declarations and version; platform develop may contain unreleased APIs     |
| API redirects or HTML response        | Explicit API URL must end in /api/v1 and point at the intended deployment                  |
| Tenant operation denied               | Tenant/environment, customer/admin realm, manifest capabilities and REST permissions       |
| Entity write returns 409              | Reload/reconcile current version before retrying                                           |
| Dependencies fail in CI               | Configure a read:packages token and the `@groovepost` scope; commit the lockfile           |
| Production merge did not deploy       | Publish and test Development, then explicitly promote its package/layout                          |
| Cleanup failed                        | Retry output cleanup from Apps; current serving output stays protected            |

When opening an issue include OS, Node/package versions, sanitized configuration,
reproduction steps, and the error code/status. Omit tokens, customer data, private
URLs where sensitive, and private source. Local fixtures prove behavior only within
the fixture; they do not validate hosted SMS, Shopify, deployment or permissions.
