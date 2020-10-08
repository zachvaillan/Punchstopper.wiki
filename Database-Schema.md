## `users`
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key, unique     |
| name            | string    | not null                  |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `projects`
| Column Name | Data Type | Details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key, unique                  |
| title       | string    | not null                               |
| description | string    | not null                               |
| end_date    | data      | not null                               |
| funding_goal| integer   | not null                               |
| funding_amnt| integer   |                                        |
| owner_id    | integer   | not null, indexed, foreign key         |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |
* owner_id references users
* index on owner_id
* rewards id references rewards 
* index on reward_id

## `backs`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key, unique          |
| backer_id   | integer   | not null, indexed, foreign key |
| project_id  | integer   | not null, indexed, foreign key |
| reward_id   | integer   | unique, indexed, foreign key   |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `rewards`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key, unique |
| min_amount  | integer   | not null              |
| title       | string    | not null              |
| delivery_date| date     | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |