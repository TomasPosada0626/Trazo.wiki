This page covers items 1 and 2 of the "Entregable 1 Parte 2" brief: the domain class diagram and the three architecture diagrams, now that the backend exists alongside the frontend. See [[Backend Programming Rules]] and [[Backend Style Guide]] for the backend's own conventions.

---

## 1. Class Diagram

The four persisted entities — `User`, `Project`, `Sprint` and `Task` — with their attributes, the association attributes each one navigates, and the multiplicities between them. Generated from the real TypeORM entities in `backend/src/**/entities`.

![Class diagram](class-diagram-v2.png)

**How to read the multiplicities**

| Association | Multiplicity | Where it comes from |
| ----------- | ------------ | ------------------- |
| `User` ↔ `Project` | `0..*` — `0..*` | `@ManyToMany`, joined through the `project_users` table |
| `Project` → `Sprint` | `1` — `0..*` | `Sprint.project` is `@ManyToOne({ nullable: false, onDelete: 'CASCADE' })` |
| `Project` → `Task` | `1` — `0..*` | `Task.project` is `@ManyToOne({ nullable: false, onDelete: 'CASCADE' })` |
| `Sprint` → `Task` | `0..1` — `0..*` | `Task.sprint` is nullable, `onDelete: 'SET NULL'` — a task may sit outside any sprint |
| `User` → `Task` | `0..1` — `0..*` | `Task.assignee` is nullable, `onDelete: 'SET NULL'` — a task may be unassigned |

Computed fields are deliberately left out, since they are not persisted columns — the services derive them per request: `Project.progress`/`taskCount`, `Sprint.committedPoints`/`completedPoints`/`taskCount`/`remainingDays`, `Task.projectName`/`assigneeName`, and `User.activeProjects`.

---

## 2. General Architecture Diagram

How the clients reach the application, how the Vue 3 SPA talks to the NestJS API, and how the API reaches its database. Per the brief, this diagram stays at the boundary level — the internal layers are detailed in sections 3 and 4.

![General architecture diagram](general-architecture-diagram.png)

**The flow**

1. Any modern browser requests the SPA over HTTP; `src/router/index.ts` resolves the route and its `beforeEach` guard checks the session and role before rendering a view.
2. Views talk only to `src/services`, which are the single place that performs HTTP calls (through the shared Axios client, which attaches the `Bearer` token).
3. Those services call the REST API under the `/api` prefix.
4. `app.module.ts` wires the five feature modules. `src/auth` is drawn two-way because every other module depends on its guards while `AuthService` itself depends on `UsersService`.
5. Only the four modules that inject a TypeORM repository — `projects`, `sprints`, `tasks`, `users` — reach SQLite. `auth` reads users through `UsersService` instead of injecting a repository of its own.

The view grouping mirrors the real access rules in `router/index.ts`: the `admin` package holds the nine routes flagged `requiresAdmin` (all of projects, sprints and users), `auth` holds the `guestOnly` login, and the remaining views are open to any signed-in user.

---

## 3. Frontend Architecture Diagram

The SPA's own layers, each tagged with the MVVM role it plays, with its real packages and files. The client reaches the app over HTTP; `src/router/index.ts` resolves the route, and from there the dependencies run downward to the single layer that leaves the browser.

![Frontend architecture diagram](frontend-architecture-diagram.png)

**The layers**

| Layer | MVVM | What it holds |
| ----- | ---- | ------------- |
| `src/components/` | V | 22 presentational components in 7 packages: `shared/` (domain-agnostic primitives), `layout/`, `dashboard/`, `projects/`, `sprints/`, `tasks/`, `users/` |
| `src/views/` | VM / V | The 14 route components, one package per entity plus `dashboard/` and `login/` |
| `src/layouts/` | V | `AppLayout.vue` — the component the router mounts for the `/app` route, so it is the shell every authenticated view renders inside |
| `src/stores/` | VM | `authstore.ts`, the only remaining Pinia store: it holds the session, since entity data now lives in the API |
| `src/services/` | M | The five services — the single place in the SPA that performs HTTP calls |
| `src/dtos/` | M | Per-entity `Create`/`Update` payload shapes, consumed by the services that send them and by the views that build them |
| `src/interfaces/` | M | The shapes the API returns |
| `src/types/` | M | Shared domain unions (statuses, roles, priorities) |
| `src/utils/` | — | Pure helpers with no state and no network access |

**Rules the arrows encode**

- A view never talks to a store directly; it goes through a service. The only HTTP boundary is `src/services/`, which calls the API through the shared Axios client (`src/AxiosConfig.ts`), and that client is what attaches the `Bearer` token.
- `src/dtos/` points at both `src/views/` and `src/services/`: the Create/Edit views build the DTO and every entity service declares it as the type of its payload, so the same shape is what crosses the HTTP boundary.
- `src/layouts/` sits between the router and the views because that is its real position: the router mounts `AppLayout.vue` as the component of `/app`, the child routes render inside its `<RouterView />`, and it reads the session through `AuthService`. `LoginView.vue` is the one view the router reaches directly, since `/login` lives outside that shell.
- Components receive everything through `props` and emit changes; none of them imports a service, which is why no arrow runs from that layer to `src/services/`.
- `src/router/index.ts` is not a layer: it is the entry point, and its `beforeEach` guard is what enforces `requiresAuth` / `requiresAdmin` / `guestOnly` before a view ever renders.
- The Tailwind entry stylesheet (`src/assets/css/input.css`) is deliberately left out: `main.ts` imports it at build time, so it is an asset of the build rather than a layer with dependencies of its own.

---

## 4. Backend Architecture Diagram

`app.module.ts` as the composition root, the five feature modules as columns carrying their own controller, module, service and folder packages, and SQLite at the bottom flanked by the packages every module imports.

![Backend architecture diagram](backend-architecture-diagram.png)

**What each part is**

| Part | What it holds | Rule it enforces |
| ---- | ------------- | ---------------- |
| `src` | `main.ts` boots the app (`api` prefix, CORS, global `ValidationPipe`); `app.module.ts` is the composition root | Configuration comes from the environment, never hardcoded |
| A module column | One `*.module.ts`, `*.controller.ts` and `*.service.ts` per feature, with its `dto/` and `entities/` packages below | Every feature module is registered in `AppModule`; no business logic in a controller |
| `src/auth` | The two guards, the signing constants and the `SignInDto` the login body is validated against: `AuthGuard` validates the `Bearer` token, `AdminGuard` gates writes and all of `/users` | Reads are open to any signed-in user; writes are admin-only |
| `dto/` | The `Create`/`Update` shapes each controller validates its body against | Validated by the global pipe with `whitelist` and `forbidNonWhitelisted` |
| `entities/` | The TypeORM mapping, whose repository is injected into the service above it | Relations state their `onDelete` behaviour explicitly |
| `SQLite` | `better-sqlite3`, path from `SQLITE_PATH` | Only the four modules that inject a repository reach it |
| `src/common`, `src/types`, `src/interfaces` | Helpers, shared domain unions and the auth request/payload shapes | Imported across modules, with no wiring of their own |

**How to read the arrows**

Every connector is orthogonal and runs in its own lane, so none of them cross. That is also why the columns sit in this order:

- `app.module.ts` fans out through one distribution bus to all five modules — that is the DI wiring, nothing more.
- The four modules that inject a TypeORM repository — `projects`, `sprints`, `tasks`, `users` — are grouped together on the left so their drops meet in a single collector bus before reaching SQLite. `auth` is deliberately left out of that bus: it owns no entity, since it reads users through `UsersService` rather than injecting a repository of its own. It does keep a `dto/`, holding the `SignInDto` that the global pipe validates the login body against.
- `auth` sits beside `users` because that is the module it actually reads through, which turns a long diagonal into one short two-way arrow.
- The arrow into `src/common`/`src/types` and the one into `src/interfaces` each stand for all five modules, as the notes beside them say: `UserRequestInterface` in particular is read by every controller.

**Two details specific to Trazo**

- `projects/events/project-user-removed.event.ts` is the one cross-module contract: `ProjectsService` emits it through `EventEmitter2` and `TasksService` handles it with `@OnEvent` to unassign that user's tasks. It is drawn inside the `projects` column, as the package it really lives in, rather than as an arrow across the diagram.
- `src/seeders` is left out on purpose: it is a one-off CLI script that populates a fresh database, so it takes no part in serving a request and does not belong in an architecture view. (`src/home`, the Nest scaffolding module, was removed from the project altogether — it had a controller and a module but no service and no data.)
