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

## Saving data

### Save a user at registration

[POST] `url/api/users` 
* Description: Use following url to save the required information at registration
* Parameters: @username, @email, @password
* Response: JSON object of the new user (only during testing)


### Update info of user

[POST] `url/api/users/{userid}` 
* Description: Use following url to update the data of a given user
* Parameters: @username, @email, @password, @firstname, @lastname, @discord, @teamspeak, @description, @email
* Response: JSON object of the new user (only during testing)





