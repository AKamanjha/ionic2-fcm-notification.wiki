# Welcome to the ionic2-fcm-notification wiki!
## steps to run the project
1. Add  > google-services.json into the root directory 
2. ### Install the Cordova and Ionic Native plugins:
   * > $ ionic cordova plugin add cordova-plugin-fcm
   * > $ npm install --save @ionic-native/fcm
3. Add this plugin to your app's module
4. ### Build the app
   > ionic cordova build android --prod --release
