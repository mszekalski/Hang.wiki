Routes

Frontend Routes
```
/login
/signup
/channel - thread containing all messages
/channel/new - create a new channel/dm
/channel/users- view all members of a thread?
/users/:userId - user profile
```

API Endpoints

users
```
GET /api/users - returns the user information for the User Search feature (to add users to a thread/channel)
POST /api/users - sign up
POST /api/session - log in 
DELETE /api/session - log out
```

messages/thread
```
GET /api/channels - returns relevant channels (filtered by data/params(channel?)
POST /api/channels - creates a new message/thread/channel?
GET /api/channels/users? - be able to return all members of a channel/thread?
```

