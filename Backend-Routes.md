## HTML
- `GET` `/` `StaticPagesController#root`

## API Endpoints
## `users`
- `GET` `/api/users` - Serchable list of users.
- `POST` `/api/users` - Creates an account.

## `session`
- `POST` `/api/session` - Logs in the user.
- `DELETE` `/api/session` - Logs the user out.

## `runs`
- `GET` `/api/users/:id/runs` - Shows the runs for a specific user.
- `GET` `/api/runs/:id` - shows a specific run.
- `POST` `/api/runs` - Stores a run into the db.

## `comments`
- `POST` `/api/comments` - Creates a comment.
- `DELETE` `/api/comments/:id` - Deletes a comment.

## `cheers`
- `POST` `/api/comments` - Creates a cheer.
- `DELETE` `/api/comments` - Deletes a cheer.
