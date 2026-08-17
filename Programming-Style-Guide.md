# Programming Style Guide

This project **does not define a manual style guide**. Instead, the team uses **ESLint** and **Prettier** to automatically standardize and format the code, avoiding subjective style debates and ensuring consistency across the three team members.

## ESLint

- Base configuration: recommended **ESLint** rules + **eslint-plugin-vue** (rules specific to Vue 3 / Single File Components).
- Catches code errors, bad practices, and structural issues before committing.
- Commands:
  - Check the code: `npm run lint`
  - Auto-fix what can be fixed: `npm run lint -- --fix`
- **Team rule:** no push to `develop` may contain ESLint errors. Warnings should be reviewed before requesting a review, but they don't block the push on their own.

## Prettier

- Automatically formats the code: indentation, quotes, semicolons, line length, etc.
- Configuration agreed on by the team:
  - Single quotes (`'`)
  - Semicolon at the end of every statement
  - 2-space indentation
  - Max line width: 100 characters
- Command: `npm run format`
- We recommend enabling **"Format on Save"** in the editor (VS Code + Prettier extension) so you don't have to run it manually.

## Recommended flow before every push

1. `npm run lint -- --fix`
2. `npm run format`
3. `npm run build` (verify the project builds without errors)
4. Commit with a descriptive message
5. Push to the corresponding branch

## Non-compliance

The architect (Tomás) reviews every commit and push from the team. If a push doesn't follow the ESLint/Prettier rules defined here, or the rules in [[Programming Rules]], it will be rejected or reverted, and the team member will be pointed back to this documentation before trying again.
