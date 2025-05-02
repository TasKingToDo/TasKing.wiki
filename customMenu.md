# Custom Menu

The **Custom Menu** is a floating button component that provides quick access to essential screens like Friends, Stats, Resolution Upgrades, and Settings. It also shows real-time indicators for friend requests and resolution progress.

---

## Features Summary

| Feature                | Description                                              |
|------------------------|----------------------------------------------------------|
| **Popover Menu**       | Tap opens a menu with navigation options                 |
| **Animated Badge**     | Red dot badge shows if any new friend requests exist     |
| **Resolution Modal**   | Tap 'Resolution' to select or unlock new visual fidelity |
| **Firestore Sync**     | Pulls real-time balance, resolution status, and stats    |
| **Responsive Design**  | Works across all platforms and themes                    |

---

## Navigation Options

The popover offers four routes:

1. **Friends** (👤)
2. **Statistics** (📈)
3. **Resolution** (⬆️)
4. **Settings** (⚙️)

```tsx
<PressableButton onPress={handleFriendsNav}>
  <User ... />
  <Text>Friends</Text>
</PressableButton>
```

---

## Real-Time Friend Request Indicator

Listens to the `friendRequests` collection:

```ts
const friendRequestsQuery = query(collection(FIREBASE_DB, 'friendRequests'),
  where('receiverId', '==', user.uid));
```

If any requests exist, it shows a small badge on the menu icon.

---

## Resolution Upgrade System

- Three resolution tiers: `fourBit`, `eightBit`, `sixteenBit`
- User's current resolution is stored under `users/{uid}`
- Unlock logic checks progress and balance:

```ts
if (resolution === "eightBit") {
  cost = 100;
  requiredProgress = 100;
}
```

### Unlock Requirements

| Tier         | Progress Required | Coins Required |
|--------------|-------------------|----------------|
| **8-bit**    | 100 tasks         | 100 coins      |
| **16-bit**   | 400 tasks         | 250 coins      |

Once unlocked, users can switch freely between tiers.

---

## Firestore Integration

- **Balance** and **resolution** are stored in the `users` collection
- **Task progress** pulled from `stats` collection
- All changes update Firestore automatically

```ts
await updateDoc(userRef, {
  balance: newBalance,
  currentresolution: resolution,
  unlockedResolutions: [...]
});
```

---

## Additional Details

- `Popover` is from `react-native-popover-view`
- Uses `FadeIn` and `FadeOut` from `react-native-reanimated` for animations
- Colors are applied via `useTheme()` and match global theme mode
- Contains a `Modal` with resolution buttons and unlock status feedback

---