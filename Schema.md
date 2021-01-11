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
* User has many projects (id = projects: creator_id)

## `projects`

| column name | data type | details |
|---|---|---|
| id | integer | not null, unique, primary key |
| title | string | not null |
| body | text | not null | 
| creator_id | integer | not null, unique, indexed, foreign key|
| category | string | not null |
| favorites | integer | not null |
| views | integer | not null |
| comments | integer | |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* Project belongs to user (author_id = users: id)
* index on author id for searching. 
* Ask josh: 
  * If body is spread across steps that are created separately, should that be a separate table? 
  * Also not sure if the number of comments would be a property of the project, or if it should come from comments table. 
  * Would category need it's own table? I figured it would just be a property and the category page would filter based on that property. 

## `comments`

| column name | data type | details |
|---|---|---|
| id |integer | not null, primary key|
| project_id | integer |not null, foreign key|
| author_id | integer | not_null, foreign key| 
| type | | string | not null | 
| created_at | datetime | not null |
| updated_at | datetime | not null |

* A comment belongs to a project (project_id =  project: id)
* a comment belongs to an an author (author_id = user: id)
* A comment has a type (comment, tip, or question)


## `favorites`

| column name | data type | details |
|---|---|---|
| id |integer | not null, primary key|
| project_id | integer |not null, unique, foreign key|
| user_id | integer | not_null, unique, foreign key| 
| created_at | datetime | not null |
| updated_at | datetime | not null |

* User has_many favorite projects (through user_id)
* Favorite has_one project (through project_id)








