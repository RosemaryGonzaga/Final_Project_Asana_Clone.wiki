# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `primary_email`   | string    | not null, indexed, unique |        
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `full_name`       | string    | not null                  |
| `photo_url`       | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `work_email, unique: true`
+ index on `session_token, unique: true`
  
## `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | text      |                                |
| `layout`             | string    | not null                       |
| `privacy`            | string    | not null                       |
| `due_on`             | datetime  |                                |
| `completed`          | boolean   |                                |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `creator_id` references `users`
+ index on `creator_id`  <!-- updated this! (changed from author to creator id) -->


## `sections`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `project_id`      | integer   |           indexed, foreign key |
| `assignee_id`     | integer   |           indexed, foreign key |
| `name`            | string    | not null                       |
| `layout`          | string    | not null                       |
| `due_on`          | datetime  |                                |
| `completed`       | boolean   |                                |
| `completed_at`    | datetime  |                                |  
| `description`     | text      |                                |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `assignee_id` references `users`  
+ `project_id` references `projects`
+ index on `[:project_id, :assignee_id]`
  
## `tasks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `project_id`      | integer   |           indexed, foreign key |
| `section_id`      | integer   |           indexed, foreign key |
| `assignee_id`     | integer   |           indexed, foreign key |
| `name`            | string    | not null                       |
| `due_on`          | datetime  |                                |
| `completed`       | boolean   |                                |
| `completed_at`    | datetime  |                                |  
| `description`     | text      |                                |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `assignee_id` references `users`  
+ `project_id` references `projects`
+ `section_id` references `sections`
+ index on `[:project_id, :assignee_id, :section_id]`

## `teams`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed              |
| `description`     | text      |                                |   
| `privacy`         | string    |                                |   

+ index on `name`


## `team_memberships`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `team_id`         | integer   | not null, indexed, foreign key |

+ `user_id` references `users`  
+ `team_id` references `teams`
+ index on `[:team_id, :user_id]`