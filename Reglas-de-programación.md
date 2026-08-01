# Reglas de programación

Estas son las reglas esenciales que todo integrante del equipo debe seguir al programar en el proyecto Vue.js. El arquitecto (Tomás) revisará cada push contra estas reglas; un push que no las cumpla será remitido a esta página y podrá ser revertido.

## Reglas generales

- Todo identificador de código (variables, funciones, clases, componentes) se escribe en **inglés**. Los textos visibles al usuario (labels, mensajes, botones) se escriben en **español**.
- Toda función o método debe documentar con **JSDoc** el tipo de sus parámetros y su valor de retorno.
- Toda variable de entorno (URLs, claves, flags) se define en un archivo `.env` y se accede mediante `import.meta.env` — nunca hardcodeada en el código.
- Aplicar principios **DRY** (Don't Repeat Yourself) y **ETC** (Easier To Change): antes de copiar y pegar código, evaluar si conviene extraer un componente, función o servicio reutilizable.
- Ningún commit puede romper la compilación (`npm run build`) ni fallar el linter (ver [[Guía de estilo de programación]]).

## Reglas para rutas (`src/router`)

- Toda ruta debe estar asociada a una vista (`src/views`), nunca directamente a un componente reutilizable.
- El `name` de cada ruta debe coincidir con el nombre del archivo de la vista que representa.
- Las rutas que requieren sesión iniciada deben declarar `meta: { requiresAuth: true }`.
- Las rutas exclusivas de administrador deben declarar además `meta: { requiresAdmin: true }`.
- La verificación de sesión y rol se hace únicamente en el Route Guard (`router.beforeEach`) — ninguna vista valida la sesión por su cuenta.

## Reglas para vistas (`src/views`)

- Toda vista debe definirse como un **Single File Component (SFC)** `.vue`.
- El nombre del archivo va en PascalCase y termina en `View` (ejemplo: `ProjectsView.vue`, `LoginView.vue`).
- Una vista no accede directamente a `localStorage`; toda esa lógica se delega a un servicio.
- Si una vista empieza a acumular lógica de UI compleja o repetida, esa lógica se extrae a un componente reutilizable.

## Reglas para componentes (`src/components`)

- El nombre del archivo va en PascalCase (ejemplo: `DataTable.vue`, `ChartWidget.vue`, `FilterSelect.vue`).
- Un componente recibe datos únicamente mediante `props` y comunica cambios mediante `emits` — nunca muta directamente el estado de su componente padre.
- Toda `prop` debe declarar tipo, y cuando aplique, `default` y `required`.
- Un componente reutilizable no importa servicios ni accede a LocalStorage directamente: toda esa información llega desde afuera por props.

## Reglas para servicios (`src/services`)

- Toda la lógica de acceso a LocalStorage (crear, leer, actualizar, eliminar) vive exclusivamente en la capa de servicios. Ninguna vista o componente llama a `localStorage` directamente.
- Cada entidad del dominio tiene su propio archivo de servicio (ejemplo: `projectService.js`, `taskService.js`, `authService.js`).
- Las claves usadas en LocalStorage se definen como constantes centralizadas, nunca como strings sueltos repetidos en el código.
- Un servicio no importa componentes de Vue ni manipula el DOM.

## Reglas para modelos (`src/models`)

- Toda clase definida en el diagrama de clases del proyecto debe implementarse como un modelo en esta carpeta.
- Un modelo describe únicamente la forma de los datos (y, cuando aplique, métodos propios del dominio); no contiene lógica de persistencia ni de UI.

## Reglas para utilidades (`src/utils`)

- Aquí solo van funciones puras y reutilizables que no dependen del estado de Vue, de un store ni de LocalStorage (ejemplo: formateo de fechas, validaciones genéricas, cálculos).
- Cada archivo agrupa utilidades de un mismo dominio (ejemplo: `dateUtils.js`, `validationUtils.js`).
- Una función de utilidades no importa componentes, servicios ni stores. Si necesita alguna de esas dependencias, no pertenece a esta carpeta.
- Igual que en los servicios, toda función documenta con JSDoc sus parámetros y su valor de retorno.

## Reglas para el estado global (`src/stores` — Pinia)

- El estado que se comparte entre vistas (sesión del usuario, filtros activos, etc.) se maneja en un store de Pinia — nunca en variables globales sueltas.
- Cada store tiene una responsabilidad clara y delimitada (ejemplo: `authStore`, `projectStore`).

## Convenciones de nombres

| Elemento | Convención | Ejemplo |
|---|---|---|
| Componentes y vistas | PascalCase | `TaskCard.vue`, `DashboardView.vue` |
| Variables y funciones | camelCase | `getProjectById` |
| Constantes globales | UPPER_SNAKE_CASE | `STORAGE_KEY_PROJECTS` |
| Archivos de servicio | camelCase + `Service` | `taskService.js` |

## Control de versiones

- Todo push a `develop` debe pasar por revisión del arquitecto antes de fusionarse.
- Los mensajes de commit son descriptivos y en modo imperativo (ejemplo: `Agrega CRUD de tareas`, no `cambios` o `fix`).
- Si un commit no sigue estas reglas o las de [[Guía de estilo de programación]], el arquitecto puede revertirlo y remitir al integrante a esta documentación.
