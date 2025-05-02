
# Create Task Screen

The **Create Task Screen** is the interface where users can build or edit a task from scratch. It offers tools for setting due dates, time, repeat logic, difficulty levels, collaborators, and subtasks — including AI-generated ones.

---

## Key Features

| Section                | Description                                                      |
|------------------------|------------------------------------------------------------------|
| **Task Name**          | Free text input for naming the task                              |
| **Date & Time Picker** | Uses platform-based `DateTimePicker` for deadline input          |
| **Repeat Options**     | Supports daily, weekly, monthly, and custom (e.g., every 3 days) |
| **Difficulty Slider**  | Assigns XP and coin rewards based on difficulty                  |
| **Collaboration**      | Allows assigning a friend with permission control                |
| **Subtasks**           | Add manually or generate automatically using AI                  |
| **Edit Mode**          | Task and subtasks are editable when re-opening via task ID       |

---

## Repeat Logic

Repeat types include:
- `none`
- `daily`
- `weekly`
- `monthly`
- `custom`: e.g., every `X` days/weeks/months

```ts
let repeatData = repeat === "custom"
  ? { type: customRepeatType, interval: parseInt(customRepeatValue) }
  : repeat;
```

---

## Difficulty System

- Controlled by a slider component with 5 levels:
  - Very Easy (5 XP)
  - Easy (10 XP)
  - Normal (20 XP)
  - Hard (35 XP)
  - Very Hard (50 XP)
- Sets both `xp` and `balance` when saving the task.

```ts
const selectedDifficulty = difficultyLevels[difficultyIndex];
```

---

## Task Collaboration

- User can choose a friend from their friend list (fetched from Firestore)
- Permissions:
  - `complete`: collaborator can complete task
  - `edit`: collaborator can edit and complete task

```ts
collaboratorId: selectedCollaborator,
collaboratorPermission: "complete" | "edit"
```

---

## AI-Generated Subtasks

Powered by Gemini API.

- Sends prompt based on task name.
- Parses plain-text response into subtasks.

```ts
const prompt = \`Please generate a sensible number of subtasks for: \${name}\`;
```

Example result:
```
1. Research topic
2. Draft outline
3. Write content
4. Review and edit
```

---

## Manual Subtasks

Users can add their own:
- Toggle edit mode by tapping a subtask
- Delete with the red X button

```ts
{subtasks.map((subtask, index) => (
  subtask.editable ? <TextInput ... /> : <Text ... />
))}
```

---

## Edit Mode

When a `taskId` is passed via navigation, the screen loads the existing task:

```ts
const { taskId } = route.params || {};
if (taskId) {
  const taskDoc = await getDoc(doc(FIREBASE_DB, "tasks", taskId));
}
```

Editable fields are pre-filled with original values.

---

## Smart Defaults

- Defaults to "Normal" difficulty
- Defaults repeat to `none`
- Default subtask list is empty unless loaded from Firestore
- Default time is current time

---

## Saving the Task

- New tasks are added with timestamp and update user stats
- Editing updates the existing document

```ts
if (taskId) updateDoc(...)
else addDoc(...)
```

Also increments `tasksCreated` in the `stats` collection.

---

## Extra Notes

- Uses `KeyboardAvoidingView` and `TouchableWithoutFeedback` for mobile UX
- Subtask list scrolls within a `ScrollView`
- Picker inputs are themed with dynamic colors

---
