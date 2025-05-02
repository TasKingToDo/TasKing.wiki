# Auth Context

The `authContext` handles user authentication state, initializes Firestore defaults, listens for friend requests, and manages online/offline presence. It's the backbone for tracking login sessions and user metadata across the app.

---

## Context Overview

| Element              | Purpose                                                      |
|----------------------|--------------------------------------------------------------|
| `authContext`        | Global context containing the current Firebase `user` object |
| `AuthProvider`       | Wraps the app with authentication logic and state management |
| `onAuthStateChanged` | Subscribes to Firebase Auth session changes                  |
| `AppState`           | Tracks foreground/background transitions for mobile presence |

---

## User State Management

The `user` state is initialized via Firebase Auth listener:

```ts
const unsubscribeAuth = onAuthStateChanged(FIREBASE_AUTH, async (currentUser) => {
  setUser(currentUser);
  ...
});
```

- If logged in: user data and stats are initialized or updated.
- If logged out: `user` is set to `null`.

---

## Stats Initialization

When a user logs in, the following occurs:

1. Check for the existence of `/stats/{uid}`
2. If missing, a `defaultStats` object is written
3. If present, missing fields are filled in

Also updates `daysActive` if it's a new login day.

```ts
if (!lastLoginWasToday) {
  updates.daysActive = (statsData.daysActive ?? 0) + 1;
  updates.lastLoginDate = todayStr;
}
```

---

## Friend Request Notifications

Real-time listener for received requests:

```ts
const receivedRequestsQuery = query(
  collection(FIREBASE_DB, "friendRequests"),
  where("receiverId", "==", currentUser.uid)
);
```

When a new request arrives, a toast is displayed:

```ts
Toast.show({
  type: "info",
  text1: "New Friend Request",
  text2: \`\${senderUsername} sent you a friend request!\`,
  ...
});
```

Clicking the toast navigates to the Friends screen.

---

## Online/Offline Presence

- Marks users as online when logged in or returning to the app
- Automatically marks offline when backgrounded or tab is closed

```ts
AppState.addEventListener("change", handleAppStateChange);
window.addEventListener("beforeunload", goOffline);
```

### Example:
| Platform | Event             | Action |
|----------|-------------------|--------|
| Web      | Tab close         | Offline |
| Mobile   | Background        | Offline |
| Mobile   | Foreground        | Online  |

---

## Cleanup

On logout or tab close, listeners and presence are cleaned up:

```ts
return () => {
  subscription.remove();
  unsubscribeFriendRequests();
  goOffline();
};
```

---

## Additional Notes

- Toast notifications use `react-native-toast-message`
- Navigation is triggered via `navigationRef`
- Presence handling uses `AppState` for mobile and `window` for web

---