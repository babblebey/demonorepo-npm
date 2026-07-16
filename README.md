# demonorepo-npm

An npm monorepo demo for testing [monorepo-semantic-release](https://github.com/babblebey/monorepo-semantic-release).

## Packages

| Package | Description | Local Dependencies |
|---|---|---|
| [`@demonorepo-npm/utils`](./packages/utils) | Shared utility functions | — |
| [`@demonorepo-npm/config`](./packages/config) | Shared configuration | — |
| [`@demonorepo-npm/core`](./packages/core) | Core library | `utils` |
| [`@demonorepo-npm/cli`](./packages/cli) | CLI tool | `core`, `utils` |

## Dependency Graph

```
utils ◄── core ◄── cli
               ▲
utils ──────────┘

config  (standalone)
```

## Getting Started

```bash
# Install dependencies
npm install

# Run tests across all packages
npm run test

# Build all packages
npm run build
```

## Requirements

- Node.js ≥ 18
- npm ≥ 8