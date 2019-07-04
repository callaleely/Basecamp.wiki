# Database Schema
### users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null                  |
| `title`           | string    |                           |
| `company`         | string    | unique                    |
| `status`          | string    |                           |
| `session_token`   | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

### scopes
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `name`          | string    | not null              |
| `type`          | string    | not null, indexed, unique     |
| `subscriber_id` | integer   | foreign key           |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
* `subscriber_id` references `users`
* indexed on `type, unique: true`


### todo_lists
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `title`       | string    | not null, indexed                      |
| `body`        | string    |                                        |
| `creator_id`     | integer   | not null, foreign key                  |
| `due_date`    | date      |                                        |
| `scope_id`    | integer   | not null, indexed, unique, foreign key |
| `created_at` | datetime  | not null                               |
| `updated_at`  | datetime  | no null                                |
* `creator_id` references `users`
* `scope_id` references `scopes`
* index on `:title`
* index on `:scope_id, unique: true`


### todos
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `title`         | string    | not null                       |
| `list_id`       | integer   | not null, indexed, foreign key |
| `creator_id`    | integer   | not null, foreign key          |
| `owner_id`      | integer   | foreign key                    |
| `subscriber_id` | integer   | foreign key                    |
| `due_date`      | date      |                                |
| `notes`         | string    |                                |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* `list_id` references 'todo_lists'
* `creator_id` references 'users'
* `owner_id` references 'users'
* `subscriber_id` references 'users'
* indexed on `list_id, unique: true`

### messages
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `title`         | string    | not null                       |
| `body`          | string    |                                |
| `scope_id`      | integer   | not null, indexed, unique, foreign key |
| `creator_id`    | integer   | not null, foreign key          |
| `subscriber_id` | integer   | foreign key                    |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* `scope_id` references `scopes`
* `creator_id` references `users`
* `subscriber_id` references `users`
* indexed on `creator_id, unique: true`

### events
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `name`          | string    | not null, indexed     |
| `scope_id`      | integer   | not null, indexed, unique, foreign key |
| `start`         | datetime  | not null              |
| `end`           | datetime  | not null              |
| `repeat`        | string    | not null              |
| `creator_id`    | integer   | not null, foreign key |
| `subscriber_id` | integer   | foreign key           |
| `notes`         | string    |                       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |
* `scope_id` references `scopes`
* `creator_id` references `users`
* `subscriber_id` references `users`
* indexed on `name`
* indexed on `scope_id, unique: true`