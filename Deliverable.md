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

Domain entities describe data only. Their behavior — the methods below — lives in a matching Service class (`ProjectService`, `SprintService`, `UserService`, `TaskService`), per the project's [[Programming Rules]]: an entity is a plain interface, a service is a class with static methods that operate on it.

```mermaid
classDiagram
    class Project {
        -id : String
        -name : String
        -description : String
        -status : String
        -createdAt : String
        -users : User[]
        -sprints : Sprint[]
        -tasks : Task[]
    }

    class Sprint {
        -id : String
        -name : String
        -goal : String
        -startDate : Date
        -endDate : Date
        -status : String
        -totalCommittedPoints : Integer
        -completedPoints : Integer
        -project : Project
        -tasks : Task[]
    }

    class User {
        -id : String
        -name : String
        -email : String
        -role : String
        -projects : Project[]
        -tasks : Task[]
    }

    class Task {
        -id : String
        -title : String
        -descripion : String
        -type : TaskType
        -storyPoints : Integer
        -priority : String
        -status : String
        -createdAt : Date
        -dueDate : Date
        -project : Project
        -sprint : Sprint | null
        -asignee : User | null
    }

    class ProjectService {
        +addSprint(project: Project, sprint: Sprint) : void
        +getOverallProgress(project: Project) : Float
        +getActiveSprints(project: Project) : List~Sprint~
        +addTask(project: Project, task: Task) : void
    }

    class SprintService {
        +calculateCompletionPercentage(sprint: Sprint) : Float
        +calculateVelocity(sprint: Sprint) : Float
        +getRemainingDays(sprint: Sprint) : Integer
        +getTotalCompletedPoints(sprint: Sprint) : Integer
    }

    class UserService {
        +getAssignedTasks(user: User) : List~Task~
        +getActiveProjects(user: User) : List~Project~
    }

    class TaskService {
        +updateStatus(task: Task, status: String) : void
        +assignTo(task: Task, user: User) : void
    }

    Project "1" -- "0..*" Sprint
    Project "1" -- "0..*" Task
    Project -- "0..*" User
    Sprint "0..1" -- "0..*" Task
    User "0..1" -- "0..*" Task

    ProjectService ..> Project : uses
    SprintService ..> Sprint : uses
    UserService ..> User : uses
    TaskService ..> Task : uses
```

---

## 4. Architecture diagram

```mermaid
flowchart TD
    subgraph Browser["Client browser"]
        subgraph App["Vue 3 application"]
            Router["Vue Router"]
            Views["Views\nSingle File Components"]
            Components["Reusable components\nDataTable · FilterSelect · ChartWidget"]
            Store["Pinia Store\nauthStore · projectStore · taskStore"]
            Services["Services\nauthService · projectService · taskService"]
            Models["Models\nUser · Project · Task"]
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
