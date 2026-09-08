## 1. Team logo

<img width="250" height="250" alt="8f8d30e2-418d-41b8-bb7d-abffd7e81a50" src="https://github.com/user-attachments/assets/e2446407-91a5-45a7-88ff-f08eb2be58cb" />


**Trazo** — Plan. Organize. Deliver.

---

## 2. Final verbal model

### What is Trazo?
Trazo is a project and task management web application, built as an MVP in Vue 3. It's designed so a user can organize their work without depending on a server: all information (users, projects, and tasks) is stored locally in the browser via LocalStorage. There is no separate landing page: the Dashboard is the app's home screen once signed in, and `/login` is the only route outside the authenticated area.

### Project scope
- User authentication with differentiated roles (administrator and standard user).
- Full CRUD management of projects.
- Full CRUD management of tasks associated with each project.
- Administrative panel with filters, tables, and charts (Chart.js) to visualize the overall state of the system.
- Data persistence in the browser via LocalStorage, with mock data preloaded on first use.

Out of scope for now: a real backend/API, a remote database, real-time collaboration between multiple users.

### Actors involved
- **Administrator user**: manages projects and tasks, and accesses the administrative panel with system-wide indicators.
- **Standard user**: manages their own projects and tasks, without access to the administrative panel.
- **Evaluating instructor**: reviews compliance with the deliverable's requirements through the documentation and the deployment.

### Value proposition
Trazo offers a simple, functional tool for tracking projects and tasks, letting users prioritize, filter, and visualize work progress without the complexity of a backend, as a solid foundation to later scale to a real server-based architecture.

---

## 3. Class diagram

The four persisted entities — `User`, `Project`, `Sprint`, and `Task` — with their attributes, CRUD/getter/setter operations, and the multiplicities between them (a user belongs to many projects and tasks; a project owns many sprints; a sprint schedules many tasks).

<img width="1536" height="1024" alt="class_diagram" src="https://github.com/user-attachments/assets/42094d8f-2b74-4fd4-b54d-164e0afe932b" />

---

## 4. Architecture diagram

`frontend/src`, layered by architectural role: the router resolves a view at the top, which composes layouts and components below it; services and Pinia stores handle business logic and state further down, with DTOs and interfaces shaping the data on the right. Nginx (Docker, GCP Compute Engine) only ever serves the compiled build once — everything else, routing included, runs client-side.

<img width="900" height="920" alt="architecture-diagram" src="https://github.com/user-attachments/assets/588eb367-277a-4b0e-a701-988c46f2330f" />
