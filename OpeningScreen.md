## **Opening Screen**
The **Opening Screen** is the first screen a user sees when they open the app. Users can: 
* Log in
* Sign up
* Reset their password

The screen features a **toggle-based system** where: 
* Selecting **Sign Up** hides the **Login** button.
* Selecting **Login** hides the **Sign Up** button.
* The **[Forgot Password](https://github.com/ZB103/TasKing/wiki/ForgotPasswordScreen)** link navigates the user to a password reset screen.

***

## UI Elements
| **Element**                     | **Description**                                        |
|---------------------------------|--------------------------------------------------------|
| **Logo**                        | Displays the app logo at the top.                      |
| **Signup Button**               | Toggles the sign-up form.                              |
| **Login Button**                | Toggles the login form.                                |
| **Email Input**                 | Field for entering the email address.                  |
| **Password Input**              | Field for entering the password.                       |
| **Confirm Signup/Login Button** | Confirms user authentication.                          |
| **Forgot Password Link** | Navigates to the password reset screen.                       |

***

## Functionality
1. **Sign-Up Process**
* Clicking **Sign Up** expands the sign-up form.
* Users enter:
  * **Email**
  * **Password**
* Pressing **Confirm Sign Up**:
  * Creates and account in Firebase Authentication.
  * Stores user data in [Firebase](https://github.com/ZB103/TasKing/wiki/Database).
  * Displays a success message.

2. **Login Process**
 * Clicking **Login** expands the login form.
 * Users enter:
   * **Email**
   * **Password**
 * Pressing **Confirm Login**:
   * Authentication via Firebase.
   * If successful, the user is [redirected](https://github.com/ZB103/TasKing/wiki/Home-Screen).

3. **Forgot Password**
 * Clicking **Forgot Password?** takes users to a password reset screen

***

## Code Breakdown
### State Variables
* `showLogin` → Determines if the login form is visible.
* `showSignUp` → Determines if the sign-up form is visible.
* `email`, `password`, `username` → Stores user input.

### Event Handlers
```tsx
const toggleLogin = () => {
    setShowLogin(!showLogin);
    if (showSignUp) setShowSignUp(false);
};
const toggleSignup = () => {
    setShowSignUp(!showSignUp);
    if (showLogin) setShowLogin(false);
};
```
These functions toggle the **login** and **signup** forms

### Firebase Authentication
```tsx
const signIn = async () => {
    try {
        const response = await signInWithEmailAndPassword(auth, email, password);
        console.log(response);
    } catch (error) {
        alert('Sign-in failed: ' + error.message);
    }
};
```
This function logs the user in with Firebase authentication

***

## Navigation
| **Action**                      | **Destination**                                        |
|---------------------------------|--------------------------------------------------------|
| Clicking **Login**              | Expands the Login form.                                |
| Clicking **Signup**             | Expands the Signup form.                               |
| Clicking **Confirm Login**      | Proceeds with Firebase login,                          |
| Clicking **Confirm Sign Up**    | Creates a new account in Firebase                      |
| Clicking **Forgot Password**    | Navigates to the **Forgot Password** screen.           |

***

## **Potential Future Improvements**
* Add **validation** for empty fields.
* Implement a **loading state** during authentication.
* Improve **error handling** for better user feedback.
* Enhance **UI with animations** for smoother transitions.