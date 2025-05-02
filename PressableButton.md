# PressableButton

`PressableButton` is a custom wrapper around React Native's `Pressable` component. It simplifies styling and adds optional haptic feedback and shadow animations, creating a consistent and responsive interaction experience across the app.

---

## Key Features

| Feature                   | Description                                  |
|---------------------------|----------------------------------------------|
| **Haptic Feedback**       | Optional vibration when button is pressed    |
| **Animated Press Effect** | Shrinks on press with slight scaling         |
| **Dynamic Shadow**        | Shows a light shadow only when pressed       |
| **Cross-Platform**        | Works on both Android and iOS                |
| **Prop Friendly**         | Accepts all standard `Pressable` props       |

---

## Props

| Prop       | Type                    | Description                                               |
|------------|-------------------------|-----------------------------------------------------------|
| `haptic`   | boolean                 | If true, triggers medium haptic feedback on press         |
| `shadow`   | boolean                 | If true (default), shows a temporary shadow while pressed |
| `style`    | ViewStyle / ViewStyle[] | Custom style for the button                               |
| `onPress`  | function                | Called when the button is pressed                         |
| `children` | node                    | Button content (text, icon, etc.)                         |

---

## Example Usage

```tsx
<PressableButton haptic style={{ backgroundColor: 'blue', padding: 10 }} onPress={() => console.log("Pressed")}>
  <Text style={{ color: 'white' }}>Tap Me</Text>
</PressableButton>
```

---

## How It Works

### Press Animation

Applies a scaling transform and optional shadow when the button is pressed:

```ts
style={({ pressed }) => ({
  transform: [{ scale: pressed ? 0.95 : 1 }],
  shadowOpacity: pressed ? 0.15 : 0,
  ...
})}
```

### Haptic Feedback

Uses Expo Haptics API:

```ts
if (haptic) Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium);
```

### Shadow Only On Press

Shadow is conditionally applied for performance and style cleanliness.

---

## Integration

This component is used throughout the app in place of `TouchableOpacity` or `Pressable` to maintain consistent user interaction feedback.

---