## **toastConfig**
The `toastConfig.tsx` file defines **custom Toast UI components** used across the app to display **success** and **info** messages using the `react-native-toast-message` library.

These toasts provide **non-intrusive, stylized notifications** to users for actions like completing a task or sending a friend request.

***

## **Library Used**
```sh
npm install react-native-toast-message
```
This library handles the toast system, and `BaseToast` is used to customize the appearance.

***

## **Custom Toast Variants**
| **Type**  | **Color**         | **Use Case**                      |
|-----------|-------------------|-----------------------------------|
| `success` | Green (`#2ecc71`) | Task completion, success actions. |
| `info`    | Blue (`#3498db`)  | Friend requests, general info.    |

Each toast variant shares a **dark background**, white bold titles, and soft secondary text.

***

## **Structure**
Each toast is built on `BaseToast` and receives its props via:
```tsx
<BaseToast {...props} />
```
Common Styles:
* **Background:** `#1E1E1E` (Dark theme)
* **Text 1 (Title):** Bold white
* **Text 2 (Body):** Lighter gray
* **Rounded corners** with padding
* **Left bar color** indicates the toast type

***

## **How to Use**
To trigger a toast in your app:
```tsx
import Toast from 'react-native-toast-message';

Toast.show({
  type: 'success',
  text1: 'Task Completed!',
  text2: 'You earned 20 XP and 10 coins!',
});
```

To include the config:
```tsx
import Toast from 'react-native-toast-message';
import toastConfig from './toastConfig';

<Toast config={toastConfig} />
```
Place `<Toast />` near the root of your app (e.g., in `App.tsx` or your navigation container).

***

## **Why Use Toasts?**
* Clean and modern user feedback
* Non-blocking
* Easy to configure per theme or feature
* Quick way to confirm success or notify users