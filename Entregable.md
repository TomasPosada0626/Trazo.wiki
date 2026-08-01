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

```mermaid
classDiagram
    class Usuario {
        -id: string
        -nombre: string
        -email: string
        -password: string
        -rol: RolUsuario
        +iniciarSesion(email: string, password: string): boolean
        +cerrarSesion(): void
    }

    class Proyecto {
        -id: string
        -nombre: string
        -descripcion: string
        -fechaCreacion: Date
        -estado: EstadoProyecto
        -propietarioId: string
        +crear(): void
        +editar(): void
        +eliminar(): void
    }

    class Tarea {
        -id: string
        -nombre: string
        -descripcion: string
        -estado: EstadoTarea
        -prioridad: Prioridad
        -fechaLimite: Date
        -proyectoId: string
        +crear(): void
        +editar(): void
        +eliminar(): void
        +cambiarEstado(nuevoEstado: EstadoTarea): void
    }

    class RolUsuario {
        <<enumeration>>
        ADMINISTRADOR
        USUARIO
    }

    class EstadoProyecto {
        <<enumeration>>
        ACTIVO
        FINALIZADO
        ARCHIVADO
    }

    class EstadoTarea {
        <<enumeration>>
        PENDIENTE
        EN_PROGRESO
        COMPLETADA
    }

    class Prioridad {
        <<enumeration>>
        BAJA
        MEDIA
        ALTA
    }

    Usuario "1" --> "0..*" Proyecto : crea
    Proyecto "1" --> "0..*" Tarea : contiene
    Usuario --> RolUsuario
    Proyecto --> EstadoProyecto
    Tarea --> EstadoTarea
    Tarea --> Prioridad
```

---

## 4. Instrucciones globales del proyecto

- Proyecto web en Vue 3, con "base de datos" en LocalStorage del navegador.
- Datos ficticios precargados en LocalStorage al primer uso.
- Entre 7 y 14 páginas totales, incluyendo obligatoriamente: Home, Login y 5 páginas del sistema.
- Mínimo 2 páginas exclusivas para administradores.
- Mínimo 2 páginas con selectores/filtros + tabla + gráfico (Chart.js).
- Mínimo 2 componentes reutilizables (tabla, selector y/o gráfico).
- Mínimo 2 librerías JS visuales: Chart.js (obligatoria) + otra a elección del equipo.
- Mínimo 2 CRUDs sobre clases del diagrama (Proyecto y Tarea).
- Todas las clases del diagrama deben implementarse.
- README.md en la raíz con instrucciones de ejecución.
- Página de Pantallazos en la wiki, enlazada desde Home.
- Aplicar principios DRY y ETC.
