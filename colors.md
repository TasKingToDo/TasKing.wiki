TasKing uses a **themed color system** that dynamically supports both **light mode** and **dark mode** through a centralized `colors.tsx` configuration.

This file exports two complete color palettes:
* `lightColors`
* `darkColors`

Each palette is bundled under the `themes` object and is accessed through the global theme context.

***

## **Structure**
```tsx
export const themes = {
  light: lightColors,
  dark: darkColors,
};
```
To use:
```tsx
const theme = useTheme();
<View style={{ backgroundColor: theme.background }} />
```

***

## **Light Theme**
| **Key**           | **Hex Code** | **Purpose**                         |
|-------------------|--------------|-------------------------------------|
| `primary`         | `#7fc0c6`    | Main accent color (buttons, bars).  |
| `primarySoft`     | `#C4D7D8`    | Muted background accents.           |
| `emphasis`        | `#b5cccd`    | Slightly stronger highlights.       |
| `secondary`       | `#834971`    | Secondary actions (menus, headers). |
| `black`           | `#262C29`    | Primary text.                       |
| `white`           | `#E7F0F1`    | Backgrounds.                        |
| `grey`            | `#808080`    | Placeholder and muted UI.           |
| `accept`          | `#4ecd24`    | Success, confirm buttons.           |
| `decline`         | `#fc5c65`    | Errors, decline buttons.            |
| `background`      | `#E7F0F1`    | Global background color.            |
| `text`            | `#262C29`    | Text color.                         |
| `inputBackground` | `#ffffff`    | Form input background.              |
| `inputBorder`     | `#262C29`    | Input field borders.                |
| `placeholder`     | `#808080`    | Input placeholder text.             |
| `card`            | `#ffffff`    | Card body background.               |
| `cardHeader`      | `#C4D7D8`    | Card title area.                    |
| `cardBorder`      | `#C4D7D8`    | Card outlines.                      |

***

## **Dark Theme**
| **Key**           | **Hex Code** | **Purpose**                         |
|-------------------|--------------|-------------------------------------|
| `primary`         | `#5fa6ad`    | Main accent color (buttons, bars).  |
| `primarySoft`     | `#3a4f51`    | Muted background accents.           |
| `emphasis`        | `#5d7576`    | Slightly stronger highlights.       |
| `secondary`       | `#a96ba0`    | Secondary actions (menus, headers). |
| `black`           | `#f0f4f3`    | Primary text.                       |
| `white`           | `#1b1f1d`    | Backgrounds.                        |
| `grey`            | `#a0a0a0`    | Placeholder and muted UI.           |
| `accept`          | `#6fdc4f`    | Success, confirm buttons.           |
| `decline`         | `#ff6b75`    | Errors, decline buttons.            |
| `background`      | `#1b1f1d`    | Global background color.            |
| `text`            | `#f0f4f3`    | Text color.                         |
| `inputBackground` | `#232323`    | Form input background.              |
| `inputBorder`     | `#f0f4f3`    | Input field borders.                |
| `placeholder`     | `#a0a0a0`    | Input placeholder text.             |
| `card`            | `#232323`    | Card body background.               |
| `cardHeader`      | `#3a4f51`    | Card title area.                    |
| `cardBorder`      | `#3a4f51`    | Card outlines.                      |

***

## **Sample Usage**
```tsx
import { useContext } from 'react';
import { SettingsContext } from '../config/SettingsContext';

const MyComponent = () => {
  const settings = useContext(SettingsContext);
  const theme = settings.darkMode ? themes.dark : themes.light;

  return (
    <View style={{ backgroundColor: theme.background }}>
      <Text style={{ color: theme.text }}>Hello, themed world!</Text>
    </View>
  );
};
```

***

## **Benefits of Centralized Theming**
* Easy to **toggle between light/dark modes**
* Keeps UI consistent across screens
* Makes styling easier to maintain
* Enables dynamic responsiveness to user preferences