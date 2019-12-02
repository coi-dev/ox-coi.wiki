# General information

In this part we are presented UI tests for ox-coi app, they based on flutter_drive from Flutter. The flutter_driver library provides API to test flutter applications that run on real devices and emulators. 
If you don't have an idea flutter_drive, don't worry ! You can learn more about it [here](https://flutter.dev/docs/cookbook/testing/integration/introduction).
A big thank for your contribution and for reading. Feel free to make your suggestions.

# Where to find tests ?

All App testings are based on two packages and one file: ox-coi/test_driver, ox-coi/tools and keyMapping.
* [Test_driver](https://github.com/open-xchange/ox-coi/tree/develop/test_driver) contains **logs**, a **setup** folder, and **all integration tests**. The setup folder contains needed files for, before, during, and after, running the tests. A very important aspect of this project is that only test_files and other folders have to be found in test_driver, only then can shell script automatically consider that configuration. Other folders like setup can contain any type of file.

* [Tools](https://github.com/open-xchange/ox-coi/tree/develop/tools) contains other scripts, but only the shell scripts for single and complete integration tests are important to run the tests. This is the way to automate all single tests. The using IDE here is Android Studio and the programing language is Dart.

* [keyMapping.dart](https://github.com/open-xchange/ox-coi/blob/develop/lib/src/utils/keyMapping.dart) contains keys which the driver needs to find UI elements.

# How to run the test ?
The way to run the tests for ox-coi are the same for all operating systems, where the project is already configured.
To prepare operating systems to build and start ox-coi app let's see [here](https://github.com/open-xchange/ox-coi/wiki). Generally a very good guide line on how to run integration tests with flutter driver can be found on the [flutter official homepage](https://flutter.dev/docs/cookbook/testing/integration/introduction)   

* **Prerequisite**:
  * **install** Android Debug Bridge([adb](https://wiki.ubuntuusers.de/adb/)) only if you want to run test for Android Platform and [applesimutils](https://github.com/wix/AppleSimulatorUtils) just for IOS Platform: both will be used to grant permission on android emulator, or on iOS simulator respectively, before flutter_driver drives the tests. Adb is also included in Android SDK Platform-Tools, so it doesn't need to be installed anymore, if Android SDK is up to date. Contrary to adb applesimutils has to be additionally installed on IOS device.

* **Open terminal** and move to the tools directory in the project and run the needed tests. 

* **For Single and full test**: 

**Single test:**  
```/test.runSingleIntegrationTest.sh (android, ios) (Emulator / device id) (App id / bundle identifier)   (test_file.dart)```

**Full test:**     
```/test.runIntegrationTests.sh (android, ios) (Emulator / device id) (App id / bundle identifier)```

```
1. parameter:     Target [android, ios] specifies the Platform for the test.

2. parameter:     Emulator / device id [One of the devices listed when executing 'flutter devices'.   
                  Use one of the entries from the second column.]

3. parameter:     App id / bundle identifier

4. parameter:     Test which should get executed [All files in the test_driver folder are usable] 
```
**Example:**  
**To just lunch login_test.dart run:**  
```
/test.runSingleIntegrationTest.sh android emulator-5554 com.openxchange.oxcoi.dev login_test.dart 
 ``` 
**To lunch all tests in test_driver folder run:**    
``` 
/test.runIntegrationTests.sh android emulator-5554 com.openxchange.oxcoi.dev
```
This will run all integration tests one by one, which are in the /tools directory. A log file is also available in /test_driver/logs 
 
# How to write integration tests with flutter_driver ?
In all cases test writing and Running consists of 5 steps, but the first step to take is to import the [flutter_driver dependencies](https://github.com/open-xchange/ox-coi/blob/develop/pubspec.yaml) 
 
    1 - Create the instrumented app    
    2 - Install setup (like: Grant all permissions, define and connect driver, etc.)    
    3 - Create SerializableFinders to locate specific widgets
    4 - Test the scenario you want      
    5 - Disconnect the flutter_driver  

**1. Create the instrumented app** 

The [instrumented app](https://github.com/open-xchange/ox-coi/blob/develop/test_driver/setup/app.dart) has two principal tasks, which are: **To enable flutter driver extensions** and **run the app** where we want to test UI. Running the command  below from the root of the project 
  * will **build** the --target app.dart for the given device 
  * **installs** it on the emulator or simulator   
  * **starts** the app
  * and **run** the test_files.dart
```
flutter drive -d ${deviceId} --target=test_driver/setup/app.dart --driver=${test_file.dart} 
```

**2.  Install Setup**
  
**Grant all permissions** to get access to all devices you need to test: like microphone, calendar, camera, etc, while the flutter_driver has only access to the app and not to the device.                   
There is a **fundamental difference** between adb and applesimutils. While adb does **not require a restart** of the device when installing permissions on Android Emulator, the device **must be restarted** after installing Permission with appsimultil on the IOS Simulator. And when restarting the Device, flutter_driver loses connection to the app. Then once the test is launched and the permissions are installed, then flutter_driver can connect itself with the app, and has the task to check the UI elements and functionalities using [SerializableFinders](https://api.flutter.dev/flutter/flutter_driver/CommonFinders-class.html). This is the reason why IOS Simulator's permission  is granted in the shell script, each time before the installation of the app and start of the test. The app is uninstalled at the end of every test from the IOS device. 

// **Import dart input and output library.** 
```
import 'dart:io'; 
```

// **Import Flutter API.**
```
import 'package:flutter_driver/flutter_driver.dart';
import 'package:test/test.dart';
```
**// Set adb path.**

```
const String adbPath = 'adb';
```
// **Different permissions which are needed to be grant.**
```
const permissionAudio = 'android.permission.RECORD_AUDIO';
const permissionReadStorage = 'android.permission.READ_EXTERNAL_STORAGE';
```

// **Define the flutter_driver.**
```
  FlutterDriver _drivers;
```

// **Grant all permissions we need to use and connect the driver to the installed app.**
``` 
     setUpAll(() async {
      await grantPermission(adbPath, permissionAudio);
      await grantPermission(adbPath, permissionReadStorage);
    
// Connect to The Flutter driver before running any test.
      this._drivers = await FlutterDriver.connect();
      this._drivers.setSemantics(true, timeout: timeout);
    });
```

// **This will close connection to the driver after tests are completed.** 
```
    tearDownAll(() async {
      if (this._drivers != null) {
        this._drivers.close();
      }
    });
```
The complete code could be seen in the [main_test_setup.dart](https://github.com/open-xchange/ox-coi/blob/develop/test_driver/setup/main_test_setup.dart)

Specially for IOS the permissions below will be granted in the shell script using [applesimutils](https://github.com/wix/AppleSimulatorUtils).

```
applesimutils --byId {deviceId} --bundle {appId} --setPermissions "camera=YES, contacts=YES, calendar=YES, photos=YES, speech=YES, microphone=YES, medialibrary=YES, notifications=YES, faceid=YES, homekit=YES, location=always, reminders=unset, motion=YES"
```

**3. Create SerializableFinders to locate specific widgets.**  
 
Flutter_driver uses SerializableFinders to get access to widget.
Using key to find widgets is one of the best ways to test particular widget from the UI, but the key has to be define before in the widget. Defining key which looks as follows. 

```  
key: Key(keyUserSettingsUserSettingsUsernameLabel)
key: Key(testUserNameUserProfile)
 ```   
The use looks like:

```
SerializableFinder userSettingsUsernameLabelFinder = find.byValueKey(keyUserSettingsUserSettingsUsernameLabel);
SerializableFinder userProfileUserNameTextFinder = find.text(testUserNameUserProfile);
```

**4. Test the scenario you want.** 

It is important to note that more than one test can be written in one test file.
But every test, which is going to be done has to be written in the following template:
```
  
test('Test create profile integration tests.', () async {
        // writ your test here.
});
 
```
 In case of multiple tests in one file, the template below must be used:

```
  group('Group more than one test together.', () {

test('Test1.', () async {
        // writ your test here.
});

test('Test2.', () async {
        // writ your test here.
});

test('Test3.', () async {
        // writ your test here.
});
 
...
});

```  
```
      test('Test create profile integration tests.', () async {
      await getAuthentication(
        setup.driver,
        signInFinder,
        coiDebugProviderFinder,
        providerEmailFinder,
        realEmail,
        providerPasswordFinder,
        realPassword,
      );
      await catchScreenshot(setup.driver, 'screenshots/signInDone.png');
      await setup.driver.waitFor(chatWelcomeFinder);
      await setup.driver.tap(profileFinder);
      await setup.driver.waitFor(userProfileEmailTextFinder);
      await setup.driver.waitFor(userProfileStatusTextFinder);
      print("Check E-Mail and status ok.");
      print('\nGet Profile');
      await setup.driver.tap(userProfileEditRaisedButtonFinder);
      Invoker.current.heartbeat();
      print('\nGet user Edit user settings to edit username.');

      await setup.driver.tap(userSettingsUsernameLabelFinder);

      await setup.driver.enterText(testUserNameUserProfile);
      print('\nGet Profile after changes saved and check changes.');
      await setup.driver.tap(userSettingsCheckIconButtonFinder);
      await setup.driver.waitFor(userProfileUserNameTextFinder);
      await setup.driver.waitFor(userProfileEmailTextFinder);
      await setup.driver.waitFor(userProfileStatusTextFinder);
      print("\nUser name, status, email after edited profile is ok.");
      Invoker.current.heartbeat();
      await catchScreenshot(setup.driver, 'screenshots/UserChangeProfile.png');
      await navigateTo(setup.driver, chat);
    });
``` 





  


 