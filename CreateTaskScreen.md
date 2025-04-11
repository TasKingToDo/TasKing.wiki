## **Create Task Screen**
The **Create Task Screen** allows users to:
* Enter a task with a name, date, and time
* Set repeat frequency and difficulty
* Add a collaborator and edit their permissions
* Add subtasks (manual or AI-generated)
* Submit the task to Firestore

It combines form inputs, visual sliders, pickers, and a subtask builder into one flexible and powerful task creation view.

***

## **Features Overview**
| **Feature**                  | **Description**                                                     |
|------------------------------|---------------------------------------------------------------------|
| **Date & Time Input**        | Schedule the task.                                                  |
| **Repeat Options**           | Set task recurrence (Daily, Weekly, Monthly, or Custom).            |
| **Difficulty Slider**        | Assign task difficulty and earn XP/coins based on it.               |
| **Collaborator Selection**   | Select a friend to collaborate on a task with.                      |
| **Collaborator Permissions** | Select permissions for collaborator, complete or edit and complete. |
| **AI Subtask Generation**    | Quickly populate subtasks via AI.                                   |
| **Manual Subtasks**          | Add your own subtasks and edit them inline.                         |
| **Save Task**                | Submits the new task to Firebase Firestore.                         |
| **Dark Mode Support**        | Responsive to user’s dark mode setting.                             |

***

## **Input Fields**
### **Task Name**
```tsx
<TextInput
    style={styles.textInput}
    value={name}
    onChangeText={setName}
    placeholder="Task Name"
    autoCapitalize="none"
/>
```
* Allows users to enter a **task title**.

### **Date & Time**
```tsx
<TextInput 
    style={styles.textInput}
    value={date}
    onChangeText={(text) => handleDateChange(text)}
    placeholder="YYYY-MM-DD"
    keyboardType="numeric"
    maxLength={10}
/>
<TextInput
    style={styles.textInput}
    value={time}
    onChangeText={(text) => handleTimeChange(text)}
    placeholder="HH:MM AM/PM"
    keyboardType="default"
    maxLength={8}
/>

```
* Ensures **proper date format** (YYYY-MM-DD).
* Enforces **valid time format** (HH:MM AM/PM).

***

## **Task Data Structure**
The submitted task is saved with this structure:
```tsx
{
  userId: string,
  name: string,
  date: string,
  time: string,
  subtask: [{ text: string, editable: boolean }],
  repeat: string | { type: string, interval: number },
  createdAt: ISODate,
  xp: number,
  balance: number,
  difficulty: string,
  collaboratorId: string,
  collaboratorPermission: string
}
```

***

## **Date & Time Input**
* Date must be in `YYYY-MM-DD` format
* Time must be in `HH:MM AM/PM` format
* Input is validated as user types

> Errors are displayed if format is incorrect.

***

## **Repeat Options**
| **Option** | **Description**                                    |
|------------|----------------------------------------------------|
| None       | No repetition                                      |
| Daily      | Repeats every day                                  |
| Weekly     | Repeats every week                                 |
| Monthly    | Repeats every month                                |
| Custom     | Custom frequency (e.g., every 3 days/weeks/months) |
When "Custom" is selected, users provide:
* A number (e.g., `3`)
* A type (`days`, `weeks`, or `months`)

***

## **Difficulty and Rewards**
The slider lets users select a task difficulty. XP and Coin rewards scale accordingly:
| **Difficulty** | **XP** | **Coins** |
|----------------|--------|-----------|
| **Very Easy**  | 5      | 5         |
| **Easy**       | 10     | 8         |
| **Normal**     | 20     | 10        |
| **Hard**       | 35     | 12        |
| **Very Hard**  | 50     | 15        |

***

## **Subtasks**
### **Add Manually**
Press the ✏️ icon to create a basic subtask.

### **Generate with AI**
Press the 🤖 icon to auto-generate subtasks.
(Simulated placeholder AI for now)

### **Edit / Delete**
* Tap a subtask to edit its text
* Press the ❌ icon to remove it

***

## **Save Task to Firestore**
When the **Save** button is pressed:
* All form values are collected
* Subtasks, XP, balance, and repeat settings are bundled
* A `tasks` document is created in Firestore

Success → Navigates back to `Home`.
Failure → Shows an alert with the error.

***

## **Navigation**
| **Button** | **Description**                   |
|------------|-----------------------------------|
| **Back**   | Returns to Previous Screen.       |
| **Save**   | Submits task and returns to Home. |

***

## **Validation Summary**
| **Field** | **Validation Rule**                |
|-----------|------------------------------------|
| Name      | Required                           |
| Date      | Format: `YYYY-MM-DD`               |
| Time      | Format: `HH:MM AM/PM`              |
| Subtasks  | Optional (can be AI or user added) |

***

## **Tech Stack**
* **React Native** + **Expo**
* **Firebase Firestore**
* **Context API** for Auth & Settings
* `react-native-gesture-handler` for smooth scrolling
* `react-native-reanimated` for layout responsiveness