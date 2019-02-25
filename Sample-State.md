```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: Otto,
        profile_picture: ""
        email: "octavian@julia.com"
      },
    },
   notebooks: {
      1: {
        id: 1,
        notebook_title: "University Notes",
      },
      2: {
        id: 2,
        tag_text: "Programming",
      },
    },
    tags: {
      1: {
        id: 1,
        tag_text: "economics",
      },
      2: {
        id: 2,
        tag_text: "algorithims",
      },
      3: {
        id: 3,
        tag_text: "books",
      },
    },
    notes: {
      11: {
        id: 11,
        note_body: "The substantial consumption of economic goods is possible only when there is substantial" 
                   "production of economic goods, and sub­stantial production these days depends upon greater use"
                   "of technologies.  Economic development refers to the extensive application of inanimate power"    
                   "and other tech­nologies to the production and distribution of economic goods.",
      },
    }
    taggings: {
      1: {
        id: 1,
        tag_id: 3,
        note_id: 11,
      },
      2: {
        id: 2,
        tag_id: 1,
        note_id: 11,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    notebook: ["Notebook name already in use"]
  },
  session: { currentUserId: 25 }
}
```