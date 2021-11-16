# API Routes

## `/projects`
A logged in user may view, create, edit, and delete a project that you own

* `GET /projects`
* `POST /projects`
* `PATCH /projects/:project_id`
* `DELETE /projects/:project_id`

## `/roles`
A logged in user may view, create, edit, and delete a role that they own
* `GET /roles`
* `POST /roles`
* `PATCH /roles/:role_id`
* `DELETE /roles/:roles_id`

## `/users`
A logged in user may view their projects page

* `GET /users/:userId/projects`