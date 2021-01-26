# Postgres Database Schema

***

## `users`

| column name | data type | details |
|---|---|---|
| id | integer | not null, unique, primary key |
| username | string | not null, indexed, unique |
| occupation | string | not null |
| email | string | not null, unique |
| location | string | |
| user_bio | text | |
| website | string | |
| password_digest| string | not null |
| session_token | string | not_null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username for searching (unique)
* index on session_token (unique)
* User `has_many` projects (id = projects: creator_id)

## `followers`
| column name | data type | details |
|---|---|---|
| user_id | integer | not null, unique, foreign key |
| following_id | integer | not null, unique, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* Followers `belongs_to` user (user_id = users: id)
* User `has_many` followed users (following_id = followed user: id)
* Ask Josh:
  * Do I actually need this table, or is this just a generated joins table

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
| created_at | datetime | not null |
| updated_at | datetime | not null |

* Favorites is an array of users who have favorited this project. 
* Project `belongs_to` user (creator_id = users: id)
* Project `has_many` comments (id = comments: project_id)
* A Project `has many` tags (id = tag: project_id)
* index on creator_id for searching. 
* Ask josh: 
  * If body is spread across steps that are created separately, should that be a separate table? 
  * Also not sure if the number of comments would be a property of the project, or if it should come from comments table. 
  * Would category need it's own table? I figured it would just be a property and the category page would filter based on that property. 

## `tags`

| column name | data type | details |
|---|---|---|
| id | integer | not null |
| body | string | not null |
| project_id | integer| not null, foreign key |

* A Tag `belongs to` a project ( project_id = project :id )

## `steps`

| column name | data type | details |
|---|---|---|
| id | integer | not null, unique, primary key |
| title | string | not null |
| body | text | not null | 
| media | string/link | |
| project_id | integer | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* Step `belongs_to` project (project_id = project: id)

## `comments`

| column name | data type | details |
|---|---|---|
| id |integer | not null, primary key|
| project_id | integer |not null, foreign key|
| author_id | integer | not_null, foreign key| 
| body | string | not null |
| comment_style | | string | not null | 
| created_at | datetime | not null |
| updated_at | datetime | not null |

* A comment `belongs_to` a project (project_id =  project: id)
* a comment `belongs_to` an an author (author_id = user: id)
* A comment `has_one` `comment_style` (comment, tip, or question)


## `favorites`

| column name | data type | details |
|---|---|---|
| id |integer | not null, primary key|
| project_id | integer |not null, unique, foreign key|
| user_id | integer | not_null, unique, foreign key| 
| created_at | datetime | not null |
| updated_at | datetime | not null |

* User `has_many` favorite projects (through user_id)
* Favorite `has_one` project (through project_id)
* Favorite `belongs_to` project (project_id = projects: id)








