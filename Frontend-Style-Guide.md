## Code Style

The style guide for this project is based on the standards enforced by **Oxlint**, **ESLint** and **Prettier** — there is no separate hand-written style manual to keep in sync with the code.

- **Oxlint** is a fast Rust-based linter that runs first and catches the bulk of common issues.
- **ESLint** (with **eslint-plugin-vue**) runs after Oxlint and adds the Vue-3/SFC-specific rules Oxlint doesn't cover.
- **Prettier** is an opinionated code formatter that automatically formats the code to ensure a consistent style across the project.

To apply this guide, run the following commands before each commit:

### Oxlint
```bash
npm run lint:oxlint
```

### ESLint
```bash
npm run lint:eslint
```

### Prettier
```bash
npm run format
```

> `npm run lint` runs both linters together (`lint:oxlint` then `lint:eslint`), each with `--fix`.
