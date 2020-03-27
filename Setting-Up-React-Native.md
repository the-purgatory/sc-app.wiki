> When in doubt follow official docs [here](https://reactnative.dev/docs/environment-setup)

## App Setup
1. Install node version `12.16.1`, use [NVM](https://www.sitepoint.com/quick-tip-multiple-versions-node-nvm/) to manage multiple node versions in your system.
2. Download and install [JDK version 8](https://www.oracle.com/java/technologies/javase-jdk8-downloads.html)
    * If facing issues, you can also add to your ~/.bashrc - `export JAVA_HOME=<Your Android Studio path here>/jre`
3. Download and install [Android Studio](https://developer.android.com/studio/index.html) and follow react native setup [docs](https://reactnative.dev/docs/environment-setup)
4. Install [Watchman](https://facebook.github.io/watchman/docs/install)
5. After all the things above, we needed a specific version for react-native too - 
  `react-native init SemanticChat --version react-native@0.61.3`
    * Can use many options for the react-native CLI. As per their [code](https://github.com/react-native-community/cli/blob/master/packages/cli/src/commands/init/index.ts#L24)
6. If max file watch limit error was raised by CLI - `echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p`
7. Connect to device as mentioned [here](https://reactnative.dev/docs/running-on-device)
8. Run `react-native run-android` to build the app on the device or emulator.
    * For device, building app once sustains the app in phone - just use `react-native start` or `yarn start` going forward.

## Debugging
1. Install stable release of [react-native-debugger](https://github.com/jhen0409/react-native-debugger)
2. For enabling debugging run - `adb -s <DEVICE_ID> reverse tcp:8081 tcp:8081`
    * Chrome debugger and react-native debugger both are listening on port 8081
3. For RND to run - close chrome debugger, run RND and refresh App
    * Be sure to enable debugging option from app options