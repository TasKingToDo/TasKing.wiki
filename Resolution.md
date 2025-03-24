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

Each option updates the user's **current resolution** in Firestore.

***

## **Firestore Integration**
The selected resolution is saved per user:
```tsx
await updateDoc(userRef, { currentresolution: resolution });
```
Balance and progress requirements are checked:
```tsx
if (progress < requiredProgress || balance < cost) {
  alert("Requirements not met.");
}
```

***

## **Locked Resolution Behavior**
If a user tries to select a locked resolution:
* The button is **disabled**.
* A message displays:
```makefile
(Progress: 75/100, Cost: 100)
```
Once the user meets the criteria:
* The resolution **unlocks automatically**.
* It's stored in Firestore.
* A visual border highlights the selected resolution.

***

## **How to Earn Progress and Balance**
Progress is earned through:
* Completing tasks

Balance is earned through:
* Task completion (based on difficulty)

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
