# Entregable 1

## 1. Logo del equipo

*(pendiente: subir la imagen del logo arrastrándola a este editor)*

**Trazo** — Planifica. Organiza. Entrega.

---

## 2. Modelo verbal definitivo

### ¿Qué es Trazo?
Trazo es una aplicación web de gestión de proyectos y tareas, desarrollada como MVP en Vue 3. Está pensada para que un usuario organice su trabajo sin depender de un servidor: toda la información (usuarios, proyectos y tareas) se almacena localmente en el navegador mediante LocalStorage.

### Alcance del proyecto
- Autenticación de usuarios con roles diferenciados (administrador y usuario estándar).
- Gestión completa (CRUD) de proyectos.
- Gestión completa (CRUD) de tareas asociadas a cada proyecto.
- Panel administrativo con filtros, tablas y gráficos (Chart.js) para visualizar el estado general del sistema.
- Persistencia de datos en el navegador mediante LocalStorage, con datos ficticios precargados en el primer uso.

Fuera de alcance por ahora: backend/API real, base de datos remota, colaboración en tiempo real entre múltiples usuarios.

### Actores involucrados
- **Usuario administrador**: gestiona proyectos y tareas, y accede al panel administrativo con indicadores globales del sistema.
- **Usuario estándar**: gestiona sus propios proyectos y tareas, sin acceso al panel administrativo.
- **Docente evaluador**: revisa el cumplimiento de los requisitos de la entrega mediante la documentación y el despliegue.

### Beneficio de la propuesta
Trazo ofrece una herramienta simple y funcional para el seguimiento de proyectos y tareas, permitiendo priorizar, filtrar y visualizar el avance del trabajo sin la complejidad de un backend, como base sólida para escalar después a una arquitectura con servidor real.

---

## 3. Diagrama de clases

*(pendiente: subir la imagen del diagrama de clases arrastrándola a este editor)*

---

## 4. Diagrama de arquitectura

```mermaid
flowchart TD
    subgraph Navegador["Navegador del cliente"]
        subgraph App["Aplicación Vue 3"]
            Router["Vue Router"]
            Views["Vistas (Views)\nSingle File Components"]
            Components["Componentes reutilizables\nDataTable · FilterSelect · ChartWidget"]
            Store["Pinia Store\nauthStore · projectStore · taskStore"]
            Services["Servicios\nauthService · projectService · taskService"]
            Models["Modelos\nUsuario · Proyecto · Tarea"]
        end
        LocalStorage[("LocalStorage")]
    end

    ChartJS["Chart.js"]

    Router --> Views
    Views --> Components
    Views --> Store
    Components --> ChartJS
    Store --> Services
    Views --> Services
    Services --> Models
    Services --> LocalStorage
```
