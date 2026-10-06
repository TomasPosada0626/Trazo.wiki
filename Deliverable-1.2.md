This page covers items 1 and 2 of the "Entregable 1 Parte 2" brief: the domain class diagram and the three architecture diagrams, now that the backend exists alongside the frontend. See [[Backend Programming Rules]] and [[Backend Style Guide]] for the backend's own conventions.

---

## 1. Class Diagram

The four persisted entities — `User`, `Project`, `Sprint`, and `Task` — with their attributes and the multiplicities between them, generated from the real TypeORM entities in `backend/src/**/entities`.

> _Pending — tracked in [issue #58](https://github.com/TomasPosada0626/Trazo/issues/58)._

---

## 2. Simplified Architecture Diagram

How the Frontend (Vue 3 SPA) connects to the Backend (NestJS API REST), and how clients consume the application end to end.

> _Pending — tracked in [issue #58](https://github.com/TomasPosada0626/Trazo/issues/58)._

---

## 3. Frontend Architecture Diagram

The SPA's own layers (`views` → `components` → `stores`/`services` → `AxiosConfig`) and how they relate to the backend over the network.

> _Pending — tracked in [issue #58](https://github.com/TomasPosada0626/Trazo/issues/58)._

---

## 4. Backend Architecture Diagram

The API's own layers (guards → controllers → services → entities → database) and the request flow through them.

> _Pending — tracked in [issue #58](https://github.com/TomasPosada0626/Trazo/issues/58)._
