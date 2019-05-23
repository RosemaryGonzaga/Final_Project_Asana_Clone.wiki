# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `work_email`      | string    | not null, indexed, unique |
| `personal_email`  | string    |                           |         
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
| `layout`             | string    | not null                       |
| `privacy`            | string    | not null                       |
| `creator_id`         | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `creator_id` references `users`
+ index on `creator_id`  <!-- updated this! (changed from author to creator id) -->

  
## `tasks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `project_id`      | integer   | not null, indexed, foreign key |
| `assignee_id`     | integer   | not null, indexed, foreign key |
| `title`           | string    | not null                       |
| `due_date`        | string    | not null                       |  <!-- Question: should I choose a different data type? datetime? -->
| `description`     | text      |                                |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `assignee_id` references `users`  
+ `project_id` references `projects`
+ index on `[:project_id, :assignee_id], unique: true`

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