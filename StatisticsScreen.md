
# Statistics Screen

The **Statistics Screen** displays user performance data in real-time. It pulls from Firestore and shows categorized stats including account age, streaks, task history, and currency totals. The screen updates live and fills missing stat fields as needed.

---

## Layout Overview

| Section         | Description                                           |
|-----------------|-------------------------------------------------------|
| **Header**      | Displays screen title and back button                 |
| **Stats Scroll**| Categorized metrics rendered in a vertical list       |
| **Realtime Sync** | Uses Firestore's `onSnapshot` to live-update values |

---

## Realtime Data Sync

The screen listens to the user's `stats` document using Firestore's snapshot API:

```ts
const statsRef = doc(FIREBASE_DB, "stats", user.uid);
const unsubscribe = onSnapshot(statsRef, async (docSnap) => { ... });
```

- If the document is missing, it is created on-the-fly.
- If fields are missing (e.g., older schemas), defaults are merged in automatically:

```ts
const mergedStats = { ...defaultStats, ...data };
await setDoc(statsRef, mergedStats);
```

---

## Calculated Metrics

- **Days Since Joined** is computed from `accountCreated` timestamp:

```ts
const daysSinceJoined = Math.round((today - createdDate) / (1000 * 60 * 60 * 24));
```

---

## Categorized Stats

Displayed using a structured section system. Each section has a title and list of stat fields.

### Account Info
- `Account Created`
- `Days Since Joined`

### General Stats
- `Tasks Completed`
- `Tasks Created`
- `Tasks This Week`

### Time-Based Stats
- `Current Streak`
- `Longest Streak`
- `Days Active`

### Currency Stats
- `Total XP Earned`
- `Total Coins Earned`
- `Coins Spent`

All values are updated live if changes occur in the Firestore document.

---

## Additional Details

- Uses context from `authContext` and `SettingsContext`
- Styling adapts to light/dark themes via `useTheme()`
- Gracefully handles null, missing, or malformed stat values
- Back button triggers `navigation.goBack()`

---

## Data Source

Data is loaded from the following Firestore path:

```
/stats/{user.uid}
```

Expected structure:

```ts
{
  tasksCompleted: number,
  tasksCreated: number,
  totalXpEarned: number,
  totalBalanceEarned: number,
  coinsSpent: number,
  tasksCompletedThisWeek: number,
  currentStreak: number,
  longestStreak: number,
  daysActive: number,
  lastLoginDate: string,
  accountCreated: string,
}
```

If any fields are missing, the screen automatically fills them in.

---