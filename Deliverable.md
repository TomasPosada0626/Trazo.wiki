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

<?xml version='1.0' encoding='utf-8'?>
<mxfile host="app.diagrams.net">
  <diagram name="Trazo - Arquitectura" id="trazoArch">
    <mxGraphModel dx="2400" dy="1800" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="2500" pageHeight="2700" math="0" shadow="0" background="#000000">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="cliente_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="Cliente">
          <mxGeometry as="geometry" x="40" y="40" width="260" height="260" />
        </mxCell>
        <mxCell id="cli_phone" style="shape=mxgraph.mockup.icons.phone;fillColor=none;strokeColor=#ffffff;" parent="1" vertex="1">
          <mxGeometry as="geometry" x="70" y="90" width="40" height="70" />
        </mxCell>
        <mxCell id="cli_laptop" style="shape=mxgraph.mockup.icons.laptop2;fillColor=none;strokeColor=#ffffff;" parent="1" vertex="1">
          <mxGeometry as="geometry" x="150" y="90" width="70" height="55" />
        </mxCell>
        <mxCell id="cli_chrome" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="Chrome">
          <mxGeometry as="geometry" x="70" y="190" width="80" height="40" />
        </mxCell>
        <mxCell id="cli_safari" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="Safari">
          <mxGeometry as="geometry" x="170" y="190" width="80" height="40" />
        </mxCell>
        <mxCell id="server_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="Server">
          <mxGeometry as="geometry" x="340" y="40" width="2050" height="2450" />
        </mxCell>
        <mxCell id="frontend_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="Frontend">
          <mxGeometry as="geometry" x="380" y="90" width="1980" height="2360" />
        </mxCell>
        <mxCell id="router_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/router (V)">
          <mxGeometry as="geometry" x="480" y="150" width="420" height="98" />
        </mxCell>
        <mxCell id="router_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="index.ts  (routes: home, login, /app + dashboard/projects/sprints/tasks/users)">
          <mxGeometry as="geometry" x="490" y="194" width="400" height="44" />
        </mxCell>
        <mxCell id="views_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/views (VM / V)">
          <mxGeometry as="geometry" x="480" y="308" width="420" height="648" />
        </mxCell>
        <mxCell id="views_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="home/HomeView.vue">
          <mxGeometry as="geometry" x="490" y="352" width="400" height="34" />
        </mxCell>
        <mxCell id="views_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="login/LoginView.vue">
          <mxGeometry as="geometry" x="490" y="392" width="400" height="34" />
        </mxCell>
        <mxCell id="views_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="dashboard/DashboardView.vue">
          <mxGeometry as="geometry" x="490" y="432" width="400" height="34" />
        </mxCell>
        <mxCell id="views_3" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="projects/ProjectsIndexView.vue">
          <mxGeometry as="geometry" x="490" y="472" width="400" height="34" />
        </mxCell>
        <mxCell id="views_4" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="projects/ProjectsCreateView.vue">
          <mxGeometry as="geometry" x="490" y="512" width="400" height="34" />
        </mxCell>
        <mxCell id="views_5" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="projects/ProjectsEditView.vue">
          <mxGeometry as="geometry" x="490" y="552" width="400" height="34" />
        </mxCell>
        <mxCell id="views_6" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="sprints/SprintsIndexView.vue">
          <mxGeometry as="geometry" x="490" y="592" width="400" height="34" />
        </mxCell>
        <mxCell id="views_7" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="sprints/SprintsCreateView.vue">
          <mxGeometry as="geometry" x="490" y="632" width="400" height="34" />
        </mxCell>
        <mxCell id="views_8" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="sprints/SprintsEditView.vue">
          <mxGeometry as="geometry" x="490" y="672" width="400" height="34" />
        </mxCell>
        <mxCell id="views_9" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="tasks/TasksIndexView.vue">
          <mxGeometry as="geometry" x="490" y="712" width="400" height="34" />
        </mxCell>
        <mxCell id="views_10" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="tasks/TasksCreateView.vue">
          <mxGeometry as="geometry" x="490" y="752" width="400" height="34" />
        </mxCell>
        <mxCell id="views_11" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="tasks/TasksEditView.vue">
          <mxGeometry as="geometry" x="490" y="792" width="400" height="34" />
        </mxCell>
        <mxCell id="views_12" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="users/UsersIndexView.vue">
          <mxGeometry as="geometry" x="490" y="832" width="400" height="34" />
        </mxCell>
        <mxCell id="views_13" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="users/UsersCreateView.vue">
          <mxGeometry as="geometry" x="490" y="872" width="400" height="34" />
        </mxCell>
        <mxCell id="views_14" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="users/UsersEditView.vue">
          <mxGeometry as="geometry" x="490" y="912" width="400" height="34" />
        </mxCell>
        <mxCell id="components_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/components (VM / V)">
          <mxGeometry as="geometry" x="480" y="1016" width="420" height="768" />
        </mxCell>
        <mxCell id="components_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="layout/AppLayout.vue">
          <mxGeometry as="geometry" x="490" y="1060" width="400" height="34" />
        </mxCell>
        <mxCell id="components_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="layout/AppSidebar.vue">
          <mxGeometry as="geometry" x="490" y="1100" width="400" height="34" />
        </mxCell>
        <mxCell id="components_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="dashboard/BarChart.vue">
          <mxGeometry as="geometry" x="490" y="1140" width="400" height="34" />
        </mxCell>
        <mxCell id="components_3" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="dashboard/PieChart.vue">
          <mxGeometry as="geometry" x="490" y="1180" width="400" height="34" />
        </mxCell>
        <mxCell id="components_4" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="dashboard/StatCard.vue">
          <mxGeometry as="geometry" x="490" y="1220" width="400" height="34" />
        </mxCell>
        <mxCell id="components_5" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="projects/ProjectForm.vue">
          <mxGeometry as="geometry" x="490" y="1260" width="400" height="34" />
        </mxCell>
        <mxCell id="components_6" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="projects/ProjectMembers.vue">
          <mxGeometry as="geometry" x="490" y="1300" width="400" height="34" />
        </mxCell>
        <mxCell id="components_7" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="sprints/SprintForm.vue">
          <mxGeometry as="geometry" x="490" y="1340" width="400" height="34" />
        </mxCell>
        <mxCell id="components_8" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="tasks/TaskForm.vue">
          <mxGeometry as="geometry" x="490" y="1380" width="400" height="34" />
        </mxCell>
        <mxCell id="components_9" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="users/UserForm.vue">
          <mxGeometry as="geometry" x="490" y="1420" width="400" height="34" />
        </mxCell>
        <mxCell id="components_10" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ui/BrandMark.vue">
          <mxGeometry as="geometry" x="490" y="1460" width="400" height="34" />
        </mxCell>
        <mxCell id="components_11" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ui/DataTable.vue">
          <mxGeometry as="geometry" x="490" y="1500" width="400" height="34" />
        </mxCell>
        <mxCell id="components_12" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ui/IdChip.vue">
          <mxGeometry as="geometry" x="490" y="1540" width="400" height="34" />
        </mxCell>
        <mxCell id="components_13" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ui/PageHeader.vue">
          <mxGeometry as="geometry" x="490" y="1580" width="400" height="34" />
        </mxCell>
        <mxCell id="components_14" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ui/PanelCard.vue">
          <mxGeometry as="geometry" x="490" y="1620" width="400" height="34" />
        </mxCell>
        <mxCell id="components_15" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ui/SelectField.vue">
          <mxGeometry as="geometry" x="490" y="1660" width="400" height="34" />
        </mxCell>
        <mxCell id="components_16" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ui/StatusBadge.vue">
          <mxGeometry as="geometry" x="490" y="1700" width="400" height="34" />
        </mxCell>
        <mxCell id="components_17" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ui/TextField.vue">
          <mxGeometry as="geometry" x="490" y="1740" width="400" height="34" />
        </mxCell>
        <mxCell id="dtos_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/dtos (M)">
          <mxGeometry as="geometry" x="1440" y="150" width="420" height="368" />
        </mxCell>
        <mxCell id="dtos_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="CreateProjectDTO.ts">
          <mxGeometry as="geometry" x="1450" y="194" width="400" height="34" />
        </mxCell>
        <mxCell id="dtos_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="UpdateProjectDTO.ts">
          <mxGeometry as="geometry" x="1450" y="234" width="400" height="34" />
        </mxCell>
        <mxCell id="dtos_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="CreateSprintDTO.ts">
          <mxGeometry as="geometry" x="1450" y="274" width="400" height="34" />
        </mxCell>
        <mxCell id="dtos_3" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="UpdateSprintDTO.ts">
          <mxGeometry as="geometry" x="1450" y="314" width="400" height="34" />
        </mxCell>
        <mxCell id="dtos_4" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="CreateTaskDTO.ts">
          <mxGeometry as="geometry" x="1450" y="354" width="400" height="34" />
        </mxCell>
        <mxCell id="dtos_5" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="UpdateTaskDTO.ts">
          <mxGeometry as="geometry" x="1450" y="394" width="400" height="34" />
        </mxCell>
        <mxCell id="dtos_6" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="CreateUserDTO.ts">
          <mxGeometry as="geometry" x="1450" y="434" width="400" height="34" />
        </mxCell>
        <mxCell id="dtos_7" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="UpdateUserDTO.ts">
          <mxGeometry as="geometry" x="1450" y="474" width="400" height="34" />
        </mxCell>
        <mxCell id="interfaces_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/interfaces (M)">
          <mxGeometry as="geometry" x="1440" y="568" width="420" height="208" />
        </mxCell>
        <mxCell id="interfaces_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ProjectInterface.ts">
          <mxGeometry as="geometry" x="1450" y="612" width="400" height="34" />
        </mxCell>
        <mxCell id="interfaces_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="SprintInterface.ts">
          <mxGeometry as="geometry" x="1450" y="652" width="400" height="34" />
        </mxCell>
        <mxCell id="interfaces_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="TaskInterface.ts">
          <mxGeometry as="geometry" x="1450" y="692" width="400" height="34" />
        </mxCell>
        <mxCell id="interfaces_3" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="UserInterface.ts">
          <mxGeometry as="geometry" x="1450" y="732" width="400" height="34" />
        </mxCell>
        <mxCell id="services_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/services (M)">
          <mxGeometry as="geometry" x="1440" y="826" width="420" height="288" />
        </mxCell>
        <mxCell id="services_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="AuthService.ts">
          <mxGeometry as="geometry" x="1450" y="870" width="400" height="34" />
        </mxCell>
        <mxCell id="services_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="ProjectService.ts">
          <mxGeometry as="geometry" x="1450" y="910" width="400" height="34" />
        </mxCell>
        <mxCell id="services_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="SprintService.ts">
          <mxGeometry as="geometry" x="1450" y="950" width="400" height="34" />
        </mxCell>
        <mxCell id="services_3" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="TaskService.ts">
          <mxGeometry as="geometry" x="1450" y="990" width="400" height="34" />
        </mxCell>
        <mxCell id="services_4" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="UserService.ts">
          <mxGeometry as="geometry" x="1450" y="1030" width="400" height="34" />
        </mxCell>
        <mxCell id="services_5" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="DashboardService.ts">
          <mxGeometry as="geometry" x="1450" y="1070" width="400" height="34" />
        </mxCell>
        <mxCell id="stores_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/stores (M)">
          <mxGeometry as="geometry" x="1440" y="1164" width="420" height="248" />
        </mxCell>
        <mxCell id="stores_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="authstore.ts">
          <mxGeometry as="geometry" x="1450" y="1208" width="400" height="34" />
        </mxCell>
        <mxCell id="stores_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="projectstore.ts">
          <mxGeometry as="geometry" x="1450" y="1248" width="400" height="34" />
        </mxCell>
        <mxCell id="stores_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="sprintstore.ts">
          <mxGeometry as="geometry" x="1450" y="1288" width="400" height="34" />
        </mxCell>
        <mxCell id="stores_3" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="taskstore.ts">
          <mxGeometry as="geometry" x="1450" y="1328" width="400" height="34" />
        </mxCell>
        <mxCell id="stores_4" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="userstore.ts">
          <mxGeometry as="geometry" x="1450" y="1368" width="400" height="34" />
        </mxCell>
        <mxCell id="seeders_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/seeders (M)">
          <mxGeometry as="geometry" x="1440" y="1462" width="420" height="208" />
        </mxCell>
        <mxCell id="seeders_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="projectseeder.ts">
          <mxGeometry as="geometry" x="1450" y="1506" width="400" height="34" />
        </mxCell>
        <mxCell id="seeders_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="sprintseeder.ts">
          <mxGeometry as="geometry" x="1450" y="1546" width="400" height="34" />
        </mxCell>
        <mxCell id="seeders_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="taskseeder.ts">
          <mxGeometry as="geometry" x="1450" y="1586" width="400" height="34" />
        </mxCell>
        <mxCell id="seeders_3" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="userseeder.ts">
          <mxGeometry as="geometry" x="1450" y="1626" width="400" height="34" />
        </mxCell>
        <mxCell id="utils_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/utils (M)">
          <mxGeometry as="geometry" x="480" y="1844" width="300" height="168" />
        </mxCell>
        <mxCell id="utils_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="date.ts">
          <mxGeometry as="geometry" x="490" y="1888" width="280" height="34" />
        </mxCell>
        <mxCell id="utils_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="id.ts">
          <mxGeometry as="geometry" x="490" y="1928" width="280" height="34" />
        </mxCell>
        <mxCell id="utils_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="labels.ts">
          <mxGeometry as="geometry" x="490" y="1968" width="280" height="34" />
        </mxCell>
        <mxCell id="assets_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/assets (M)">
          <mxGeometry as="geometry" x="820" y="1844" width="300" height="88" />
        </mxCell>
        <mxCell id="assets_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="css/input.css">
          <mxGeometry as="geometry" x="830" y="1888" width="280" height="34" />
        </mxCell>
        <mxCell id="root_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1" value="src/ (M)">
          <mxGeometry as="geometry" x="1160" y="1844" width="300" height="168" />
        </mxCell>
        <mxCell id="root_0" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="PiniaConfig.ts">
          <mxGeometry as="geometry" x="1170" y="1888" width="280" height="34" />
        </mxCell>
        <mxCell id="root_1" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="main.ts">
          <mxGeometry as="geometry" x="1170" y="1928" width="280" height="34" />
        </mxCell>
        <mxCell id="root_2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="App.vue">
          <mxGeometry as="geometry" x="1170" y="1968" width="280" height="34" />
        </mxCell>
        <mxCell id="e_req" style="endArrow=block;html=1;strokeColor=#ffff00;fontColor=#ffff00;rounded=0;" parent="1" edge="1" source="cli_chrome" target="router_grp" value="Request&#10;(HTTPS)">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_res" style="endArrow=block;html=1;strokeColor=#ffff00;fontColor=#ffff00;rounded=0;" parent="1" edge="1" source="router_grp" target="cli_safari" value="Response&#10;(HTTPS)">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_router_views" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;startArrow=block;" parent="1" edge="1" source="router_grp" target="views_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_views_components" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="views_grp" target="components_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_views_dtos" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="views_grp" target="dtos_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_components_interfaces" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="components_grp" target="interfaces_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_dtos_services" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="dtos_grp" target="services_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_interfaces_services" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="interfaces_grp" target="services_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_services_stores" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;startArrow=block;" parent="1" edge="1" source="services_grp" target="stores_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_stores_seeders" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="stores_grp" target="seeders_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_views_utils" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="views_grp" target="utils_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_views_assets" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="views_grp" target="assets_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_utils_root" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="utils_grp" target="root_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_assets_root" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="assets_grp" target="root_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_seeders_root" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;" parent="1" edge="1" source="seeders_grp" target="root_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="e_stores_root" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;startArrow=block;" parent="1" edge="1" source="stores_grp" target="root_grp">
          <mxGeometry as="geometry" relative="1" />
        </mxCell>
        <mxCell id="legend_grp" style="rounded=1;whiteSpace=wrap;html=1;verticalAlign=top;fontStyle=1;fontSize=14;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;arcSize=6;" parent="1" vertex="1">
          <mxGeometry as="geometry" x="40" y="320" width="320" height="260" />
        </mxCell>
        <mxCell id="legend_title" style="rounded=1;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=13;fontStyle=1;align=left;" parent="1" vertex="1" value="layer">
          <mxGeometry as="geometry" x="60" y="340" width="90" height="30" />
        </mxCell>
        <mxCell id="legend_title2" style="rounded=0;whiteSpace=wrap;html=1;fontColor=#ffffff;strokeColor=#ffffff;fillColor=none;fontSize=11;align=center;" parent="1" vertex="1" value="Class/File">
          <mxGeometry as="geometry" x="170" y="340" width="120" height="30" />
        </mxCell>
        <mxCell id="legend_comm" style="endArrow=block;html=1;strokeColor=#ffffff;fontColor=#ffffff;rounded=0;startArrow=block;" parent="1" vertex="1">
          <mxGeometry as="geometry" x="60" y="410" width="0" height="0" />
        </mxCell>
        <mxCell id="legend_txt1" style="text;html=1;fontColor=#ffffff;fontSize=11;align=left;" parent="1" vertex="1" value="Communication">
          <mxGeometry as="geometry" x="60" y="420" width="120" height="20" />
        </mxCell>
        <mxCell id="legend_txt2" style="text;html=1;fontColor=#ffffff;fontSize=11;align=left;" parent="1" vertex="1" value="Request/Response">
          <mxGeometry as="geometry" x="200" y="420" width="140" height="20" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
