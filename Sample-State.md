Sample State

```
  entities: {
    threads: {
      id: {
        id: 1,
        title/topic: "App Academy",
        users: ,
        messages: ,
        creator:
        type: (DM/Channel)
        messages: (array of message ids)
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
        channels: channelIds
        direct_messages: directMessageIds
        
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