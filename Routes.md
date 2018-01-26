# Routes

## Frontend Routes
+ `/login`
+ `/signup`
+ `/notes` - view all notes, homepage
+ `/notes/new` - create a new note
+ `/notes/:id` - show and edit a note
+ `/notebooks` - view all notebooks
+ `/notebooks/new` - create a new notebook
+ `/notebooks/:id/notes` - view notes belonging to a specific notebook
+ `/tags` - view and edit all tags
+ `/tags/new` - create a new tag
+ `/tags/:id/notes` - view notes belonging to a specific tag

## API Endpoints
`### users`
+ `GET /api/users` - return the user information for the Profile component
+ `POST /api/users` - sign up

`### notes`
+ `GET /api/notes` - return all notes for a particular user (#index)
+ `GET /api/notes/new` - create a new note (#new)
+ `PATCH /api/notes/:id` - show and edit a note (#update)
+ `DELETE /api/notes/:id` - delete a note (#delete)

`### notebooks`
+ `GET /api/notebooks` - return all notebooks for a particular user (#index)
+ `GET /api/notebooks/new` - create a new notebook (#new)
+ `PATCH /api/notebooks/:id` - show and edit a notebook (#update)
+ `DELETE /api/notebooks/:id` - delete a notebook (#delete)

`### tags`
+ `GET /api/tags` - return all tags for a particular user (#index)
+ `GET /api/tags/new` - create a new tag (#new)
+ `PATCH /api/tags/:id` - show and edit a tag (#update)
+ `DELETE /api/tags/:id` - delete a tag (#delete)