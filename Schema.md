# Postgres Database Schema

***

## `users`

| column name | data type | details |
|---|---|---|
| id | integer | not null, unique, primary key |
| username | string | not null, indexed, unique |
| password_digest| string | not null |
| session_token | string | not_null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username for searching (unique)
* index on session_token (unique)
* User has many projects (via author_id on projects table)

## `projects`

| column name | data type | details |
|---|---|---|
| id | integer | not null, unique |
| title | string | not null |
| body | text | not null | *Ask josh about. If body is spread across steps that are created separately, should those be separate columns? 
| author_id | integer | not null, unique, indexed, foreign key|
| category | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users id. (project has_one user)
* index on author id for searching. 




