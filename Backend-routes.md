# HTML
* `GET /` `StaticPagesController#root`

***

# API Endpoints
## `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `scopes`
* `GET /api/scopes` - returns relevant scopes(filtered by `type`)
* `GET /api/scopes/:id` - returns a scope
* `POST /api/scopes` - creates a scope
* `PATCH /api/scopes/:id` - edits a scope
* `DELETE /api/scopes/:id` - removes a scope
* `GET /api/scopes/:id/todo_lists` - returns all the todo lists for the scope
* `POST /api/scopes/:id/todo_lists` - creates a new todo list for the scope
* `PATCH /api/scopes/:id/todo_lists/:id` - edits a todo list for the scope
* `DELETE /api/scopes/:id/todo_lists/:id` - deletes a todo list for the scope
* `GET /api/scopes/:id/messages` - returns all the messages for the scope
* `POST /api/scopes/:id/messages` - creates a new message for the scope
* `PATCH /api/scopes/:id/messages/:id` - edits a message for the scope
* `DELETE /api/scopes/:id/messages/:id` - deletes a message for the scope
* `GET /api/scopes/:id/events` - returns all the events for the scope
* `POST /api/scopes/:id/events` - creates a new event for the scope
* `PATCH /api/scopes/:id/events/:id` - edits a event for the scope
* `DELETE /api/scopes/:id/events/:id` - deletes a event for the scope
