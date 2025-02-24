We have several collections that will be used to storage various documents and data fields in our firestore.  
*Collections and fields are subject to change as development progresses*

### Items: 
* bitValue: number value of 4, 8, and 16 to store the resolution of the item in an easily accessible manner.  
* cost: number field to hold the cost value of the item for use with purchasing/shop functions.
* imageUrl: a reference field to reference to another portion of the firebase (typically Cloud Storage) for links to the images associated with the item. 
* itemName: string field for holding the common name of the item (i.e. cowboy hat, baseball cap, purple pants, etc.) 

### Tasks:
* subtaskOf: String field holding the name of another document so we can query and display what Task this may be a subtask of, empty if not a subtask.
* taskName: String field for common name of task, (i.e. Do the dishes, Make your bed, etc.) 
* value: Number field holding the coin reward value for the given task's completion. 

### Users: 
* email: string field holding the value of the user's email from authentication
* friends -> friend: an array field holding a string list of each user's friend's username.
* level: number field, holds the user's level 
* ownedItems -> Items: Array field holding a list of the user's owned items as their common name
* pfp: reference field directing to the Cloud Storage where the user's profile picture is held (will use the head of the user's 4 bit avatar)
* username: string field of the user's username, how they can be found by other users
* xp: number field holding the user's current xp before their level is incremented.
* balance: number field holding the user's current balance