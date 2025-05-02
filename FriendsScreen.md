
# Friends Screen

The **Friends Screen** serves as the social core of the app. It allows users to manage friend relationships, send/receive friend requests, and view rich character + stat details of their friends.

---

## Layout Breakdown

| Section                    | Description                                                        |
|----------------------------|--------------------------------------------------------------------|
| **Friends List**           | Scrollable list of accepted friends with profile images and levels |
| **Request Modal**          | View and handle sent and received friend requests                  |
| **Friend Details Modal**   | Shows full profile, character render, and task stats               |
| **Navbar**                 | Contains access to settings and the Add Friend button              |

---

## Sending Friend Requests

- Users input a friend's username into the modal.
- A `friendRequests` document is created in Firestore.
- Duplicate checks prevent spam or self-requests.

```ts
await addDoc(collection(FIREBASE_DB, "friendRequests"), {
  senderId: user.uid,
  receiverId: friendId,
  status: "pending",
  timestamp: new Date()
});
```

---

## Friend Request Management

- Friend requests are pulled via real-time Firestore listeners.
- Received requests can be **accepted** or **declined**.
- Sent requests can be **canceled**.

```ts
const receivedQuery = query(collection(FIREBASE_DB, "friendRequests"),
  where("receiverId", "==", user.uid));

const sentQuery = query(collection(FIREBASE_DB, "friendRequests"),
  where("senderId", "==", user.uid));
```

---

## Accepting a Request

When a user accepts a request:

1. Their UID is added to each other's `friends` arrays.
2. The `friendRequests` document is deleted.

```ts
await updateDoc(userRef, {
  friends: [...(userData.friends || []), senderId]
});
```

---

## Friend Profiles

- Tapping a friend opens a detailed modal:
  - Username + level
  - Online/offline indicator
  - Avatar rendered using layered images
  - Statistics from the `stats` collection

```ts
<Text>Total Task Completed: {friendStats.tasksCompleted}</Text>
<Text>Current Streak: {friendStats.currentStreak}</Text>
<Text>Total XP Earned: {friendStats.totalXpEarned}</Text>
```

- Avatar rendering is based on their currently equipped gear and resolution:
```ts
getItemUrl(shoesData, friend.equipped.shoes, resolution)
```

---

## Friend Removal

- Users can remove a friend via a button inside the modal.
- This action updates both user documents to remove the relationship.

```ts
await updateDoc(userRef, { friends: updatedUserFriends });
await updateDoc(friendRef, { friends: updatedFriendFriends });
```

---

## Online Status

- The system checks the `online` field and `lastLoginDate` in the `stats` document.
- Displays "🟢 Online", "Last on X days ago", etc.

```ts
if (isOnline) return "🟢 Online";
if (diffHours < 24) return "Last on X hours ago";
```

---

## Add Friend Modal

- Launched from the floating "+" button.
- Includes input validation, duplication prevention, and real-time feedback.

---

## Under-the-Hood Notes

- All data is powered by Firestore collections:
  - `users`
  - `friendRequests`
  - `stats`
- Friend lists and requests are updated live using `onSnapshot`.
- Equipped items and appearance use game asset references stored in local JSON (`bodyData`, `hatData`, etc.).

---