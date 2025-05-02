# Forgot Password Screen

The **Forgot Password Screen** allows users to reset their password by sending a reset link to their email address. It provides a minimal and distraction-free experience while supporting keyboard dismissal and platform-specific keyboard behavior.

---

## Features Overview

| Feature                  | Description                                                |
|--------------------------|------------------------------------------------------------|
| **Email Input**          | Users enter their email address to receive a reset link    |
| **Validation**           | Displays error if field is empty                           |
| **Firebase Integration** | Uses `sendPasswordResetEmail` from Firebase Auth           |
| **Success Alert**        | Confirms reset link was sent and redirects to login        |
| **Keyboard Management**  | Uses `KeyboardAvoidingView` and `TouchableWithoutFeedback` |

---

## Reset Flow

```ts
if (!email) {
  Alert.alert("Error", "Please enter your email");
  return;
}
await auth().sendPasswordResetEmail(email);
Alert.alert("Success", "Check your email for password reset instructions.");
navigation.navigate("Welcome");
```

---

## UX Behavior

- Keyboard is dismissed when tapping outside the input
- iOS and Android-specific keyboard avoiding behavior
- Reset button is disabled if the email field is empty

---

## UI Layout

| Component        | Purpose                                                                                   |
|------------------|-------------------------------------------------------------------------------------------|
| **Logo**         | Visual branding (small logo image)                                                        |
| **TextInput**    | Email entry                                                                               |
| **Reset Button** | Sends reset email via Firebase                                                            |
| **Back Link**    | Returns user to [Login screen](https://github.com/TasKingToDo/TasKing/wiki/OpeningScreen) |

```tsx
<Pressable onPress={() => navigation.navigate("Welcome")}>
  <Text style={styles.backLogin}>Back to Login.</Text>
</Pressable>
```

---

## Notes

- Uses `firebase/auth` (not `firebase/app`)
- Designed for single-action purpose: sending reset link
- Accessible via “Forgot Password?” on the Opening Screen

---