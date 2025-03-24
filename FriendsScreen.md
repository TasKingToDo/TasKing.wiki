## **Friends Screen**
The **Friends Screen** allows users to:
* **Add friends** by searching for their username.
* **View their friends list**.
* **Click on friends** to view their designed characters (not implemented yet).

***

## **UI Overview**
| **Feature**             | **Description**                                                                  |
|-------------------------|----------------------------------------------------------------------------------|
| **Friends List**        | Displays a list of added friends.                                                |
| **Add Friend Button**   | Opens a modal to enter a friend’s username.                                      |
| **Search Bar**          | Users can type a username to add a new friend.                                   |
| **Friend Profile View** | Clicking a friend’s name navigates to their character profile.                   |
| **Back Button**         | Returns to the [Home Screen](https://github.com/ZB103/TasKing/wiki/Home-Screen). |

***

## **UI Components**
### Friend List
* Scrollable list of friends.
* Tapping a friend opens a modal to view their avatar and level.

### Request Modal
* Two tabs:
    * **Received**: Accept or decline requests.
    * **Sent**: Cancel sent requests.

### Add Friend Modal
* Input field to search by **username**.
* Sends a Firestore `friendRequests` document when submitted.

### Toast Notification
When a new request is received:
```tsx
Toast.show({
  type: 'info',
  text1: 'New Friend Request',
  text2: `${username} sent you a friend request!`,
  onPress: () => {
    Toast.hide();
    navigation.navigate('Friends');
  },
});
```

***

## **Real-Time Firestore Sync**
The screen uses `onSnapshot` to live-sync:
* **Friends list**
* **Incoming requests**
* **Sent requests**

These are updated without needing manual refreshes.

***

## **Accepting Requests**
When a user accepts:
* Both users are added to each other's `Friends` list in Firestore.
* The request document is deleted.
```tsx
await updateDoc(userRef, {
  Friends: [...(userData.Friends || []), senderId]
});
```

***

## **Declining / Canceling**
* **Decline** (receiver): deletes the request.
* **Cancel** (sender): removes the sent request.

Both actions clean up Firestore documents.

## **Viewing Friend's Character**
When a friend is selected:

* A modal appears showing:
    * Username & level
    * Character images for:
        * Body
        * Shoes
        * Shirt
        * Pants
        * Hat
        * Accessory
    * (A placeholder appears if any are missing)

***

## **Smart UX**
* Prevents:
    * Adding yourself.
    * Sending multiple requests to the same user.

* Displays:
    * Empty state text: `"You have no friends"` when list is empty.
    * Modal layout adjusts for **dark/light mode**.


***

## **Navigation Integration**
* "Back" button returns to Home Screen.
* **Notification icon** shows friend requests.
* Navbar includes:
    * Menu
    * Add Friend Button

***

## **Potential Future Improvements**
* Add search/filter to friend list
* Add friend status indicators (online/offline)
* Show more character stats in modal
* Group friends by XP level
