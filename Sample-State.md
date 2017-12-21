Sample State

```
  entities: {
    threads/channel: {
      id: {
        id: 1,
        title/topic: "App Academy",
        users: ,
        messages: ,
        creator:
      },
    }
messages: {
      id: {
        body: "App Academy is cool",
        user_id: ,
        likes/reactions: ,
        thread_id:
      },
    }
}



    users: {
      id: {
        id: ,
        username: ,
        img_url/icon: ,
        channels/threads:
        direct_messages: *should the above and this be the same?*
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    messageForm: ["Cannot send blank message"],
  },
  session: {
    id: ,
    username: ,
    img_url/icon: 
  }
```