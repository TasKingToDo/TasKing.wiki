Here are some various functions we will use to assist in queries and other important calls to and from the database for the application.\
*Functions are subject to change as development work progresses*

### User Functions: 
* getUsername: Accepts the user's ID; returns the user's common username.
* getEmail: Accepts user's ID or username; returns their email
* getItems: Accepts user's ID or username; returns the array for the user's owned items list
* getLevel: Accepts user's ID or username; returns the user's current level.
* getXp: Accepts user's ID or username; returns the user's current xp value.
* getPfp: Accepts user's ID or username; returns the directory to the user's current pfp.
* getFriends: Accepts user's ID or username; returns the array for the user's friends list.

### Task Functions: 
* getSubtaskOf: Accepts the task's ID; returns the value of it's subtask(s)
* getTaskName: Accepts the task's ID; returns its common name. 
* getValue: Accepts the task's ID; returns its current value for completion.

### Shop/Item Functions: 
* getBitValue: Accepts the item's ID; returns the bit/resolution value for the item/image
* getCost: Accepts the item's ID; returns the item's current cost value number. 
* getImageUrl: Accepts the item's ID; returns the directory value to the item's image in the cloud database.
* getItemName: Accepts the item's ID; returns the item's common name


*Set functions and others will be added later and as needed.* 