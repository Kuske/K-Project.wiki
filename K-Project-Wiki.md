Welcome to the K-Project wiki!
# About database
### User
* userid:integer 
* username:string 
* comment:text
* password_digest:string -> can take the information by [:password]
* friend:int[] (not done) -> 0==not friend 1==request friend 2==requested friend 3==friends
* message_id:string[] (not done)

### Group(not done)
* group_id:string
* group_member:int[]


### Message(not done)
* message_id:int[]
* message_text:text[] (not considering about the image now)
* message_user:int[]
* message_type:char[](not using now but later)

### The thing you should do after cloning this file
-> bundle install
-> rake migrate
-> rails s