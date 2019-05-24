# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects` - returns all projects to which a user has access
+ `GET /api/projects/:id` - returns a specific project
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edit or archive a project
+ `DELETE /api/projects/:id` - delete a project

### `tasks` 
<!-- Each task only exists w/in the context of a project. -->
<!-- Does this mean I need to nest the route under projects? -->
+ `GET /api/tasks` - returns all tasks assigned to a user
+ `GET /api/tasks/:id` - returns a specific task and its details
+ `POST /api/tasks/:id` - creates a task or subtask  <!-- Need to add subtask col to schema (or parent task) -->
+ `PATCH /api/tasks/:id` - edit a task
+ `DELETE /api/tasks/:id` - delete a task

### `teams`
+ `GET /api/teams` - returns all teams that are visible to a user
+ `GET /api/teams/:id` - returns a specific team
+ `POST /api/teams/:id` - create a team
+ `PATCH /api/tasks/:id` - edit a team
+ `DELETE /api/teams/:id` - delete a team