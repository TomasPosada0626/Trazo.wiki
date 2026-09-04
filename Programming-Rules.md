# Programming Rules

These are the essential rules every team member must follow when coding on the Vue.js project. The architect (Tomás) will review every push against these rules; a push that doesn't comply will be pointed back to this page and may be reverted.

## General rules

- Everything is written in **English** — code identifiers (variables, functions, classes, components) as well as text visible to the user (labels, messages, buttons), for consistency across the whole project.
- Every function or method must document its parameter types and return value with **JSDoc**.
- Every environment variable (URLs, keys, flags) is defined in an `.env` file and accessed via `import.meta.env` — never hardcoded in the code.
- Apply **DRY** (Don't Repeat Yourself) and **ETC** (Easier To Change) principles: before copy-pasting code, evaluate whether it's worth extracting a reusable component, function, or service.
- No commit may break the build (`npm run build`) or fail the linter (see [[Programming Style Guide]]).
- Entity ids are plain incremental integers, assigned by the shared `nextId(items)` helper (`src/utils/id.ts`) — never `crypto.randomUUID()` or a hand-picked value. `shortId(prefix, id)` renders the display chip used in tables (`PRJ-01`, `TSK-03`, ...).

## Script structure (`<script setup>`)

Every `.vue` file's script block starts with an author header, then groups external and internal imports separately, then the rest of the script in this order (a file skips a section it has nothing for):

```
// Author: <Full Name>

// external imports
import { ref } from 'vue';
// internal imports
import { ProjectService } from '@/services/ProjectService';

// props
// emits
// variables
// reactive variables
// selectors
// watchers
// functions
```

- `// Author: <Full Name>` credits whoever originally wrote the file, not whoever last touched it for a mechanical refactor.
- Imports: **external** packages (`vue`, `vue-router`, third-party) first, then **internal** (`@/...`) imports, each block sorted alphabetically.
- `variables` holds plain constants and injected values (`useRouter()`, lookup tables); `reactive variables` holds `ref()`/`reactive()` state; `selectors` holds `computed()` values; `functions` holds plain functions and event handlers.
- A `watch()` callback names its parameter `newX` (and `oldX` too, if the old value is also read) unless the callback takes no parameter because it reads everything from props or closures — in that case a short comment explains why there's nothing to name instead of inventing one.
- Every function in `services/` and `utils/` documents its parameters, return value and thrown errors with JSDoc (`@param`, `@returns`, `@throws`).

## Rules for routes (`src/router`)

- Every route must be associated with a view (`src/views`), never directly with a reusable component.
- The `name` of each route must match the name of the view file it represents.
- Routes that require an active session must declare `meta: { requiresAuth: true }`.
- Admin-only routes must additionally declare `meta: { requiresAdmin: true }`.
- Session and role checks happen only in the Route Guard (`router.beforeEach`) — no view validates the session on its own.

## Rules for views (`src/views`)

- Every view must be defined as a **Single File Component (SFC)** `.vue`.
- The file name is in PascalCase and ends in `View` (example: `ProjectsIndexView.vue`, `LoginView.vue`).
- A view does not access `localStorage` directly; all of that logic is delegated to a service.
- If a view starts accumulating complex or repeated UI logic, that logic is extracted into a reusable component.

## Rules for components (`src/components`)

- Components are grouped into a subfolder per feature (`ui/`, `dashboard/`, `projects/`, `sprints/`, `tasks/`, `users/`, `layout/`) instead of one flat folder, so the pieces of a feature stay together as it grows. `ui/` is the exception: it holds domain-agnostic primitives that any feature can reuse.
- The file name is in PascalCase and ends in **`Component`** (example: `DataTableComponent.vue`, `SelectFieldComponent.vue`, `ProjectFormComponent.vue`).
- A component receives data only via `props` and communicates changes via `emits` — it never mutates its parent component's state directly.
- Every `prop` must declare a type, and when applicable, `default` and `required`.
- A reusable component does not import services or access LocalStorage directly: all of that information arrives from outside via props. (`SprintFormComponent` is a known, tracked exception — it still reads `SprintService`/`TaskService` directly, pending a follow-up to move those calls into the owning view.)

## Rules for services (`src/services`)

- A service is a class with `static` methods (example: `AuthService.login()`, `ProjectService.getAllUserProjects()`). No view or component calls `localStorage`, or a store's raw state, directly — it goes through the service.
- Each domain entity has its own service file, PascalCase and matching the class name exactly (example: `ProjectService.ts`, `TaskService.ts`, `AuthService.ts`).
- A service reads and writes through the entity's Pinia store (`useProjectStore()`, `useTaskStore()`, ...), not through LocalStorage directly — persistence is handled globally by `PiniaConfig` (see below).
- A service also implements the derived/computed logic assigned to each class in the class diagram (example: `SprintService.calculateVelocity(sprint)`, `ProjectService.getOverallProgress(project)`), since interfaces hold no methods of their own.
- A service does not import Vue components or manipulate the DOM.

## Rules for stores (`src/stores` — Pinia)

- Each domain entity has its own store, holding its data as a reactive array (example: `userstore.ts` → `useUserStore()` → `{ users: ref<UserInterface[]>([]) }`). A store holds data only — no logic; that belongs in the matching service.
- State shared across views that isn't tied to a single entity (active filters, UI flags, etc.) also lives in a Pinia store — never in loose global variables.
- File names: entity name + `store`, lowercase (example: `userstore.ts`, `projectstore.ts`).

## Rules for seeders (`src/seeders`)

- Seeders live in their own top-level folder, **not** inside `src/stores` — a store only holds a `ref` for the entity's array; the mock data that fills it on first run is a separate concern with its own home.
- Each store with mock data has a matching seeder file (example: `userseeder.ts` exporting `userSeeder: UserInterface[]`), consumed once by `PiniaConfig.init()` to preload the store the first time the app runs.
- File names: entity name + `seeder`, lowercase (example: `userseeder.ts`, `projectseeder.ts`).

## Persistence (`src/PiniaConfig.ts`)

- `PiniaConfig.init()` is the single entry point for persistence: on first load it seeds every store's initial state from its seeder; on later loads it restores the whole Pinia state tree from one LocalStorage key (`piniaState`); it then watches the whole tree and keeps that key up to date on every change.
- No service or store reads or writes `localStorage` on its own — persistence is transparent and handled entirely by `PiniaConfig`.
- `main.ts` calls `app.use(PiniaConfig.init())` instead of `app.use(createPinia())` directly.

## Rules for DTOs (`src/dtos`)

- A DTO describes the shape of data going *into* a service method, when it differs from the entity's own interface (example: `CreateProjectDTO = Omit<ProjectInterface, 'id' | 'createdAt' | 'memberIds'>`, since those three fields are assigned by `ProjectService.create()`, not supplied by the form). An update DTO is typically `Partial<CreateXDTO>`, so a form can send only what changed.
- Not every DTO wraps create/update input: `LoginDTO = Pick<UserInterface, 'email' | 'password'>` describes `AuthService.login()`'s input the same way, since it also differs from the full entity.
- File name in PascalCase, ending in `DTO` (example: `CreateProjectDTO.ts`, `LoginDTO.ts`).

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

## Naming conventions

| Element | Convention | Example |
|---|---|---|
| Components | PascalCase + `Component`, grouped by feature folder | `components/tasks/TaskFormComponent.vue` |
| Views | PascalCase + `View` | `DashboardView.vue`, `ProjectsIndexView.vue` |
| Variables and functions | camelCase | `getProjectById` |
| Global constants | UPPER_SNAKE_CASE | `PINIA_STATE_KEY` |
| Service files / classes | PascalCase file, matching the class exactly | `AuthService.ts` → `AuthService` |
| Interface files | PascalCase + `Interface` | `ProjectInterface.ts` |
| Store files | lowercase entity + `store` | `userstore.ts`, `projectstore.ts` |
| Seeder files | lowercase entity + `seeder`, in `src/seeders` | `userseeder.ts`, `projectseeder.ts` |
| DTO files | PascalCase + `DTO` | `CreateProjectDTO.ts` |
| Entity ids | Incremental integer via `nextId(items)` | `id: 1`, `id: 2` — shown as `PRJ-01` via `shortId()` |

## Version control

- Changes to `develop` are proposed as a Pull Request, never pushed straight to the branch, so the architect has a place to review and leave feedback.
- The architect (Tomás) audits every Pull Request against these rules and the [[Programming Style Guide]] before merging: approved PRs are merged, rejected ones get feedback explaining what to fix.
- Commit messages are descriptive and written in the imperative mood (example: `Add task CRUD`, not `changes` or `fix`).
- If a commit doesn't follow these rules or those in [[Programming Style Guide]], the architect may reject the PR (or revert an already-merged commit) and point the team member back to this documentation.
