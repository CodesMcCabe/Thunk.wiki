## Frontend Routes
* `/login`
* `/signup`
* `/messages/channelID`
* `/messages/channel/new`
* `/messages/directmessageID`
* `/messages/directmessage/new`

***


## API EndPoints

* ### Users
  * `GET /api/users` - returns the user information for users in the channel/dm
  * `POST /api/users` - sign up
* ### Channels
  * `GET /api/channels` - returns all channels user is subscribed to
  * `GET /api/channels/:id` - returns channel
  * `POST /api/channels` - creates a channel
  * `PATCH /api/channels/:id` - edits a channel
* ### DirectMessages
* ### Messages