# Programming Rules

These are the essential rules every team member must follow when coding on the Vue.js project. The architect (Tomás) will review every push against these rules; a push that doesn't comply will be pointed back to this page and may be reverted.

## General rules

- Every code identifier (variables, functions, classes, components) is written in **English**. Text visible to the user (labels, messages, buttons) is written in **Spanish**.
- Every function or method must document its parameter types and return value with **JSDoc**.
- Every environment variable (URLs, keys, flags) is defined in an `.env` file and accessed via `import.meta.env` — never hardcoded in the code.
- Apply **DRY** (Don't Repeat Yourself) and **ETC** (Easier To Change) principles: before copy-pasting code, evaluate whether it's worth extracting a reusable component, function, or service.
- No commit may break the build (`npm run build`) or fail the linter (see [[Programming Style Guide]]).

## Rules for routes (`src/router`)

- Every route must be associated with a view (`src/views`), never directly with a reusable component.
- The `name` of each route must match the name of the view file it represents.
- Routes that require an active session must declare `meta: { requiresAuth: true }`.
- Admin-only routes must additionally declare `meta: { requiresAdmin: true }`.
- Session and role checks happen only in the Route Guard (`router.beforeEach`) — no view validates the session on its own.

## Rules for views (`src/views`)

- Every view must be defined as a **Single File Component (SFC)** `.vue`.
- The file name is in PascalCase and ends in `View` (example: `ProjectsView.vue`, `LoginView.vue`).
- A view does not access `localStorage` directly; all of that logic is delegated to a service.
- If a view starts accumulating complex or repeated UI logic, that logic is extracted into a reusable component.

## Rules for components (`src/components`)

- The file name is in PascalCase (example: `DataTable.vue`, `ChartWidget.vue`, `FilterSelect.vue`).
- A component receives data only via `props` and communicates changes via `emits` — it never mutates its parent component's state directly.
- Every `prop` must declare a type, and when applicable, `default` and `required`.
- A reusable component does not import services or access LocalStorage directly: all of that information arrives from outside via props.

## Rules for services (`src/services`)

- All LocalStorage access logic (create, read, update, delete) lives exclusively in the services layer. No view or component calls `localStorage` directly.
- Each domain entity has its own service file (example: `projectService.ts`, `taskService.ts`, `authService.ts`).
- A service also implements the derived/computed logic assigned to each class in the class diagram (example: `SprintService.calculateVelocity(sprint)`, `ProjectService.getOverallProgress(project)`), since interfaces hold no methods of their own.
- Keys used in LocalStorage are defined as centralized constants, never as loose strings repeated throughout the code.
- A service does not import Vue components or manipulate the DOM.

## Rules for interfaces (`src/interfaces`)

- Every entity defined in the project's class diagram is implemented as a TypeScript `interface` in this folder (example: `ProjectInterface.ts`, `TaskInterface.ts`).
- An interface describes only the shape of the data; it contains no domain methods, no persistence logic, and no UI logic.
- Derived or computed values from the class diagram (its methods, e.g. `getOverallProgress()`, `calculateVelocity()`) are implemented as functions in the corresponding service, not as methods on the interface.
- File name in PascalCase, ending in `Interface` (example: `ProjectInterface.ts`, `SprintInterface.ts`).

## Rules for utilities (`src/utils`)

- Only pure, reusable functions that don't depend on Vue state, a store, or LocalStorage go here (example: date formatting, generic validations, calculations).
- Each file groups utilities from the same domain (example: `dateUtils.ts`, `validationUtils.ts`).
- A utility function does not import components, services, or stores. If it needs any of those dependencies, it doesn't belong in this folder.
- Same as with services, every function documents its parameters and return value with JSDoc.

## Rules for global state (`src/stores` — Pinia)

- State shared across views (user session, active filters, etc.) is handled in a Pinia store — never in loose global variables.
- Each store has a clear, well-defined responsibility (example: `authStore`, `projectStore`).

## Naming conventions

| Element | Convention | Example |
|---|---|---|
| Components and views | PascalCase | `TaskCard.vue`, `DashboardView.vue` |
| Variables and functions | camelCase | `getProjectById` |
| Global constants | UPPER_SNAKE_CASE | `STORAGE_KEY_PROJECTS` |
| Service files | camelCase + `Service` | `taskService.ts` |
| Interface files | PascalCase + `Interface` | `ProjectInterface.ts` |

## Version control

- Changes to `develop` are proposed as a Pull Request, never pushed straight to the branch, so the architect has a place to review and leave feedback.
- The architect (Tomás) audits every Pull Request against these rules and the [[Programming Style Guide]] before merging: approved PRs are merged, rejected ones get feedback explaining what to fix.
- Commit messages are descriptive and written in the imperative mood (example: `Add task CRUD`, not `changes` or `fix`).
- If a commit doesn't follow these rules or those in [[Programming Style Guide]], the architect may reject the PR (or revert an already-merged commit) and point the team member back to this documentation.
