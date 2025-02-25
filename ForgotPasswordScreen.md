## **Forgot Password Screen**
The **Forgot Password Screen** allows users to reset their password by entering their email. If the email is valid, they will receive an email with a password reset link.

## **How It Works**
1. Users enters their **email address**.
2. Press the **Confirm Password Change**.
3. If valid, Firebase sends a **password reset email**.
4, User receives an email and follows the link to reset their password.

***

## UI Elements
| **Element**           | **Description**                                  |
|-----------------------|--------------------------------------------------|
| **Logo**              | Displays the app logo at the top.                |
| **Email Input Field** | Allows the user to enter their registered email. |
| **Confirm Button**    | Sends a password reset email via Firebase.       |

***

## Code Breakdown
### State Variables
The component uses React state to manage user input
```tsx
const [email, setEmail] = useState('');
```
* `email` -> Stores the email address input.

***

## Password Reset Function
The function that handles the password reset request:
```tsx
const resetPassword = async () => {
    try {
        if (!email) {
            Alert.alert("Error", "Please enter your email");
            return;
        }
        await auth().sendPasswordResetEmail(email);
        Alert.alert("Success", "Check your email for password reset instructions.");
        navigation.navigate('Welcome');
    } catch (error) {
        Alert.alert("Error", error.message);
    }
};
```
### Functionality
* If the **email field is empty**, it shows an error alert.
* Calls Firebase's `sendPasswordResetEmail(email)`.
* Shows a **success message** and navigates back to the [Login Screen](https://github.com/ZB103/TasKing/wiki/OpeningScreen).

***

## **Input Handling**
The email input field updates state when the user types:
```tsx
<TextInput
    value={email}
    placeholder="Enter Email"
    autoCapitalize="none"
    onChangeText={(text) => setEmail(text)}
/>
```

***

## **Navigation**
| **Action**                                     | **Destination**                 |
|------------------------------------------------|---------------------------------|
| **Enter email and confirm reset**              | Sends reset email.              |
| **Reset email received**                       | User follows link in email.     |
| **Password successfully reset**                | User logs in with new password. |

***

## **Potential Future Improvements**
* Add **loading state** while sending the reset email.
* Improve error handling for **invalid email formats**.
* Add a "Back to Login" button for better UX.