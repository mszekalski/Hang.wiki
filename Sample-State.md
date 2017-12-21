Sample State

{
  entities: {
    threads/channel: {
      id: {
        id: 1,
        title/topic: "App Academy",
        users: *unsure about this, join table?*,
        messages: *unsure about this, join table?*,
        creator:
      },
    }
messages: {
      id: {
        body: "App Academy is cool",
        user_id: ,
        likes/reactions: *unsure about this, join table?*,
        thread_id:
      },
    }



    users: {
      id: {
        id: ,
        username: ,
        img_url/icon: ,
        channels/threads:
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
}