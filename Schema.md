# Database Schema
### users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null                  |
| `title`           | string    |                           |
| `company`         | string    |                           |
| `status`          | string    |                           |
| `session_token`   | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username`, `unique: true`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`



### projects
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null, indexed     |
| `members_id`  | integer   | not null              |
| `event_id`    | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |