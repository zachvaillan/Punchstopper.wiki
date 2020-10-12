## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### Users
* `GET /api/user/:user_id` - returns the user's show page and their owned projects
* `POST /api/users` - sign up a new user
### Session 
* `POST /api/session` - login
* `DELETE /api/session` - logout
### Projects
* `GET /api/projects` - returns relevant projects (filtered by discover category)
* `GET /api/projects/:project_id` - returns a project
* `POST /api/projects` - create a new project
* `PATCH /api/projects/:project_id` - edit a project
* `DELETE /api/projects/:project_id` - delete a project
### Rewards
* `GET /api/projects/project_id/rewards` - returns relevant rewards
* `GET /api/projects/project_id/rewards/:reward_id` - returns a reward
* `POST /api/projects/:reward_id` - create a reward
### Backs
* `POST /api/projects/project_id/rewards/:reward_id` - create a back