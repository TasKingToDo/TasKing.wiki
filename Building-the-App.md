# Important: The application is currently unable to bundle into an apk due to structuring issues. This page will remain as a guide for when it is able to do so

***

## Using Metro

In the TasKing root directory, run the following command: 

```
npx react-native bundle --entry-file app/index.tsx --bundle-output android/app/src/main/assets/index.android.bundle --platform android --dev false --reset-cache
```

***

## Using Gradle

Ensure that the Android SDK is installed on your PC and is in your PATH if on Windows.

In the TasKing root directory, run the following command: 

```
npx expo prebuild
```

After execution, navigate to the `.android` directory in CLI and run the command 

`gradlew assembleDebug` for testing

or

`gradlew assembleRelease` for a release build.
