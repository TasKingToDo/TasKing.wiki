# Settings Screen

The **Settings Screen** allows users to manage theme preferences, update their account info (username/password), and delete their account. It is a secure, keyboard-aware form layout optimized for mobile UX.

---

## Features Overview

| Section               | Description                                                       |
|-----------------------|-------------------------------------------------------------------|
| **Dark Mode Toggle**  | Toggles between light and dark themes                             |
| **Logout Button**     | Signs the user out and returns to Welcome screen                  |
| **Account Menu**      | Collapsible panel to update username, password, or delete account |
| **Responsive Design** | Scrollable and keyboard-aware UI layout                           |

---

## Dark Mode

Toggles the app theme globally using `SettingsContext`.

```tsx
<Switch value={settings.darkMode} onValueChange={settings.toggleDarkMode} />
```

---

## Account Section

Accessible via collapsible "Account Settings" menu.

### Change Username

- Requires reauthentication with password
- Updates `users/{uid}.username` in Firestore

```tsx
await updateDoc(userRef, { username: newUsername });
```

### Change Password

- Validates password length
- Reauthenticates before calling `updatePassword()`

---

## Delete Account

A multi-step confirmation process:
1. Enable delete mode
2. 5-second cooldown before confirm button is active
3. Reauthentication via password
4. Deletes from Auth and Firestore

```tsx
await reauthenticateWithCredential(user, credential);
await deleteDoc(userRef);
await deleteUser(user);
```

### Safety Features

| Guard            | Description                        |
|------------------|------------------------------------|
| Countdown        | Prevents accidental tapping        |
| Password confirm | Validates identity before deletion |
| Cancel option    | Allows opt-out at any time         |

---

## Logout

Signs out the user via Firebase Auth:

```ts
await signOut(auth);
```

---

## Technical Notes

- Uses `KeyboardAvoidingView` and `TouchableWithoutFeedback` to support mobile typing UX
- Dynamic feedback via success/error messages with timeout clearing
- Fully styled with `useTheme()` for adaptive color support
- Reactively handles username/password input lock while processing

---