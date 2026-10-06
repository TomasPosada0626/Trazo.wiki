# General Rules
### Case and Naming
- Folders in `src/` are singular, grouped by feature/module (`auth`, `users`, `projects`, `sprints`, `tasks`, `home`, `common`, `seeders`, `types`, `interfaces`) — not by technical layer.
- DTO file names use kebab-case with the Nest suffix (example: `create-project.dto.ts`, `update-task.dto.ts`).
- Classes, interfaces, and type aliases use PascalCase (example: `TasksService`, `CreateTaskDto`, `TaskStatus`).
- Variables and functions use camelCase.

### Imports
- External imports go first, internal imports after — separated by a comment (`// External imports` / `// Internal imports`).
- Internal relative imports keep the `.js` extension (example: `from './tasks.service.js'`), required by the project's ESM module resolution.
- Prefer `import type { ... }` when only importing a type.

### Typing
- Type every function parameter and return value explicitly; async controller and service methods return `Promise<T>`.
- Domain enums/unions live in `src/types` (example: `TasksTypes.ts` exports `TASK_STATUSES` as a `const` array plus the `TaskStatus` union derived from it).
- Request-scoped shared interfaces (example: `UserRequestInterface`, `JWTPayloadInterface`) live in `src/interfaces`.

### File headers
- Write `// Developed by <Full Name>` as the first line of every file you modify, crediting whoever originally wrote it.

# Project Structure
- Each entity is its own Nest module under `src/<entity>/`, containing: `*.module.ts`, `*.controller.ts`, `*.service.ts`, `dto/`, `entities/`.
- Cross-cutting helpers (date utilities, the `@Trim()` decorator) live in `src/common`, never duplicated per module.
- Register every feature module in `AppModule`'s `imports` array.

# Bootstrap and Global Config
- Keep the global API prefix as `api` (`app.setGlobalPrefix('api')`).
- Configure CORS from `CORS_ORIGIN` (comma-separated list), falling back to the local dev origins — never hardcode a single origin in `main.ts`.
- Apply `ValidationPipe` globally with `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`.

# Controllers
- Keep controllers thin: route mapping and request/response orchestration only — no business logic.
- Every protected controller carries `@UseGuards(AuthGuard)` at the class level; admin-only routes add `@UseGuards(AdminGuard)` at the route level.
- Parse query/route primitives with Nest's own pipes (example: `ParseIntPipe`) — never parsed by hand.
- Read the authenticated caller from `@Request() req: UserRequestInterface` (`req.user.sub`) — never trust a caller id sent in the body.
- Delegate all business work to the corresponding service.

# Services
- Place every business rule and validation in services, not controllers or entities.
- Use constructor injection; inject TypeORM repositories via `@InjectRepository(Entity)`, used only inside their own service.
- Validate that an entity exists (`findOne`, throwing `NotFoundException`) before any update or remove operation.
- Throw Nest's built-in HTTP exceptions when a business rule fails (`NotFoundException`, `ConflictException`, `BadRequestException`, `ForbiddenException`, `UnauthorizedException`) — never a plain `Error`.

# DTOs and Validation
- Every input contract is a class-based DTO, validated with `class-validator` decorators (`@IsString`, `@IsInt`, `@IsIn`, `@IsOptional`, `@MaxLength`, `@Min`, etc.).
- String fields that must not carry stray whitespace use the shared `@Trim()` decorator (`src/common/trim.decorator.ts`), applied before the validators that check the value.
- Keep update DTOs as `PartialType(CreateXDto)` — never hand-duplicated field by field. When a field is immutable after creation (example: `UpdateSprintDto` can't move a sprint to another project), wrap `OmitType(CreateXDto, [...])` before `PartialType` instead of leaving that field editable.

# Entities and Persistence
- Use TypeORM decorators for every column and relation.
- Primary keys are auto-increment integers (`@PrimaryGeneratedColumn()`) — consistently across every entity, not UUIDs.
- Every entity carries `createdAt`/`updatedAt` via `@CreateDateColumn()`/`@UpdateDateColumn()`.
- Define relationships explicitly (`@ManyToOne`, `@ManyToMany`, `@OneToMany`) with `@JoinColumn`/`@JoinTable`, and state the `onDelete` behavior (`CASCADE` or `SET NULL`) that matches the business rule.
- Derived/computed fields (example: `progress`, `taskCount`, `assigneeName`) are plain optional properties set by the service at read time — never a `@Column`.

# Authentication and Authorization
- Keep all auth behavior inside `src/auth`: `AuthController`, `AuthService`, `AuthGuard`, `AdminGuard`, `constants.ts`.
- Sessions are JWT, issued by `AuthService.signIn()` via `JwtService`, and read from the `Bearer` token in `AuthGuard`.
- `AdminGuard` runs after `AuthGuard` and loads the current user to check `role === 'admin'`: reads stay open to any signed-in user, while writes and every `/users` route require admin.
- A resource outside the caller's project returns `404`, never `403` — existence is not leaked to users without access to it.

# Cross-module communication
- A module reacts to another module's side effect through `EventEmitter2`, not a direct cross-feature service call (example: `ProjectUserRemovedEvent`, emitted by `ProjectsService` and handled by `TasksService` to unassign that user's tasks in that project).

# Error Handling
- Prefer framework exceptions over a hand-shaped error response.
- Error messages are specific to the rule that failed (example: `"A user with this email already exists."`) — never a generic `"Invalid request"`.

# Version Control
- Same process as the frontend: changes to `develop` are proposed as a Pull Request, never pushed straight to the branch.
- The architect (Tomás) audits every Pull Request against these rules and the [[Backend Style Guide]] before merging.
- Commit messages are descriptive and written in the imperative mood (example: `Add task CRUD`, not `changes` or `fix`).
