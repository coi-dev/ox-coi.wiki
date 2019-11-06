This page describes how to set up a development environment for testing the OX COI Messenger app in a local Android emulator.

# Prerequisites

The prerequisites section so far only describes Debian Linux. You are welcome to add descriptions for other operating systems.

The main prerequisites are:

* Git to access the source code,
* A C development toolchain to compile some native dependencies,
* A Rust development toolchain to compile DeltaChat Core,
* Android Studio with Flutter support to compile the app,
* A hypervisor to accelerate the emulation of Android devices.

## Debian Linux

This setup assumes Debian 10. Other versions and other Debian-based distributions should work pretty much the same. Other Linux distributions might need to use a different package manager and maybe slightly different package names.

Git, the C tool-chain and the KVM hypervisor can be installed from the main package repository. Also, `curl` is needed to install the Rust tool-chain.

```shell
sudo apt install git build-essential libvirt-daemon curl
```

### Rust

At the time of writing, the Rust tool-chain requires the nightly build and cross-compilation, so it cannot be installed from the package repository yet (even from sid). Instead, install `rustup` by following the instructions on <https://rustup.rs/>. When prompted, customize the installation and select the nightly toolchain. Letting `rustup` modify the `PATH` variable is not likely to work, since it modifies `$HOME/.profile`, which is not (supposed to be) used by terminal emulators in graphical environments. Instead, add the `$HOME/.cargo/bin` directory to your `PATH` manually by adding the following line to the end of your `$HOME/.bashrc`:

```shell
source "$HOME/.cargo/env"
```

### Android Studio

It might actually be possible to build and run the app entirely from the command line and/or using packages from Debian repositories. Any experience reports or documentation are welcome. But for now, the full Android Studio from Google is going to be used here.

Download Android Studio from <https://developer.android.com/studio> and unpack it somewhere you'll be able to find later. Start Android Studio from the unpacked directory with

```shell
android-studio/bin/studio.sh
```

#### Android SDK

On first run, the _Android Studio Setup Wizard_ will start automatically and offer to download an SDK and other components. The rest of the documentation will assume a standard install, but the only important option is the path of the SDK Folder, which is displayed on the _Verify Setttins_ page. It defaults to `$HOME/Android/Sdk` and will be referred to as **`$SDK`** from now on.

The last page of the _Setup Wizard_ contains a link to installation instructions for the hypervisor for your platform. Since KVM was installed as the very first step above, it should already work. To verify this, use the following command:

```shell
$SDK/emulator/emulator -accel-check
```

The expected output is:

```
accel:
0
KVM (version 12) is installed and usable.
accel
```

After the _Setup Wizard_ is finished, the _Welcome to Android Studio_ window is displayed. Further configuration will be done via the _Configure_ menu in the bottom right. If you already opened a project, the same entries are available in the _Tools_ menu instead.

#### Native Development Kit (NDK)

Launch the SDK Manger by selecting _Configure_/_Tools_ &rarr; _SDK Manager_. In the tab _SDK Tools_, select _NDK (Side by side)_ and install it. After the download is finished, the log window should contain a line like

```
Installing NDK (Side by side) 20.1.5948944 in /home/…/Android/Sdk/ndk/20.1.5948944
```

This installation directory, and its subdirectory `toolchains/llvm/prebuilt/linux-x86_64/bin` need to be added to your `PATH`, e.g. by adding something like the following line to `$HOME/.bashrc`:

```shell
export PATH="$PATH:$HOME/Android/Sdk/ndk/20.1.5948944"
export PATH="$PATH:$HOME/Android/Sdk/ndk/20.1.5948944/toolchains/llvm/prebuilt/linux-x86_64/bin"
```

The actual value of `linux-x86_64` might vary, depending on your operating system and CPU.

#### Android Virtual Device (AVD)

Use the _Android Virtual Device Manager_ to create an Android virtual device by selecting _Configure_/_Tools_ &rarr; _AVD Manager_ &rarr; _Create Virtual Device…_ On the first two pages, you can select any device and image, but latest versions are recommended. The system image probably needs to be downloaded first. After finishing the creation, the virtual device can be launched from the _Your VirtualDevices_ page by clicking on the green _Play_ button.

### Flutter

Install Flutter by following instructions on <https://flutter.dev/docs/get-started/install>. To get a perfect score in the output of the `flutter doctor` command, follow these steps after unpacking the SDK and adding it to your `PATH`:

```shell
flutter config --no-analytics
flutter doctor --android-licenses
```

Install Flutter support in Android Studio by selecting _Configure_/_Tools_ &rarr; _Plugins_ &rarr; _Flutter_ &rarr; _Install_. This should also install Dart support. Restart the IDE afterwards.

Now launch the created Android device from the _AVD Manager_ and run

```shell
flutter doctor
```

It should not find any issues.