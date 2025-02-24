We have several collections that will be used to storage various documents and data fields in our firestore.  
*Collections and fields are subject to change as development progresses*

### Items: 
* bitValue: number value of 4, 8, and 16 to store the resolution of the item in an easily accessible manner.  
* cost: number field to hold the cost value of the item for use with purchasing/shop functions.
* imageUrl: a reference field to reference to another portion of the firebase (typically Cloud Storage) for links to the images associated with the item. 
* itemName: string field for holding the common name of the item (i.e. cowboy hat, baseball cap, purple pants, etc.) 

### Tasks:
* balance: Number field holding the coin reward value for the given task's completion.
* completed: Boolean field holding true or false if a task is completed.
* createdAt: Date field holding when the task was created for sorting purposes.
* date: String field holding the inputted date, by the user, that they want to complete said task.
* difficulty: String field holding the difficulty the user thinks the task is for them.
* name: String field for common name of task, (i.e. Do the dishes, Make your bed, etc.).
* repeat: String fielding holding how many times a task will repeat.
* time: String field holding the inputted time, by the user, that they want to complete said task.
* userId: String field holding the id of the user who created the task.
* xp: Number field holding the coin reward value for the given task's completion.

### Users: 
* email: String field holding the value of the user's email from authentication.
* friends -> friend: An array field holding a string list of each user's friend's username.
* level: Number field, holds the user's level.
* ownedItems -> Items: Array field holding a list of the user's owned items as their common name.
* pfp: Reference field directing to the Cloud Storage where the user's profile picture is held (will use the head of the user's 4 bit avatar).
* username: String field of the user's username, how they can be found by other users.
* xp: Number field holding the user's current xp before their level is incremented.
* balance: Number field holding the user's current balance.