This page covers items 1 and 2 of the "Entregable 1 Parte 2" brief: the domain class diagram and the three architecture diagrams, now that the backend exists alongside the frontend. See [[Backend Programming Rules]] and [[Backend Style Guide]] for the backend's own conventions.

---

## 1. Class Diagram

![Class diagram](class-diagram-v2.png)

**How to read the multiplicities**

| Association | Multiplicity | Where it comes from |
| ----------- | ------------ | ------------------- |
| `User` ↔ `Project` | `0..*` — `0..*` | `@ManyToMany`, joined through the `project_users` table |
| `Project` → `Sprint` | `1` — `0..*` | `Sprint.project` is `@ManyToOne({ nullable: false, onDelete: 'CASCADE' })` |
| `Project` → `Task` | `1` — `0..*` | `Task.project` is `@ManyToOne({ nullable: false, onDelete: 'CASCADE' })` |
| `Sprint` → `Task` | `0..1` — `0..*` | `Task.sprint` is nullable, `onDelete: 'SET NULL'` — a task may sit outside any sprint |
| `User` → `Task` | `0..1` — `0..*` | `Task.assignee` is nullable, `onDelete: 'SET NULL'` — a task may be unassigned |

---

## 2. General Architecture Diagram

![General architecture diagram](general-architecture-diagram.png)

---

## 3. Frontend Architecture Diagram

![Frontend architecture diagram](frontend-architecture-diagram.png)

**Rules the arrows encode**

---

## 4. Backend Architecture Diagram

![Backend architecture diagram](backend-architecture-diagram.png)

**Two details specific to Trazo**

- `projects/events/project-user-removed.event.ts` is the one cross-module contract: `ProjectsService` emits it through `EventEmitter2` and `TasksService` handles it with `@OnEvent` to unassign that user's tasks. It is drawn inside the `projects` column, as the package it really lives in, rather than as an arrow across the diagram.
- `src/seeders` is left out on purpose: it is a one-off CLI script that populates a fresh database, so it takes no part in serving a request and does not belong in an architecture view. (`src/home`, the Nest scaffolding module, was removed from the project altogether — it had a controller and a module but no service and no data.)
