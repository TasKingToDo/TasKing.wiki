## **Resolution Upgrade System**
The Resolution Upgrade System allows users to enhance the visual quality of their character avatar by upgrading from 4-bit to 8-bit, and eventually to 16-bit.

***

## **How It Works**
* Users begin at 4-bit resolution (default).
* Upgrades become available as the user:
* Gains progress points.
* Earns and spends in-app balance (coins).
* Each tier must be unlocked before it's selectable.
* The upgrade system is accessible via the **menu popover** → **Resolution**.

***

## **Resolution Levels**
| **Resolution** | **Requirements to Unlock** | **Cost (Coins)** | Unlocked by Default?** |
|----------------|----------------------------|------------------|------------------------|
| **4-bit**      | **None**                   | **Free**         | **Yes**                |
| **8-bit**      | **100 Progress**           | **100 Coins**    | **No**                 |
| **16-bit**     | **400 Progress**           | **250 Coins**    | **No**                 |

***

## **Example Flow**
* User opens the **custom menu**.
* Clicks the **Resolution** button.
* A modal appears with available resolutions.
* User sees **requirements** and cost for upgrades.
* When eligible, the resolution becomes selectable.

***

## **Resolution UI Breakdown**
The modal UI uses:
* `Modal` for the resolution window.
* `Pressable` for resolution buttons.
* Conditional styling for:
    * Locked resolutions
    * Currently selected resolution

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
* Expands/collapses **[Shop Screen](https://github.com/ZB103/TasKing/wiki/Shop-functionality)** and **[Task Screen](https://github.com/ZB103/TasKing/wiki/Task-Screen)** accordingly.

### **XP & Level Progression**
The XP system calculates user levels dynamically.
```tsx
const calculateLevel = (xp) => {
    let level = 0;
    let xpThreshold = 0;
    let nextThreshold = 20;

    while (xp >= xpThreshold + nextThreshold) {
        xpThreshold += nextThreshold;
        level++;
        nextThreshold += 20;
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

## **Accessing the Upgrade**
* Tap the **Menu Icon** (top left or nav bar).
* Select **Resolution**.
* Choose the highest available resolution.

***

## **Potential Future Improvements**
* Add resolution previews (image thumbnails)
* Show current resolution on profile
* Animate the upgrade effect
* Tie resolution to XP milestones
