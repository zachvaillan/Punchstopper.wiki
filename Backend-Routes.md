## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### Users
* `GET /api/user/:id` - returns the user's show page and their owned projects
* `POST /api/users` - sign up a new user
### Session 
* `POST /api/session` - login
* `DELETE /api/session` - logout
### Projects
* `GET /api/projects` - returns relevant projects (filtered by discover category)
* `POST /api/projects` - creates a new project
* `PATCH /api/projects/:id` - edit a project
### Rewards
### Backs