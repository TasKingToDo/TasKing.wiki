## **Task Screen**
The **Task Screen**  is where users can view, complete, delete, sort, and expand their tasks. It is part of the **[Home screen's](https://github.com/ZB103/TasKing/wiki/Home-Screen)** bottom half and plays a central role in daily task management and XP/coin progression in TasKing.

***

## **Features Overview**
| **Feature**            | **Description**                                                 |
|------------------------|-----------------------------------------------------------------|
| **Task List**          | Displays all tasks stored in Firestore for the current user.    |
| **Swipe Actions**      | Swipe **right** to complete/undo a task, **left** to delete it. |
| **Repeat Support**     | Supports repeating tasks (daily, weekly, monthly, or custom).   |
| **Subtask Expansion**  | Press a task to view subtasks.                                  |
| **XP & Coins Updates** | Completing tasks adjusts user XP and balance.                   |
| **Sort task**          | Sort tasks by name, date, or time created.                      |

***

## **Task Object Structure**
Each task includes:
```tsx
{
  id: string,
  name: string,
  date: string,
  time: string,
  repeat: "none" | "daily" | "weekly" | "monthly" | { type: "days" | "weeks" | "months", interval: number },
  completed: boolean,
  createdAt: string,
  subtasks: { text: string }[]
}
```

***

## **Swipe Actions**
| **Swipe Directions** | **Action**    | **Effect**                               |
|----------------------|---------------|------------------------------------------|
| **Right**            | Complete/Undo | Adjust XP and balance, repeat if needed. |
| **Left**             | Delete Task   | Removes the task from Firestore.         |

***

## **Task Sorting**
Users can sort their tasks via a dropdown:
```tsx
<Picker>
  <Picker.Item label="Name" value="name" />
  <Picker.Item label="Date" value="date" />
  <Picker.Item label="Time Created (Oldest First)" value="createdAt" />
  <Picker.Item label="Time Created (Newest First)" value="reverseCreatedAt" />
</Picker>
```

***

## **Subtask Expnasion**
If a task contains subtasks, tapping the task reveals them:
```tsx
• Buy groceries  
• Wash dishes  
• Call mom
```
Only expands if `subtasks.length > 0`.

***

## **XP & Coin System**
Completing a task triggers:
* **XP & Balance gain**
* **Repeat logic** (if the task is recurring)
* **Toast Notification** (customized)

Example:
> ✅ Task Completed!  
> You gained 20 XP and 10 coins.

Undoing a task reverses the rewards.

***

## **Repeat Task Logic**
If a task is set to repeat:
* **Updates** `date` **field** based on interval
* Keeps task in the list for the next cycle

Supported repeat types:
* `"daily"` → +1 day
* `"weekly"` → +7 days
* `"monthly"` → +1 month
* `Custom` → based on `type` and `interval`

***

## **Toast Notifications**
Using [toastConfig](https://github.com/ZB103/TasKing/wiki/toastConfig), each task update displays a styled message:
* **Green** for completion
* **Blue** for undo
* Custom messages depending on XP and coin flow

***

## **User Interaction Summary**
| **Action**      | **Outcome**                            |
|-----------------|----------------------------------------|
| Tap Task        | Expand to show subtasks (if available) |
| Swipe right     | Complete or undo task                  |
| Swipe left      | Delete task                            |
| Change dropdown | Resort task list                       |

***

## **Task Styling**
| **Style**       | **Purpose**                                |
|-----------------|--------------------------------------------|
| `completedTask` | Adds a green background to completed tasks |
| `taskContainer` | Card-like shadow and padding               |
| `sortPicker`    | Controls dropdown style                    |
| `subtasks`      | Indented and styled bullet points          |

***

## Push Notifications
| **Function**                | **Purpose**                                               |
|-----------------------------|-----------------------------------------------------------|
| scheduleNotificaiton        | Schedules notification using presetHours and current time |
| handlePresetSelection       | Allows choice between 1, 2, or 24-hour reminder           |


## **Under the Hood**
* **Firebase Firestore**: Stores all task data by user
* `onSnapshot`: Live updates when Firestore data changes
* `Swipeable` from `react-native-gesture-handler`: Handles swipe logic
* **Context Providers**: Dark mode, auth, and settings support

***

## **Potential Future Improvements**
* Color-coded task categories
* Priority-based sorting
* Subtask checkboxes
* Daily XP tracker
