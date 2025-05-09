***

## Using Expo EAS

Developers may build a debug version of the app using Expo's EAS. First, install the required packages with this command, providing accurate information for the TasKing app.

```
npm install --global eas-cli && npx create-expo-app
```

When the packages are successfully installed, run the following command.

```
eas build -p android --profile preview
```

Log in with an EAS account and choose the platform of choice to be compiled. If choosing android, the newly-created eas.json file in the app's root directory may be edited to generate Android App Bundle (.aab) files or Android Package Kit (.apk) files depending on the developer's needs.
