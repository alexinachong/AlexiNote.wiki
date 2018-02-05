# Sample State

## Version 2 (02/02/2018):
```
{
  entities: {
    notebooks: {
      1: {
        id: 1,
        notebook_title: "Rails Notes",
        author_id: 11,
        note_ids: [1, 2, 3]
      }
    },
    notes: {
      1: {
        id: 1,
        note_title: "W4D5 Lecture",
        body: "Know authentication for assessment.",
        tag_ids: [1, 2]
      }
    },
    tags: {
      1: {
        id: 1, 
        tag: "app academy"
      }
    },
    users: {
      11: {
        id: 11,
        username: "journalista"
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    note_form: ["Note cannot be blank"],
  },
  session: {
    id: 57,
    username: "go_bears"
  }
}
```

## Version 1 (01/24/2018):
```
{
  entities: {
    notebooks: {
      1: {
        id: 1,
        notebook_title: "Rails Notes",
        author_id: 11,
        notes: {
          1: {
            id: 1,
            note_title: "W4D5 Lecture",
            body: "Know authentication for assessment.",
            tags: {
              1: {
                id: 1, 
                tag: "app academy"
              }, 
              2: {
                id: 2, 
                tag: "study tips"
              },
              3: {
                id: 3, 
                tag: "to do"
              }
            }
          },
          2: {
            id: 2,
            note_title: "W5D1 Lecture",
            body: "Practice!",
            tags: {
              4: {
                id: 4, 
                tag: "app academy"
              }, 
              5: {
                id: 5, 
                tag: "study tips"
              }
            }
          }
        }
      },
      2: {
        id: 2,
        notebook_title: "React Notes",
        author_id: 11,
        notes: {
          30: {
            id: 30,
            note_title: "Open Forum",
            body: "Redux walkthrough",
            tags: {
              40: {
                id: 40, 
                tag: "app academy"
              }
            }
          }
        }
      }
    },
    users: {
      11: {
        id: 11,
        username: "journalista"
      },
      18: {
        id: 18,
        username: "go_bears"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    note_form: ["Note cannot be blank"],
  },
  session: {
    id: 57,
    username: "go_bears"
  }
}
```