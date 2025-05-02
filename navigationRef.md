# Navigation Ref

The `navigationRef` is a global reference to the app's navigation container. It allows imperative navigation actions to be triggered outside of screen components, such as from contexts, toast handlers, or background logic.

---

## Purpose

Normally, `useNavigation()` is only accessible inside React Navigation screen components. To allow navigation from external files (like `authContext.tsx`), we use a `navigationRef` with `React.createRef()`.

---

## Core Structure

```ts
import { createNavigationContainerRef } from '@react-navigation/native';

export const navigationRef = createNavigationContainerRef();

export function navigate(name: string, params?: any) {
  if (navigationRef.isReady()) {
    navigationRef.navigate(name, params);
  }
}
```

---

## Usage Examples

### Navigate from Context or Toast

```ts
Toast.show({
  text1: "Friend Request",
  onPress: () => {
    Toast.hide();
    setTimeout(() => {
      if (navigationRef.isReady()) {
        navigationRef.navigate("Friends");
      }
    }, 100);
  }
});
```

### Navigate After Async Logic

```ts
if (navigationRef.isReady()) {
  navigationRef.navigate("Home", { from: "login" });
}
```

---

## Setup in App Root

Be sure to bind the `navigationRef` to your `NavigationContainer` in `App.tsx`:

```tsx
import { NavigationContainer } from '@react-navigation/native';
import { navigationRef } from './config/navigationRef';

<NavigationContainer ref={navigationRef}>
  {/* Your app screens */}
</NavigationContainer>
```

---

## Safety Checks

Always check `.isReady()` before calling `navigate()` to avoid runtime errors during boot.

```ts
if (navigationRef.isReady()) {
  navigationRef.navigate(...);
}
```

---

## Additional Notes

- Especially useful for cross-cutting concerns like auth, notifications, and analytics.
- Navigation ref can also support `.goBack()`, `.reset()`, or `.replace()` if extended.

---