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

### **Function to Add Friends**
The middle bar is controlled using **Reanimated** for smooth transitions.
```tsx
const handleAddFriend = async () => {
    if (!friendUsername.trim()) {
        Alert.alert("Error", "Please enter a username.");
        return;
    }

    try {
        const q = query(collection(FIREBASE_DB, "users"), where("username", "==", friendUsername.trim()));
        const querySnapshot = await getDocs(q);

        if (querySnapshot.empty) {
            Alert.alert("Error", "No user found with that username.");
            return;
        }

        const friendDoc = querySnapshot.docs[0];
        const friendData = friendDoc.data();
        const friendId = friendDoc.id;

        if (friendId === user.uid) {
            Alert.alert("Error", "You cannot add yourself as a friend.");
            return;
        }

        const userRef = doc(FIREBASE_DB, "users", user.uid);
        const friendRef = doc(FIREBASE_DB, "users", friendId);

        // Fetch current user's friends list
        const userSnap = await getDoc(userRef);
        const userData = userSnap.data();
        const currentFriends = userData.Friends || [];

        if (currentFriends.includes(friendUsername.trim())) {
            Alert.alert("Error", "You are already friends with this user.");
            return;
        }

        // Update both users' friends list
        await updateDoc(userRef, { Friends: [...currentFriends, friendUsername.trim()] });
        await updateDoc(friendRef, { Friends: [...(friendData.Friends || []), userData.username] });

        setFriends([...currentFriends, friendUsername.trim()]); 
        setFriendUsername("");
        setModalVisible(false);
        Alert.alert("Success", `${friendUsername} has been added as a friend!`);
    } catch (error) {
        console.error("Error adding friend:", error);
        Alert.alert("Error", "Something went wrong. Please try again.");
    }
};
```
* **Validates input** to ensure a username is entered.
* **Finds the user** in Firestore.
* **Checks for duplicates and prevents self-adding**.
* **Updates both users’ friend lists**.

***

## **Viewing Friends List**
Once added, friends appear in a **list format**. If no friends exist, a message displays:
`"You have no friends"`
### **Friend List UI Code**
```tsx
<FlatList
    data={friends}
    keyExtractor={(item, index) => index.toString()}
    renderItem={({ item }) => (
        <Text style={{ fontSize: 20, padding: 10 }}>
            {item.username}
        </Text>
    )}
/>
```
* Dynamically **renders all friends** in a scrollable list.
* **Displays username** for each friend.

***

## **Navigation**
The **navbar** contains shortcuts to essential screens.
| **Button**                     | **Description**                                                                         |
|--------------------------------|-----------------------------------------------------------------------------------------|
| Clicking **Back Button**       | Navigates back to **[Home Screen](https://github.com/ZB103/TasKing/wiki/Home-Screen)**. |
| Clicking **Add Friend Button** | Opens a modal to add friends.                                                           |
| Clicking **Friend's Name**     | Displays their **character profile**.                                                   |

***

## **Potential Future Improvements**
* Add a **search filter** for the friend list.
* Implement **friend requests** instead of auto-adding.
* Add **friend avatars** for better visualization.
* Improve **error handling** for failed friend requests.
