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

## **Adding a Friend**
Users can add friends by entering a **valid username**. The system ensures:
* The **user exists** before adding.
* Users **can't add themselves**.
* Users **can’t add the same friend twice**.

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
