# General Rules
### Language
- Everything is written in English — code identifiers (variables, functions, classes, components) as well as text visible to the user (labels, messages, buttons).
### Case
- Files are named in PascalCase, except where a rule below says otherwise (stores and seeders use lowercase; DTOs and interfaces use PascalCase plus a suffix).
- Variables and functions use camelCase.
### Imports
- External imports (`vue`, `vue-router`, third-party packages) go first.
- Internal imports (`@/...`) go after the external imports.
- A comment marks each block: `// external imports` / `// internal imports`.
- Imports are sorted alphabetically within each block.
### Typing
- Every function or method types its parameters and return value, documented with JSDoc.
- Every domain-related shape (interfaces, DTOs) is typed explicitly.
- Local variables that TypeScript can infer automatically are left untyped.
### Environment Variables
- Every environment variable (URLs, keys, flags) is defined in an `.env` file and accessed via `import.meta.env` — never hardcoded in the code.
### Ids
- Entity ids are plain incremental integers, assigned by the shared `nextId(items)` helper (`src/utils/id.ts`) — never `crypto.randomUUID()` or a hand-picked value. `shortId(prefix, id)` renders the display chip used in tables (`PRJ-01`, `TSK-03`, ...).
### Seeders
- Seeder files are named lowercase, entity name + `seeder` (example: `userseeder.ts`).
### File headers
- Write `// Author: <Full Name>` as the first line of every file you modify, crediting whoever originally wrote it — not whoever last touched it for a mechanical refactor.
### Functions
- A service's `static` methods never use the `public` keyword — TypeScript members are public by default.
- Apply **DRY** and **ETC**: before copy-pasting code, evaluate whether it's worth extracting a reusable component, function, or service.
- No commit may break the build (`npm run build`) or fail the linter (see [[Programming Style Guide]]).

# Routes
- Associate a view (`src/views`) to each route, never a bare component.
- Do not write business logic inside the routes file — session and role checks happen only in the `beforeEach` guard.
- Follow the same `meta` structure for all routes: `requiresAuth` for routes behind login, `requiresAdmin` for admin-only routes, `guestOnly` for `/login`.

# Services
- Use a service as the bridge between a store and a view or component — nothing else reads or writes a store's raw state directly.
- Each domain entity has its own service, a class with `static` methods, PascalCase file matching the class name exactly (example: `ProjectService.ts`, `AuthService.ts`).
- Use a DTO to modify the store when creating, updating, or logging in — never the raw entity.
- A service also implements the entity's derived/computed logic (example: `SprintService.calculateVelocity()`, `ProjectService.getOverallProgress()`), since interfaces hold no methods of their own.
- A service does not import Vue components or manipulate the DOM.

# DTOs
- A DTO describes the shape of data going *into* a service method, when it differs from the entity's own interface (example: `CreateProjectDTO = Omit<ProjectInterface, 'id' | 'createdAt' | 'memberIds'>`, since those fields are assigned by `ProjectService.create()`, not supplied by the form).
- An update DTO is typically `Partial<CreateXDTO>`, so a form can send only what changed.
- Not every DTO wraps create/update input: `LoginDTO = Pick<UserInterface, 'email' | 'password'>` describes `AuthService.login()`'s input the same way.
- File name in PascalCase, ending in `DTO` (example: `CreateProjectDTO.ts`, `LoginDTO.ts`).

# Stores
- Use Pinia for every store; a store holds one entity's data as a reactive array and nothing else — no logic, no persistence calls of its own.
- File name: entity name + `store`, lowercase (example: `userstore.ts`).
- State shared across views that isn't tied to a single entity (active filters, UI flags, etc.) also lives in a Pinia store — never in loose global variables.

# Interfaces
- Every entity in the class diagram is implemented as a TypeScript `interface` in `src/interfaces`.
- An interface describes only the shape of the data: no domain methods, no persistence logic, no UI logic.
- File name in PascalCase, ending in `Interface` (example: `ProjectInterface.ts`).

# Utilities
- Only pure, reusable functions that don't depend on Vue state, a store, or LocalStorage go in `src/utils` (example: date formatting, enum labels).
- A utility function does not import components, services, or stores.
- Same as services, every utility function documents its parameters and return value with JSDoc.

# Views
- Define every view as a Single File Component, file name in PascalCase ending in `View` (example: `LoginView.vue`, `ProjectsIndexView.vue`).
- The structure of the view files is: `<script setup>` then `<template>` — no `<style>` block; all styling is Tailwind utility classes. The one exception is theming a third-party component that ships its own CSS classes (example: vue-cal on the sprints screen): a scoped `<style>` block with `:deep()` is the only way to reach into markup Tailwind utility classes cannot target, and it goes last in the file.
- Comment each section in the script tag.
- The section order in the script tag is:
  - external imports
  - internal imports
  - props
  - emits
  - variables
  - reactive variables
  - selectors
  - functions
  - watchers
- Do not define reusable logic inside a view — use a util or a service instead.
- Do not call a store from a view or component; go through the matching service.
- The parameters of a watcher use the prefix `new` (and `old` too, when the previous value is also read) plus the name of the variable being watched, unless the callback takes no parameter because it reads everything from props or closures — in that case a short comment explains why there's nothing to name.

# Components
- Put the `Component` suffix on every component file (example: `TaskFormComponent.vue`).
- Components are grouped into a subfolder per feature (`ui/`, `dashboard/`, `projects/`, `sprints/`, `tasks/`, `users/`, `layout/`) instead of one flat folder. `ui/` is the exception: it holds domain-agnostic primitives any feature can reuse.
- A component receives data only via `props` and communicates changes via `emits` — it never mutates its parent's state directly.
- Every `prop` declares a type, and when applicable, `default` and `required`.
- A reusable component does not import a service or access LocalStorage — that information arrives from outside via props.
- When a component genuinely needs to resolve a service (example: the session, for the sidebar's user info and logout), that logic moves up to the nearest ancestor that both needs it and is not itself a reusable component — a view, or a layout (see below).

# Layouts
- A layout (example: `src/layouts/AppLayout.vue`) is the route-level shell mounted directly by the router — the one place a page-chrome component is allowed to resolve a service, since it is nobody's reusable child.
- File name in PascalCase, no `Component` suffix, and lives in `src/layouts`, not `src/components` — a component under `src/components` must stay free of service imports, so anything that needs one does not belong there.

# Persistence
- `PiniaConfig.init()` (`src/PiniaConfig.ts`) is the single entry point for persistence: on first load it seeds every store from its seeder; on later loads it restores the whole Pinia state tree from one LocalStorage key (`piniaState`); it then watches the whole tree and keeps that key up to date on every change.
- No service or store reads or writes `localStorage` on its own.
- `main.ts` calls `app.use(PiniaConfig.init())` instead of `app.use(createPinia())` directly.

# Version Control
- Changes to `develop` are proposed as a Pull Request, never pushed straight to the branch, so the architect has a place to review and leave feedback.
- The architect (Tomás) audits every Pull Request against these rules and the [[Programming Style Guide]] before merging: approved PRs are merged, rejected ones get feedback explaining what to fix.
- Commit messages are descriptive and written in the imperative mood (example: `Add task CRUD`, not `changes` or `fix`).
- If a commit doesn't follow these rules, the architect may reject the PR (or revert an already-merged commit) and point the team member back to this documentation.
