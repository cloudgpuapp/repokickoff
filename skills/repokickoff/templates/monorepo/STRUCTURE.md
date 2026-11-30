# Monorepo structure

```text
apps/<app-name>/        Deployable applications
packages/<lib-name>/    Shared code
docs/                   Project documentation
```

- Apps may depend on packages. Packages never depend on apps.
- Add the workspace config for the chosen stack's package manager.
- Keep one lockfile at the root where the tooling supports it.
