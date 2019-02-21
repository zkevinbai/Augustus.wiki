```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "octavian@julia.com"
      },
    },
    tags: {
      1: {
        id: 1,
        tag_text: "economics",
      },
      2: {
        id: 2,
        tag_text: "programming",
      },
      3: {
        id: 3,
        tag_text: "books",
      },
    },
    notes: {
      11: {
        id: 11,
        note_body: " The substantial consumption of economic goods is possible only when there is substantial 
                     production of economic goods, and sub­stantial production these days depends upon greater use 
                     of technologies. In a narrower sense, therefore, it may be said that economic development    
                     refers to the extensive application of inanimate power and other tech­nologies to the >  > .                    
                     production and distribution of economic goods.",
      },
    }
    note_tags_join: {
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
  },
  session: { currentUserId: 25 }
}
```