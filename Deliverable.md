# Deliverable 1

## 1. Team logo

<img width="250" height="250" alt="8f8d30e2-418d-41b8-bb7d-abffd7e81a50" src="https://github.com/user-attachments/assets/e2446407-91a5-45a7-88ff-f08eb2be58cb" />


**Trazo** — Plan. Organize. Deliver.

---

## 2. Final verbal model

### What is Trazo?
Trazo is a project and task management web application, built as an MVP in Vue 3. It's designed so a user can organize their work without depending on a server: all information (users, projects, and tasks) is stored locally in the browser via LocalStorage.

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

Domain entities describe data only (a plain `interface` in `src/interfaces`, per [[Programming Rules]]). Their behavior lives in a matching `Service` class with `static` methods; the input shape of a create/update/login call, when it differs from the entity itself, is described by a DTO in `src/dtos`. Ids are plain incremental integers (`nextId(items)` in `utils/id.ts`), not UUIDs. Only `ProjectInterface`'s create/update DTO pair is shown below for space — every entity follows the same `Omit`/`Partial` pattern; `LoginDTO` (`Pick<UserInterface, 'email' | 'password'>`) is shown in full since it is the only DTO not tied to CRUD.

```mermaid
classDiagram
    class ProjectInterface {
        +id : Int
        +name : String
        +description : String
        +status : ProjectStatus
        +createdAt : String
        +memberIds : Int[]
    }

    class SprintInterface {
        +id : Int
        +name : String
        +goal : String
        +startDate : String
        +endDate : String
        +status : SprintStatus
        +projectId : Int
    }

    class TaskInterface {
        +id : Int
        +title : String
        +description : String
        +type : TaskType
        +storyPoints : Int
        +priority : TaskPriority
        +status : TaskStatus
        +createdAt : String
        +dueDate : String
        +projectId : Int
        +sprintId : Int
        +assigneeId : Int
    }

    class UserInterface {
        +id : Int
        +name : String
        +email : String
        +password : String
        +role : UserRole
    }

    class CreateProjectDTO {
        <<DTO>>
        Omit of ProjectInterface, without id/createdAt/memberIds
    }

    class UpdateProjectDTO {
        <<DTO>>
        Partial of CreateProjectDTO
    }

    class ProjectService {
        +getAllUserProjects(userId: Int) : List~ProjectInterface~
        +create(data: CreateProjectDTO) : ProjectInterface
        +update(id: Int, changes: UpdateProjectDTO) : void
        +getOverallProgress(project: ProjectInterface) : Float
        +addMember(projectId: Int, userId: Int) : void
    }

    class SprintService {
        +getByProject(projectId: Int) : List~SprintInterface~
        +create(data: CreateSprintDTO) : SprintInterface
        +calculateVelocity(projectId: Int) : Float
        +getTotalCompletedPoints(sprint: SprintInterface) : Int
        +getRemainingDays(sprint: SprintInterface) : Int
    }

    class TaskService {
        +getByProject(projectId: Int) : List~TaskInterface~
        +create(data: CreateTaskDTO) : TaskInterface
        +updateStatus(task: TaskInterface, status: TaskStatus) : void
        +assignTo(task: TaskInterface, user: UserInterface) : void
    }

    class UserService {
        +getAll() : List~UserInterface~
        +create(data: CreateUserDTO) : UserInterface
        +getActiveProjects(user: UserInterface) : Int
        +getAssignedTasks(user: UserInterface) : List~TaskInterface~
    }

    class AuthService {
        +login(credentials: LoginDTO) : UserInterface
        +logout() : void
        +getCurrentUser() : UserInterface
        +isAdmin() : Bool
    }

    class LoginDTO {
        <<DTO>>
        +email : String
        +password : String
    }

    ProjectInterface "1" --> "0..*" SprintInterface : projectId
    ProjectInterface "1" --> "0..*" TaskInterface : projectId
    ProjectInterface "0..*" --> "0..*" UserInterface : memberIds
    SprintInterface "0..1" --> "0..*" TaskInterface : sprintId
    UserInterface "0..1" --> "0..*" TaskInterface : assigneeId

    ProjectService ..> ProjectInterface : uses
    ProjectService ..> CreateProjectDTO : create()
    ProjectService ..> UpdateProjectDTO : update()
    SprintService ..> SprintInterface : uses
    TaskService ..> TaskInterface : uses
    UserService ..> UserInterface : uses
    AuthService ..> UserInterface : uses
    AuthService ..> LoginDTO : login()
```

---

## 4. Architecture diagram

```mermaid
flowchart TD
    subgraph Browser["Client browser"]
        subgraph App["Vue 3 application"]
            Router["Vue Router\nGuards: requiresAuth / requiresAdmin"]
            Views["Views (src/views)\nOne SFC per route, PascalCase + View suffix"]
            Components["Components (src/components/&lt;feature&gt;)\nPascalCase + Component suffix"]
            Stores["Pinia Stores (src/stores)\nuse&lt;Entity&gt;Store() — data only"]
            Services["Services (src/services)\nPascalCase classes, static methods"]
            Interfaces["Interfaces &amp; DTOs\nsrc/interfaces · src/dtos"]
            Seeders["Seeders (src/seeders)\nMock data per entity"]
            PiniaConfig["PiniaConfig.init()"]
        end
        LocalStorage[("LocalStorage\npiniaState key")]
    end

    ChartJS["Chart.js"]
    CountUp["countup.js"]

    Router --> Views
    Views --> Components
    Views --> Services
    Components --> ChartJS
    Components --> CountUp
    Services --> Stores
    Services --> Interfaces
    Stores --> Interfaces
    Seeders --> PiniaConfig
    PiniaConfig --> Stores
    PiniaConfig <--> LocalStorage
```

`PiniaConfig.init()` seeds every store from its seeder on first load, or restores the whole Pinia state tree from the `piniaState` LocalStorage key on later loads, then deep-watches it to persist any change. No service or store touches `localStorage` directly — see [[Programming Rules]].
