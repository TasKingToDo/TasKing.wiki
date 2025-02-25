## **Create Task Screen**
The **Create Task Screen** allows users to:
* **Set task details** (name, date, time, repeat frequency).
* **Assign difficulty levels** (which determine XP and rewards).
* **Automatically generate subtasks** using AI (not implemented yet).

***

## **UI Overview**
| **Feature**            | **Description**                                                            |
|------------------------|----------------------------------------------------------------------------|
| **Task Name Input**    | Users can enter the task's title.                                          |
| **Date & Time Input**  | Tasks are assigned a **date** and **time** for scheduling.                 |
| **Repeat Option**      | Users can select a repeating schedule (Daily, Weekly, Monthly, or Custom). |
| **Difficulty Slider**  | Adjusts task difficulty, which determines XP & coin rewards.               |
| **Save Button**        | Saves the task to Firestore and navigates back to Home.                    |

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
* **Levels up** users based on XP.
* Adjusts the **progress bar** dynamically.

### **XP Progress Bar**
A **progress bar** visually represents the user's XP progression.
```tsx
<Progress.Bar 
    progress={xpProgress}
    width={150}
    height={30}
    color={colors.accept}
    borderColor={colors.black}
/>
<Text>{Math.round(xpProgress * 100)}%</Text>
```
* Ensures **proper date format** (YYYY-MM-DD).
* Enforces **valid time format** (HH:MM AM/PM).

***

## **Repeat Options**
Users can set a task to repeat **Daily**, **Weekly**, **Monthly**, or **Custom**.
```tsx
<Picker
    selectedValue={repeat}
    style={styles.repeatPickers}
    onValueChange={(itemValue) => setRepeat(itemValue)}
>
    <Picker.Item label="None" value="none" />
    <Picker.Item label="Daily" value="daily" />
    <Picker.Item label="Weekly" value="weekly" />
    <Picker.Item label="Monthly" value="monthly" />
    <Picker.Item label="Custom" value="custom" />
</Picker>
```
If **Custom** is selected, users can set:
```tsx
<TextInput
    style={styles.textInput}
    keyboardType="numeric"
    value={customRepeatValue}
    onChangeText={setCustomRepeatValue}
/>
<Picker
    selectedValue={customRepeatType}
    onValueChange={(itemValue) => setCustomRepeatType(itemValue)}
>
    <Picker.Item label="Days" value="days" />
    <Picker.Item label="Weeks" value="weeks" />
    <Picker.Item label="Months" value="months" />
</Picker>
```
* Users can specify **every X days/weeks/months**.

***

## **Task Difficulty (XP & Rewards)**
Users can set **task difficulty**, which **determines XP & coin rewards**.
### **Difficulty Levels**
| **Difficulty** | **XP Earned** | **Coins Earned** |
|----------------|---------------|------------------|
| **Very Easy**  | 5 XP          | 5 Coins          |
| **Easy**       | 10 XP         | 8 Coins          |
| **Normal**     | 20 XP         | 10 Coins         |
| **Hard**       | 35 XP         | 12 Coins         |
| **Very Hard**  | 50 XP         | 15 Coins         |

### **Slider Implementation**
```tsx
<Slider
    style={{ width: 250, height: 40 }}
    minimumValue={0}
    maximumValue={4}
    step={1}
    value={difficultyIndex}
    onValueChange={(value) => difficultyIndexRef.current = value}
    onSlidingComplete={(value) => setDifficultyIndex(value)}
    minimumTrackTintColor={colors.primary}
    maximumTrackTintColor={colors.secondary}
    thumbTintColor={colors.accept}
/>
<Text>Reward: {difficultyLevels[difficultyIndex].xp} XP | {difficultyLevels[difficultyIndex].balance} Coins</Text>
```
* Selecting **higher difficulty** increases **XP and coin rewards**.

***

## **Saving the Task**
When users **press Save**, the task is stored in Firestore
```tsx
const handleSaveTask = async () => {
    try {
        let repeatData = repeat === "custom"
            ? { type: customRepeatType, interval: parseInt(customRepeatValue) }
            : repeat;

        const selectedDifficulty = difficultyLevels[difficultyIndex];

        await addDoc(collection(FIREBASE_DB, "tasks"), {
            userId: user.uid,
            name: name,
            date: date,
            time: time,
            repeat: repeatData,
            createdAt: new Date().toISOString(),
            xp: selectedDifficulty.xp,
            balance: selectedDifficulty.balance,
            difficulty: selectedDifficulty.label,
        });

        alert("Task has been created!");
        navigation.navigate('Home');
    } catch (error) {
        console.error("Error adding document: ", error);
        alert("Failed to save task.");
    }
};
```
* **Stores task in Firestore** with:
  * Name, Date, Time, Repeat settings.
  * **XP & Coin rewards based on difficulty**.
* **Navigates back to Home Screen**.

***

## **Navigation**
| **Button**               | **Description**                                                                 |
|--------------------------|---------------------------------------------------------------------------------|
| Clicking **Back Button** | Returns to **[Home Screen](https://github.com/ZB103/TasKing/wiki/HomeScreen)**. |
| Clicking **Save Button** | Savers task to Firestore.                                                       |

***

## **Potential Future Improvements**
* Allow users to **add subtasks** under a task.
* Implement **AI-generated subtasks** based on task category.
* Add **priority levels** for tasks.
* Enable **collaborative tasks** (assign tasks to friends).