# Postgres Database Schema

***

## `users`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| username | string | not null, unique |
| password_digest| string | not null |
| session_token | string | not_null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

| column name | data type | details |
|---|---|---|
