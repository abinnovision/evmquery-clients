# evmquery-clients - Development Guide

Public client libraries and integrations for the [evmquery](https://evmquery.com) API. Local n8n setup is in `docs/DEVELOPMENT.md`.

Issues for this repository live in the Linear team **abi software** (`ABIS`).

## Toolchain

`.config/mise.toml` is the only toolchain version pin. Yarn's version comes from `packageManager` in `package.json`. `mise run setup-dev` installs the dependencies and the git hooks.

[hk](https://hk.jdx.dev/) runs the git hooks (`.config/hk.pkl`): formatters and linters on pre-commit, conventional commit format on commit-msg. When a hook fails, fix the cause instead of skipping it.

`.yarnrc.yml` sets `npmMinimalAgeGate: 3d`, which blocks npm releases younger than three days. `@abinnovision/*` packages are exempt. Never lower or bypass the gate.

## Packages

Yarn 4 monorepo with Turbo orchestration. Names in parentheses are used for `turbo --filter`:

- `packages/sdk` (`@evmquery/sdk`) - TypeScript SDK generated from the OpenAPI spec, built with tsdown.
- `packages/react` (`@evmquery/react`) - React hooks on top of the SDK, built with tsdown.
- `packages/n8n-nodes-evmquery` (`n8n-nodes-evmquery`) - n8n community node.
- `packages/tsconfig` (`@internal/tsconfig`) - shared TypeScript configs.

## Commands

```bash
yarn build                    # Build all packages
yarn check                    # Format, sort and lint checks
yarn fix                      # Fix formatting, sorting and lint issues
yarn test-unit                # Unit tests, builds first
mise run setup-dev            # Install dependencies and git hooks
```

Releases run through [tallyrelease](https://github.com/abinnovision/tallyrelease) (`tallyrelease.yaml`). Commits follow the conventional commit format.
