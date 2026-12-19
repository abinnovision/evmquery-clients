# evmquery-clients

Public client libraries and integrations for
the [evmquery](https://evmquery.com) API — query EVM smart-contract state with
CEL expressions.

## Packages

| Package                                               | Description                      |
| ----------------------------------------------------- | -------------------------------- |
| [`n8n-nodes-evmquery`](./packages/n8n-nodes-evmquery) | n8n community node for evmquery. |

## Development

Tools are pinned in `.config/mise.toml`.

```bash
mise run setup-dev    # install dependencies and the git hooks
yarn build            # turbo build across all packages
yarn check            # lint + format check across all packages
yarn test-unit        # run unit tests
```

## License

Apache-2.0 — see [LICENSE.md](./LICENSE.md).
