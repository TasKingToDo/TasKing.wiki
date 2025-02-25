## **Custom Menu**
The **Custom Menu** provides a **popover-based navigation system** using:
* `react-native-popover-view` for menu popups.
* `Pressable` **components** for menu buttons.
* `Entypo` **icons** from Expo for visual representation.
One of the menu options opens a **modal** for **Resolution Upgrades**.

***

## **UI Overview**
| **Feature**           | **Description** |
|-----------------------|-----------------|
| **Menu Button**       | Opens the popover menu when clicked. |
| **Friends Button**    | Navigates to the **Friends Screen**. |
| **Statistics Button** | Navigates to the **Stats Screen**. |
| **Resolution Button** | Opens a modal for **Resolution Upgrades**. |
| **Settings Button**   | Navigates to the **Settings Screen**. |

***

## **Required Installation**
To use the **popover menu**, install:
```sh
npm install react-native-popover-view
```

***

## **Popover Menu Implementation**
The **menu icon** opens a popover with different navigation options.
```tsx
<Popover 
    from={(
        <Pressable style={styles.menu} onPress={() => setShowPopover(true)}>
            <Entypo name="menu" color={settings.darkMode ? colors.white : colors.black} size={70} />
        </Pressable>
    )}
    isVisible={showPopover}
    onRequestClose={handleCloseMenu}
    backgroundStyle={{backgroundColor: 'transparent'}}
    arrowSize={{width: 55, height: 10}}
    popoverStyle={{backgroundColor: settings.darkMode ? colors.secondary : colors.primary}}>
    <View>
        <Pressable style={styles.buttonItems} onPress={handleFriendsNav}>
            <Entypo name="user" size={50} />
            <Text style={{ fontSize: 40 }}>Friends</Text>
        </Pressable>
        <Pressable style={styles.buttonItems} onPress={handleStatsNav}>
            <Entypo name="line-graph" size={50} />
            <Text style={{ fontSize: 40 }}>Statistics</Text>
        </Pressable>
        <Pressable style={styles.buttonItems} onPress={() => setShowPopover(false)}>
            <Entypo name="arrow-up" size={50} />
            <Text style={{ fontSize: 40 }}>Resolution</Text>
        </Pressable>
        <Pressable style={styles.buttonItems} onPress={handleSettingsNav}>
            <Entypo name="cog" size={50} />
            <Text style={{ fontSize: 40 }}>Settings</Text>
        </Pressable>
    </View>
</Popover>
```
* **Opens a popover** when the menu button is pressed.
* **Contains navigation buttons** for different screens.
* Uses `Entypo` **icons** for a visual experience.

***

## **Navigation Functions**
Each menu item **closes the popover** and navigates to the corresponding screen.
### **Navigate to Friends Screen**
```tsx
const handleFriendsNav = () => {
    setShowPopover(false);
    navigation.navigate('Friends');
}
```

### **Navigate to Statistics Screen**
```tsx
const handleStatsNav = () => {
    setShowPopover(false);
    navigation.navigate('Stats');
}
```

### **Navigate to Settings Screen**
```tsx
const handleSettingsNav = () => {
    setShowPopover(false);
    navigation.navigate('Settings');
}
```
* **Automatically closes** the menu after selection.
* **Uses React Navigation** to switch screens.

***

## **Resolution Upgrade Modal**
The **Resolution Upgrade button** opens a modal instead of navigating.
```tsx
<Pressable style={styles.buttonItems} onPress={() => setShowPopover(false)}>
    <Entypo name="arrow-up" size={50} />
    <Text style={{ fontSize: 40 }}>Resolution</Text>
</Pressable>
```
* **Triggers a modal** for in-app upgrades.

***

## **Styling**
| **Style Property** | **Purpose**                    |
|--------------------|--------------------------------|
| `.container`       | Holds the popover menu.        |
| `.menu`            | Styles the menu button.        |
| `.buttonItems`     | Styles each menu option.       |
| `.divider`         | Creates spacing between items. |

```tsx
const styles = StyleSheet.create({
    buttonItems: {
        flexDirection: "row", 
        alignItems: "center",
    },
    container: {
        width: "17.5%",
        position: "relative",
        zIndex: 1000,
        pointerEvents: "auto",
    },
    menu: {
        height: 75,
        zIndex: 2000,
        alignSelf: "flex-start",
    },
})
```

***

## **Navigation**
| **Action**                     | **Destination**                  |
|--------------------------------|----------------------------------|
| Clicking **Friends Button**    | Navigates to **Friends Screen**  |
| Clicking **Statistics Button** | Navigates to **Stats Screen**    |
| Clicking **Resolution Button** | Opens a **modal for upgrades**.  |
| Clicking **Settings Button**   | Navigates to **Settings Screen** |

***

## **Potential Future Improvements**
* Add **animation effects** when opening the popover.
* Implement **custom themes** for different UI styles.
* Improve **modal functionality** for **Resolution Upgrades**.