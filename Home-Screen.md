## **Home Screen**
The Home Screen is the first screen users see after logging in. It consists of:
* **Top half**: Displays the [**Shop Screen**](https://github.com/ZB103/TasKing/wiki/Shop-functionality).
* **Bottom half**: Displays the **Task Sheet**.
* **Navigation Bar (Navbar)**: Contains links to other screens and displays the user’s **level** and **progress bar**.

***

## **UI Layout**
| **Section**         | **Description**                                                                                                         |
|---------------------|-------------------------------------------------------------------------------------------------------------------------|
| **Shop Screen**     | Displayed in the **top half** of the screen.                                                                            |
| **Task Sheet**      | Displayed in the **bottom half** of the screen.                                                                         |
| **Navigation Bar**  | Contains buttons leading to **Settings**, **Friends**, **Stats**, **Resolution Upgrade**, and a **Create Task** button. |
| **XP Progress Bar** | Displays the user’s current XP and level.                                                                               |
### **How it Works**
1. Users can drag the top part of the task sheet:
   * **Upward** → Expands the Task Sheet.
   * **Downward** → Expands the Shop Screen.
   * **Center position** → Both sections are partially visible.
2. The **Navbar** remains visible unless the **Shop Screen** is fully expanded.
3. Users gain XP, which updates dynamically in the **progress bar**.
***

## **Features and Functionality**
### **Draggable Middle Bar**
The middle bar is controlled using **Reanimated** for smooth transitions.
```tsx
const gesture = Gesture.Pan()
    .onUpdate((event) => {
        translateY.value = event.translationY;
    })
    .onEnd(() => {
        let targetPosition = MID_POSITION;
        if (translateY.value < -height * 0.15) {
            targetPosition = TOP_EXPANDED;
        } else if (translateY.value > height * 0.15) {
            targetPosition = BOTTOM_EXPANDED;
        }
        translateY.value = withSpring(targetPosition);
    });
```
* Determines how much the user drags the bar.
* Expands/collapses [**Shop Screen**](https://github.com/ZB103/TasKing/wiki/Shop-functionality) and **Task Sheet** accordingly.

### **XP & Level Progression**
The XP system calculates user levels dynamically.
```tsx
const calculateLevel = (xp: number) => {
    let level = 0;
    let xpThreshold = 0;
    let nextThreshold = 20;

    while (xp >= xpThreshold + nextThreshold) {
        xpThreshold += nextThreshold;
        level++;
    }

    return { level, xpThreshold, nextThreshold };
};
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
* Displays XP progress as a percentage.

***

## **Navigation Menu (Navbar)**
The **navbar** contains shortcuts to essential screens.
| **Button**              | **Description**                                                                              |
|-------------------------|----------------------------------------------------------------------------------------------|
| **Settings**            | Navigates to [**Settings Screen**](https://github.com/ZB103/TasKing/wiki/SettingsScreen).    |
| **Friends**             | Navigates to [**Friends Screen**](https://github.com/ZB103/TasKing/wiki/FriendsScreen).      |
| **Stats**               | Navigates to [**Stats Screen**](https://github.com/ZB103/TasKing/wiki/StatisticsScreen).     |
| **Resolution Upgrade**  | Opens an [upgrade popup](https://github.com/ZB103/TasKing/wiki/Resolution).                  |
| **Create Task**         | Opens the [**Create Task**](https://github.com/ZB103/TasKing/wiki/CreateTaskScreen) screen.  |
