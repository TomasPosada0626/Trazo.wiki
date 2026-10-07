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
| `src/layouts/` | V | `AppLayout.vue` — the route-level shell the router mounts for every `/app` route |
| `src/stores/` | VM | `authstore.ts`, the only remaining Pinia store: it holds the session, since entity data now lives in the API |
| `src/services/` | M | The five services — the single place in the SPA that performs HTTP calls |
| `src/dtos/` | M | Per-entity `Create`/`Update` payload shapes sent to the API |
| `src/interfaces/` | M | The shapes the API returns |
| `src/types/` | M | Shared domain unions (statuses, roles, priorities) |
| `src/utils/` | — | Pure helpers with no state and no network access |
| `src/assets/` | — | The Tailwind entry stylesheet |

**Rules the arrows encode**

- A view never talks to a store directly; it goes through a service. The only HTTP boundary is `src/services/`, which calls the API through the shared Axios client (`src/AxiosConfig.ts`), and that client is what attaches the `Bearer` token.
- Components receive everything through `props` and emit changes; they import no service, which is why no arrow leaves that layer toward the model side.
- `src/router/index.ts` is not a layer: it is the entry point, and its `beforeEach` guard is what enforces `requiresAuth` / `requiresAdmin` / `guestOnly` before a view ever renders.

---

## 4. Backend Architecture Diagram

The API's own layers (guards → controllers → services → entities → database) and the path a request takes through them.

> _Pending — tracked in [issue #58](https://github.com/TomasPosada0626/Trazo/issues/58)._
