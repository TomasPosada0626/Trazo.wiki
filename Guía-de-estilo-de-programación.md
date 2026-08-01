# Guía de estilo de programación

Este proyecto **no define una guía de estilo manual**. En su lugar, el equipo utiliza **ESLint** y **Prettier** para estandarizar y formatear el código automáticamente, evitando discusiones subjetivas sobre estilo y asegurando consistencia entre los tres integrantes.

## ESLint

- Configuración base: reglas recomendadas de **ESLint** + **eslint-plugin-vue** (reglas específicas para Vue 3 / Single File Components).
- Detecta errores de código, malas prácticas y problemas de estructura antes de hacer commit.
- Comandos:
  - Revisar el código: `npm run lint`
  - Corregir automáticamente lo que se pueda: `npm run lint -- --fix`
- **Regla del equipo:** ningún push a `develop` puede contener errores de ESLint. Los warnings deben revisarse antes de solicitar revisión, pero no bloquean el push por sí solos.

## Prettier

- Formatea automáticamente el código: indentación, comillas, punto y coma, longitud de línea, etc.
- Configuración acordada por el equipo:
  - Comillas simples (`'`)
  - Punto y coma al final de cada instrucción
  - 2 espacios de indentación
  - Ancho máximo de línea: 100 caracteres
- Comando: `npm run format`
- Se recomienda activar **"Format on Save"** en el editor (VS Code + extensión Prettier) para no depender de ejecutarlo manualmente.

## Flujo recomendado antes de cada push

1. `npm run lint -- --fix`
2. `npm run format`
3. `npm run build` (verificar que el proyecto compila sin errores)
4. Commit con mensaje descriptivo
5. Push a la rama correspondiente

## Incumplimiento

El arquitecto (Tomás) revisa cada commit y push del equipo. Si un push no sigue las reglas de ESLint/Prettier definidas aquí, o las reglas de [[Reglas de programación]], será rechazado o revertido, y se remitirá al integrante a esta documentación antes de volver a intentarlo.
