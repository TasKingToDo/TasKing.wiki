## **useTheme Hook**
The `useTheme` custom React hook provides an easy way to access **light** or **dark** theme colors throughout the TasKing app based on the current user setting.

***

## **Purpose**
The `useTheme` hook:
* Reads the `darkMode` flag from the `SettingsContext`
* Returns the corresponding color set from `themes`
* Enables dynamic, global styling that adapts to dark or light mode instantly

***

## **Dependencies**
* `SettingsContext` → provides `darkMode` boolean
* `themes` → exported from `colors.tsx` containing light and dark palettes

***

## **Code Overview**
```tsx
import { useContext } from 'react';
import { SettingsContext } from './SettingsContext';
import { themes } from './colors';

const useTheme = () => {
  const settings = useContext(SettingsContext);
  return settings?.darkMode ? themes.dark : themes.light;
};

export default useTheme;
```
* Uses `useContext` to read the current theme mode
* Returns `themes.dark` or `themes.light` accordingly

***

## **Usage Example**
```tsx
import React from 'react';
import { View, Text } from 'react-native';
import useTheme from '../hooks/useTheme';

const ExampleComponent = () => {
  const colors = useTheme();

  return (
    <View style={{ backgroundColor: colors.background, padding: 20 }}>
      <Text style={{ color: colors.text }}>
        This respects the current theme!
      </Text>
    </View>
  );
};
```

***

## **Best Practices**
| **Do**                                        | **Avoid**                        |
|-----------------------------------------------|----------------------------------|
| Use `useTheme()` inside functional components | Calling outside component scope. |
| Combine with `SettingsContext` for toggling   | Hardcoding color values.         |

***

## **Related Files**
[`SettingsContext`](https://github.com/ZB103/TasKing/wiki/Settings) – provides the dark mode setting

[`colors.tsx`](https://github.com/ZB103/TasKing/wiki/colors) – defines both light and dark color palettes

`index.tsx` or root navigator – typically wraps the app with `SettingsContext.Provider`