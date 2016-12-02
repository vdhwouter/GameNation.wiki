## Getting data

### Get all users

[GET] `url/api/users`

* Description: Use following url to get a listing of all the users of the database.
* Parameters: N/A
* Response: JSON object with all available users

***


### Get a specific user

[GET] `url/api/users/{userid}`

* Description: Use following url to get a single user
* Parameters: Userid of the requested user
* Response: JSON object with data of the requested user

***


### Get all games

[GET] `url/api/games`

* Description: Use following url to get all games in db (independend from user)
* Parameters: N/A
* Response: JSON object with all games available

***


### Get a specific game

[GET] `url/api/games/{game}`

* Description: Use following url to get a specific game
* Parameters: @game
* Response: JSON object with a specific game

***


### Get all games by user

[GET] `url/api/{user}/games`

* Description: Use following url to get all games owned by a user
* Parameters: Userid of the requested user
* Response: JSON object with all the game objects







## Saving data

### Save a user at registration

[POST] `url/api/users` 
* Description: Use following url to save the required information at registration
* Parameters: @username, @email, @password
* Response: JSON object of the new user (only during testing)

***


### Update info of user

[POST] `url/api/users/{userid}` 
* Description: Use following url to update the data of a given user
* Parameters: @username, @email, @password, @firstname, @lastname, @discord, @teamspeak, @description, @email
* Response: JSON object of the new user (only during testing)

***


### Add game to db

[POST] `url/api/games` 
* Description: Use following url to add a game to a user
* Parameters: @name, @description, @imageName
* Response: JSON object of the new user (only during testing)

***


### Add game to user

[POST] `url/api/{user}/games` 
* Description: Use following url to add a game to a user
* Parameters: @user, @games, @skill
* Response: JSON object of the new user (only during testing)



## Friends

### Get friends for user >> NOT YET IMPLEMENTED

[GET] `url/api/users/{userID}/friends`

* Description: get a list of users who are friends with the given user.
* Parameters: N/A
* Response: JSON object with all friends as users

***

### Get friendrequests for user >> NOT YET IMPLEMENTED

[GET] `url/api/users/{userID}/friendrequests?direction={from,to,both}`

* Description: get a list of the friendrequests from/to the user.
* Parameters: 
 - userId: userid of user whose friendrequests are requested
 - Optional: direction: "to", "from", "both". Default is "both"
* Response: JSON list of the friendrequests from/to the user.

### Add as friend / Accept friend

[POST] `url/api/users/{userID}/friends`

* Description: send friendrequest or accept if one already exists.
* Body: { "user": "id of user you want to add" }
* Response: JSON object (Friend): status of the current relation of the friendship.

### Decline friendrequest / End friendship

[DELETE] `url/api/users/{userID}/friends/{friendID}`

* Description: Decline friendrequest or delete friend if you are friends already.
* Parameters: 
  - UserID: user who wants to send the request
  - FriendId: friend who you want to decline/delete
* Response: N/A




