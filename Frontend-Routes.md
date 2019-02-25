Frontend Components are organized as follows:

# Root
* App
  + Navigation Section
      - User Profile
      - Search Bar
      - New Note Button
      - Shortcuts
      - All Notes
      - Notebooks
      - Tags
      - Trash
      - Premium
  + Notebook Section
      - All Notes/ Notebook Title
      - Notes Index
  + Note Section
      - Header Navigation
      - Note Editor
      - Tags Navigation

# Routes
## Landing Page
`/`
  + `Splash`

## Session Forms
`/signup`
  + `SessionForm`

`/login`
  + `SessionForm`

## Notebooks
`/notebooks`
  + `NotebooksIndex`

`/notebooks/:id`
  + `NotebookShow`

`/notebooks/:edit`
  + `NotebookEdit`

## Notes
`/notes`
  + `NotesIndex`

`/notes/:id`
  + `NoteShow`

`/notes/:edit`
  + `NoteEdit`

## Tags
`/tags`
  + `TagsIndex`

`/tags/:id`
  + `TagShow`

`/tags/:edit`
  + `TagEdit`
