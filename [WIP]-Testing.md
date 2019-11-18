# General information

In this part we are presented UI tests for ox-coi app, they base on flutter_drive from Flutter. Flutter_driver library provides API to test Flutter applications that run on real devices and emulators. 
If you don't now something about flutter_drive, don't worry ! You can learn more about it [here](https://flutter.dev/docs/cookbook/testing/integration/introduction).
Big thank for your reading and your contribution. Feel free to suggest something.

# Where to find tests ?

All app testing is based on two packages and one file: ox-coi/test_driver and ox-coi/tools and keyMapping.
* [Test_driver](https://github.com/open-xchange/ox-coi/tree/develop/test_driver) contains **logs** and **setup** folder, and **all integration tests**. Setup folder contains needed files for before during and after running the tests.
* [Tools](https://github.com/open-xchange/ox-coi/tree/develop/tools) contains other scripts, but only the shell scripts for single and complete integration tests are important to run the tests. This is the way to automate all single tests. The using IDE here is Android Studio.
* [keyMapping.dart](https://github.com/open-xchange/ox-coi/blob/develop/lib/src/utils/keyMapping.dart) contains keys which the driver need to find UI elements.

# How to run the test ?
The way to run tests for ox-coi are the same for all operating systems, where the project is already configured.
To prepare your operating System to build and start ox-coi app let see [here](https://github.com/open-xchange/ox-coi/wiki). Generally you can find a really good guide line of the [flutter official homepage](https://flutter.dev/docs/cookbook/testing/integration/introduction) how to run integration tests with flutter_driver.  

* **Prerequisite**:
  * **install** Android Debug Bridge([adb](https://wiki.ubuntuusers.de/adb/)) and [applesimutils](https://github.com/wix/AppleSimulatorUtils): this will be use to grant permission on your android emulator and iOS simulator respectively, before flutter driver driving the tests. Adb is also include in Android SDK Platform-Tools, so you don't need to install it more if your are Android SDK is up to date. 

* **Open terminal** and move to the tools directory in the project and run the test you want. 

* For **single integration** test run: 

``` 

/test.runSingleIntegrationTest.sh android emulator-5554 com.openxchange.oxcoi.dev login_test.dart 

```

This will start only the **login_test.dart** 
* For **full integration** test run: 

```

 /test.runIntegrationTests.sh android emulator-5554 com.openxchange.oxcoi.dev 

```
This will run one by one all integration tests, which are in the /tools directory. A log file is also available in /test_driver/logs 
 
# How to write integration tests with flutter_driver ?
In all cases test writing and Running consists of 4 steps, but the first way to do is to import the [flutter_driver dependencies](https://github.com/open-xchange/ox-coi/blob/develop/pubspec.yaml), 
 
    1 - Create the instrumented app    
    2 - Install Setup (like: Grant all permissions, etc.)    
    3 - Create SerializableFinders to locate specific widgets
    4 - Test the important scenario      
    5 - Disconnect the flutter_driver  

* **Create the instrumented app**.  
The [instrumented app](https://github.com/open-xchange/ox-coi/blob/develop/test_driver/setup/app.dart) app has two principal tasks, which are: **To enable flutter driver extensions** and **run the app** where we want to test UI. Run the below command from the root of the project 
  * will build the **--target app.dart** for the given device 
  * installs it on the emulator or simulator   
  * starts the app
  * and runs the test_files.dart
```
flutter drive -d ${deviceId} --target=test_driver/setup/app.dart --driver=${test_file.dart} 
```

* **Install Setup** 
   * **Grant all permissions** to get access to all devices you need to test: like microphone, calendar, camera, etc.               There is a **fundamental difference** between adb and applesimutils. While adb does **not require a restart** of the device when installing permissions on Android Emulator, the device **must be restarted** after installing Permission with appsimultil on the IOS Simulator. And when restarting the Device, flutter_driver loses connection to the app. Then once the test is launches and the permissions are installed, then flutter_driver can connect itself with the app, and has the task to check the UI element and functionalities using [SerializableFinders](https://api.flutter.dev/flutter/flutter_driver/CommonFinders-class.html). This is why the permission of IOS Simulator is done in the shell script, each time before the installation of the app and start of the test. The app is uninstalled at the end of every test from the IOS device. 

  * **Start the  flutter_driver**.
  
The call to the **main()** of the [main_test_setup.dart](https://github.com/open-xchange/ox-coi/blob/develop/test_driver/setup/main_test_setup.dart) class installs the adb permissions on the Android device.An example of this can be understood as follows.  

For **Android emulator-554** the **'android.permission.RECORD_AUDIO'** is grant here: 

``` 

await Process.run(adbPath,[ '-s',emulator-5554, 'shell','pm','grant',appId, 'android.permission.RECORD_AUDIO',],);

```   

The same and more permission below, for IOS using [applesimutils](https://github.com/wix/AppleSimulatorUtils), but this will be run from the shell script:

  ```

applesimutils --byId {deviceId} --bundle {appId} --setPermissions "camera=YES, contacts=YES, calendar=YES, photos=YES, speech=YES, microphone=YES, medialibrary=YES, notifications=YES, faceid=YES, homekit=YES, location=always, reminders=unset, motion=YES"

```

* **Start the  flutter_driver**.  
The driver is started and connected as follows.  
```
FlutterDriver _driver;
driver = await FlutterDriver.connect();
driver.setSemantics(true, timeout: timeout);  
``` 
The last line is not necessary and depends on how long time you need the connected driver. It resets the native timeout with the given timeout before the flutter_driver install and start the  app. But anyway it is possible to reset timeout during flutter_driver is driving the test.


* **Create SerializableFinders to locate specific widgets**
* **The connected flutter_driver proceed the test**.

 

  


 