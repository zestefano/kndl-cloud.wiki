
# Users
* id
* username
* email
* hashedPassword


***

# Songs
* id
* title
* songUrl
* imgUrl
* description
* userId references Users table


***

# Comments
* id
* comment
* songId references Songs table
* userId references Users table 
