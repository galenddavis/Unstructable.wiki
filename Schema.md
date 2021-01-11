# Postgres Database Schema

***

## `users`

| column name | data type | details |
|---|---|---|
| id | integer | not null, unique, primary key |
| username | string | not null, indexed, unique |
| occupation | string | not null |
| user_bio | text | |
| website | string | |
| password_digest| string | not null |
| session_token | string | not_null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username for searching (unique)
* index on session_token (unique)
* User has many projects (id = projects: author_id)

## `projects`

| column name | data type | details |
|---|---|---|
| id | integer | not null, unique, primary key |
| title | string | not null |
| body | text | not null | *Ask josh about. If body is spread across steps that are created separately, should those be separate columns? 
| author_id | integer | not null, unique, indexed, foreign key|
| category | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* Project belongs to user (author_id = users: id)
* index on author id for searching. 

## `favorites`

| column name | data type | details |
|---|---|---|
| id |integer | not null, primary key|
| project_id | integer |not null, unique, foreign key|
| user_id | integer | not_null, unique, foreign key| 

| created_at | datetime | not null |
| updated_at | datetime | not null |

* User has_many favorite projects (through user_id)
* favorite has_one project (through project_id)
\






