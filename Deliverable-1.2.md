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
4. `app.module.ts` wires the six feature modules. `src/auth` is drawn two-way because every other module depends on its guards while `AuthService` itself depends on `UsersService`.
5. Only the four modules that inject a TypeORM repository — `projects`, `sprints`, `tasks`, `users` — reach SQLite. `auth` reads users through `UsersService`, and `home` holds no data.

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

The API's layers as horizontal bands, with the six feature modules aligned in columns across them, so a single request reads top to bottom as one straight path.

![Backend architecture diagram](backend-architecture-diagram.png)

**The layers, in the order a request crosses them**

| Layer | What it does | Rule it enforces |
| ----- | ------------ | ---------------- |
| `src` | `main.ts` boots the app (`api` prefix, CORS, global `ValidationPipe`); `app.module.ts` is the composition root | Configuration comes from the environment, never hardcoded |
| **Modules** | One `*.module.ts` per feature, each declaring its own controller and providers | Every feature module is registered in `AppModule` |
| **Guards** | `AuthGuard` validates the `Bearer` token on every protected route; `AdminGuard` additionally gates writes and all of `/users` | Reads are open to any signed-in user; writes are admin-only |
| **Controllers** | Route mapping and request/response orchestration only, with the body validated against the `dto/` package below each one | No business logic in a controller; primitives parsed with Nest pipes |
| **Services** | Every business rule and validation | Throws Nest HTTP exceptions, never a plain `Error` |
| **Entities** | TypeORM mapping; repositories are injected into the services above | Relations state their `onDelete` behaviour explicitly |
| **SQLite** | `better-sqlite3`, path from `SQLITE_PATH` | Only the four modules that inject a repository reach it |

**What the diagram makes explicit about Trazo specifically**

- `src/auth` owns no entity and no `dto/` folder: `signIn` takes `email` and `password` as `@Body` params, and it reads users through `UsersService` rather than its own repository.
- `src/home` has only a controller and a module — no service, no data.
- `projects/events/project-user-removed.event.ts` is the one cross-module contract: `ProjectsService` emits it through `EventEmitter2` and `TasksService` handles it with `@OnEvent` to unassign that user's tasks. It is drawn in the shared band rather than as an arrow between the two services, which is what keeps the module columns free of crossing lines.
- `common/`, `types/`, `interfaces/auth/` and `seeders/` sit in the shared band because they are imported across layers and have no wiring of their own.
