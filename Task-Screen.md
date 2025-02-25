## **Task Screen**
The **Task Screen** is the bottom half of the **[Home Screen](https://github.com/ZB103/TasKing/wiki/Home-Screen)** and displays all the user’s tasks for the day.
Users can view, complete, delete, or sort tasks.
* **The Task Screen remains hidden until the middle bar is dragged up, covering the Shop Screen.**

***

## **UI Overview**
| **Feature**              | **Description**                                                  |
|--------------------------|------------------------------------------------------------------|
| **Task List**            | Displays all tasks retrieved from Firestore.                     |
| **Swipe Actions**        | Swipe **right** to complete a task, **left** to delete it.       |
| **Sorting Options**      | Users can sort tasks by **Name**, **Date**, or **Created Time**. |
| **Expandable Tasks**     | Clicking a task expands it to reveal more details.               |

***

## **Task Functionality**
### **Fetching Tasks from Firestore**
Tasks are retrieved from Firestore based on the logged-in user.
```tsx
const fetchUserTasks = async () => {
    if (!user) return;

    try {
        const q = query(collection(FIREBASE_DB, "tasks"), where("userId", "==", user.uid));
        const querySnapshot = await getDocs(q);
        let fetchedTasks: Task[] = querySnapshot.docs.map(doc => ({
            id: doc.id,
            name: data.name || "Unnamed Task",
            date: data.date || "No Date",
            time: data.time || "No Time",
            repeat: data.repeat || "none",
            completed: data.completed ?? false,
            createdAt: data.createdAt || "No Timestamp",
        }));

        setTasks(sortTasks(fetchedTasks, sortOption));
    } catch (error) {
        console.error("Error fetching tasks:", error);
    } finally {
        setLoading(false);
    }
};
```
* Fetches only tasks **assigned to the logged-in user**.
* Uses `sortTasks()` to arrange tasks by **Name**, **Date**, or **Created Time**.

### **Sorting Task**
Tasks can be sorted using the `Picker` component.
```tsx
const sortTasks = (tasks: Task[], option: string): Task[] => {
    return [...tasks].sort((a, b) => {
        if (option === 'name') return a.name.localeCompare(b.name);
        if (option === 'date') return new Date(a.date).getTime() - new Date(b.date).getTime();
        if (option === 'createdAt') return new Date(a.createdAt).getTime() - new Date(b.createdAt).getTime();
        if (option === 'reverseCreatedAt') return new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime();
        return 0;
    });
};
```
* Users can sort tasks by:
  * **Name**
  * **Date**
  * **Created Time (Oldest First)**
  * **Created Time (Newest First)**

### **Swipe to Complete or Delete Tasks**
Users can **swipe left** to delete a task or **swipe right** to complete it.
```tsx
const handleCompleteTask = async (task: Task) => {
    if (!user) return;

    try {
        const taskRef = doc(FIREBASE_DB, "tasks", task.id);
        const userRef = doc(FIREBASE_DB, "users", user.uid);

        // Fetch user data
        const userSnap = await getDoc(userRef);
        const userData = userSnap.data();

        // XP & Balance Updates
        const newXp = task.completed ? userData.xp - task.xp : userData.xp + task.xp;
        const newBalance = task.completed ? userData.balance - task.balance : userData.balance + task.balance;

        await updateDoc(userRef, { xp: Math.max(0, newXp), balance: Math.max(0, newBalance) });
        await updateDoc(taskRef, { completed: !task.completed });

        alert(task.completed ? "Task undone! XP and coins removed." : "Task completed! XP and coins added.");
        fetchUserTasks();
    } catch (error) {
        console.error("Error updating task:", error);
    }
};
```
* Completing a task **adds XP and coins**.
* Undoing a task **removes XP and coins**.

***

## **User Interaction**
| **Action**         | **Result**                              |
|--------------------|-----------------------------------------|
| **Tap Task**       | Expands to reveal details.              |
| **Swipe Right**    | Marks the task as **Completed**.        |
| **Swipe Left**     | **Deletes** the task.                   |
| **Change Sorting** | Updates task list order.                |

***

## **Potential Future Improvements**
* Add **animations** when expanding tasks.
* Implement **custom categories** for tasks.
* Improve **error handling** for Firestore operations.
