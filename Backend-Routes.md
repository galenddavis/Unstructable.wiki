# Backend Notes

## HTML

* `GET /` `StaticPagesController#root`

### `users`
* `GET /api/users/:id` - Returns specific users' info from users table.
* `POST /api/users`- Sign up feature. 
* `PATCH /api/users/:id`- Edit a user. 
* `GET /api/users/followers/:following_id`- Get a list of users the current user follows. 

### `session`
*`POST /api/session` - Creates a new session for login. 
* `DELETE /api/session` - Deletes session data at logout. 

### `projects`
* `GET /api/projects` - Get all projects' data, can be sorted according to favorites/views. 
* `GET /api/projects/:id` - Project show page, includes comments from that project.
* `GET /api/category/:category_id/projects` - Get all projects in a certain category. 
* `POST /api/projects` - Submits new lesson form and adds it to the lessons db table. 
* `PATCH /api/projects/:id` - Allows for editing an existing lesson. 
* `DELETE /api/projects/:id` - Removes a project from the db. 
* ~~`GET /api/projects/comments/:project_id` - Get all the comments for a specific post.~~ 

### `steps`
* ~~`GET /api/projects/:project_id/steps` - Get all the steps for a specified project.~~
* `POST /api/projects/:project_id/steps` - Submits step create form to add step to specified project. 
* `PATCH /api/steps/:id` - Allows for editing an existing step in a specific project. 
* `DELETE /api/steps/:id` - Removes a project from a project in the db. 

* Ask Josh, should those first two technically be a part of the projects routes since they will always be called in direct relation to a specific project?

### `comments`
* `POST /api/comments/:project_id` - Posts a comment on a project
* `PATCH /api/comments/:id` - Updates a comment.
* `DELETE /api/comments/:id` - Deletes a comment. 

