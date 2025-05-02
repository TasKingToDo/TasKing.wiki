# Opening Screen

The **Opening Screen** is the first screen users see when launching the app. It handles user authentication (login/signup), account initialization, and animated transitions into the main interface. It also provides access to password recovery.

---

## Features Overview

| Feature                | Description                                                                                            |
|------------------------|--------------------------------------------------------------------------------------------------------|
| **Login & Signup**     | Toggle between login and signup modes                                                                  |
| **Email Verification** | Prevents login until email is verified                                                                 |
| **Account Setup**      | New users get initialized Firestore data                                                               |
| **Animated Entry**     | Fades + scales UI before navigating to Home                                                            |
| **Forgot Password**    | Navigates to [password reset screen](https://github.com/TasKingToDo/TasKing/wiki/ForgotPasswordScreen) |

---

## Login

Calls Firebase Auth with email and password. If email isn't verified, login is blocked.

```ts
const response = await signInWithEmailAndPassword(auth, email, password);
if (!response.user.emailVerified) {
  alert("Please verify your email.");
  auth.signOut();
  return;
}
```

After successful login, a welcome back message is shown and the screen animates into the [Home screen](https://github.com/TasKingToDo/TasKing/wiki/Home-Screen).

---

## Signup Flow

On signup:

1. Creates Firebase Auth account
2. Sends verification email
3. Creates Firestore `users/{uid}` document with defaults:
   - Skins, clothing, and accessories
   - Equipped visuals
   - Resolution set to `fourBit`
   - Username
   - XP and balance initialized

```ts
await setDoc(doc(FIREBASE_DB, "users", user.uid), {
  equipped: {...},
  unlockedResolutions: ["fourBit"],
  username: username || "NewUser",
  xp: 0
});
```

---

## Animated Transition

Once login completes, a fade and scale animation occurs using Reanimated:

```ts
opacity.value = withTiming(0, { duration: 600 });
scale.value = withTiming(0.8, { duration: 600 });
setTimeout(() => navigation.replace("Home"), 800);
```

---

## Toggle Mode

Users can switch between login and signup modes:

```ts
setShowLogin(true);  // login mode
setShowSignUp(true); // signup mode
```

---

## Welcome Messaging

Displays a tailored welcome message depending on whether the user is new:

```ts
const message = isNewAccount
  ? "Welcome to TasKing! Here's how the app works..."
  : "Welcome back to TasKing! Let's do this.";
```

---

## Forgot Password

A pressable text link at the bottom navigates to the ForgotPass screen:

```tsx
<Pressable onPress={() => navigation.navigate("ForgotPass")}>
  <Text>Forgot Password? Click Here</Text>
</Pressable>
```

---

## Additional Notes

- Uses `KeyboardAvoidingView` and `TouchableWithoutFeedback` for mobile UX
- Layout is scrollable to support smaller devices
- Login/signup fields are cleared on toggle to avoid confusion
- Initial skin/gear data loaded from local `bodyData`

---
