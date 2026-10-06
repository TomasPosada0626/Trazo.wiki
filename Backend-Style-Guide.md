## Code Style

The style guide for the backend is based on the standards enforced by **Oxlint** and **Prettier** — the same tooling philosophy as the frontend, with no separate hand-written manual to keep in sync with the code.

- **Oxlint** (type-aware) is a fast, Rust-based linter — it catches correctness and type-related issues directly against the TypeScript compiler.
- **Prettier** is an opinionated code formatter (single quotes, trailing commas) that keeps a consistent style across the project.

> Run these commands from inside the `backend/` directory.

To apply this guide, run the following commands before each commit:

### Oxlint
```bash
npm run lint
```

### Prettier
```bash
npm run format
```

> `npm run test` and `npm run test:e2e` aren't a style check, but a broken test suite blocks a Pull Request the same way a failing lint does — see [[Backend Programming Rules]].
