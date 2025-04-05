## **Opening Screen**
The **Opening Screen** is the first screen the user encounters after launching the TasKing app. It allows the user to:
* **Log in** to an existing account
* **Sign up** for a new account
* **Recover a password** via the Forgot Password flow
This screen also contains animated transitions and uses Firebase Authentication for user management.

***

## **Features Overview**
| **Feature**         | **Description**                                                            |
|---------------------|----------------------------------------------------------------------------|
| **Login**           | Existing users can log in using their email and password.                  |
| **Sign Up**         | New users can create an account and initialize their profile in Firestore. |
| **Toggle Forms**    | Buttons allow switching between Login and Signup forms.                    |
| **Forgot Password** | Redirects users to a reset screen.                                         |
| **Animations**      | Fade and scale transition on successful login.                             |
| **Alerts**          | Welcome/welcome back alerts display upon signup and login, respectively.   |

***

## UI Elements
| **Element**                 | **Description**                                   |
|-----------------------------|---------------------------------------------------|
| **Logo Image**              | App branding at the top of the screen.            |
| **TextInput**               | Inputs for email and password.                    |
| **Buttons**                 | Toggle Login/Signup, Confirm, Forgot Password.    |
| **Animated View**           | Used for transition effects on login success.     |
| **Safe Area + Scroll View** | Ensures keyboard avoidance and responsive layout. |

***

## **Authentication Flow**
**Login**
```tsx
const signIn = async () => {
  const response = await signInWithEmailAndPassword(auth, email, password);
  handleTransition(); // navigate to Home with animation
};
```

**Sign Up**
```tsx
const signUp = async () => {
  const response = await createUserWithEmailAndPassword(auth, email, password);
  await setDoc(doc(FIREBASE_DB, "users", user.uid), {
    // Initial data structure
    balance: 0,
    xp: 0,
    username: username || "NewUser",
    ...
  });
};
```
Upon sign-up, user data is stored in **Firestore**, including:
* Username
* XP, Level, Coins
* Default equipped avatar
* Resolution setting
* Inventory arrays (owned items)

***

## **Animated Transitions**
When a user successfully logs in:
* The screen fades out and scales down
* Then navigates to the [Home Screen](https://github.com/ZB103/TasKing/wiki/Home-Screen)
```tsx
opacity.value = withTiming(0, { duration: 600 });
scale.value = withTiming(0.8, { duration: 600 });
navigation.replace('Home');
```

***

## **Forgot Password**
```tsx
<Pressable onPress={() => navigation.navigate("ForgotPass")}>
  <Text>Forgot Password? Click Here to Change it.</Text>
</Pressable>
```
Navigates the user to the [ForgotPass](https://github.com/ZB103/TasKing/wiki/ForgotPasswordScreen) screen where they can initiate a reset.

***

## **UX Enhancements**
* Tapping outside the input dismisses the keyboard.
* Uses `KeyboardAvoidingView` and `ScrollView` for better mobile behavior.
* Clears input fields when switching between Login and Signup.

***

## **Default Data on Signup**
| **Field**           | **Value**                  |
|---------------------|----------------------------|
| `level`             | 0                          |
| `xp`                | 0                          |
| `balance`           | 0                          |
| `equipped`          | Body set to a default tone |
| `ownedBodies`       | All body tones unlocked    |
| `currentresolution` | `4-bit`                    |

***

## **Navigation Summary**
| **Action**          | **Target Screen**                  |
|---------------------|------------------------------------|
| Confirm Login       | `Home` {after animation)           |
| Confirm Sign Up     | Stays on screen with success alert |
| Forgot Password     | `ForgotPass`                       |
| Toggle Login/Signup | Switches between modes             |

***

## **Notes**
* Uses **Firebase Authentication** for credential management.
* Uses **Firestore** for user profile storage.
* Custom styling through the `colors` file and `SettingsContext`.