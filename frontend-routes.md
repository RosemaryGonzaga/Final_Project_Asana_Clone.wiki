## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `SideBar`
    + `Main` (main component wraps topbar, )

The following routes, defined in `App`, will render components between `SideBar` and `Main`.

+ `/`
  + `Index`
+ `/login`
  + `SessionForm`
+ `/trial`
  + `SessionForm`
+ `/:projectId`
  + `ProjectShow`      <!-- editing a form uses a modal (no url) -->
    + `ProjectListComponent`
    + `ProjectBoardComponent`       <!-- optional? -->
    + `ProjectCalendarComponent`    <!-- optional -->
+ `/:taskId`
  + `TaskShow`
+ `/tasks`
  + `TaskIndex`
    + `TaskIndexItem`

<!-- Profile settings are viewed thru modal, so no frontend route? -->