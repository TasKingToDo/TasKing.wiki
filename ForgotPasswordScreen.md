The **Forgot Password Screen** allows users to reset their password by entering their email. If the email is valid, they will receive an email with a password reset link.

## **How It Works**
1. Users enters their **email address**.
2. Press the **Confirm Password Change**.
3. If valid, Firebase sends a **password reset email**.
4, User receives an email and follows the link to reset their password.


## UI Elements
| **Element**           | **Description**                                  |
|-----------------------|--------------------------------------------------|
| **Logo**              | Displays the app logo at the top.                |
| **Email Input Field** | Allows the user to enter their registered email. |
| **Confirm Button**    | Sends a password reset email via Firebase.       |


## Code Breakdown
### State Variables
The component uses React state to manage user input
```tsx
const [email, setEmail] = useState('');
```
* `email` -> Stores the email address input.

### Password Reset Function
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