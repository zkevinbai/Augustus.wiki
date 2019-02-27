# HTML Endpoint
* `GET /` `StaticPagesController#root` 

# API Endpoints
## users
* `POST /api/users` - sign up
* `DELETE /api/users/:id` - delete account

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## notebooks
* `GET /api/notebooks` - notebooks index
* `GET /api/notebooks/:id` - notebook show
* `POST /api/notebooks` - create notebook
* `PATCH /api/notebooks` - edit notebook title
* `DELETE /api/notebooks/:id` - delete notebook

## notes
* `GET /api/notes` - notes index
* `GET /api/notes/:id` - note show
* `POST /api/notes` - create note
* `PATCH /api/notes` - edit note
* `DELETE /api/notes/:id` - delete note

## tags
* `GET /api/tags` - tags index
* `GET /api/tags/:id` - tags show
* `POST /api/tags` - create tag
* `PATCH /api/tag` - edit tag 
* `DELETE /api/tag/:id` - delete tag

## taggings

Note: Evernote does not have tag editing, but I think it is a logical addition
