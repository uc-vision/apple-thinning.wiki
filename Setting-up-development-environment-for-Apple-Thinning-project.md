## Objective of this document

Following this document, you will be able to setup Godot game engine, export Android build, and conduct USB debugging on the project: [uc-vision/apple-thinning: Apple thinning simulation VR game built with Godot engine (github.com)](https://github.com/uc-vision/apple-thinning). 

Clone the repo to your machine by running the command:

```bash
git clone https://github.com/uc-vision/apple-thinning.git
```

There are official documentations for this process. This documentation follows the step of official documentation with my extra information such as version of Godot used in apple thinning project.

- [Developing for Oculus Quest](https://docs.godotengine.org/en/stable/tutorials/vr/oculus_mobile/developing_for_oculus_quest.html)
- [Exporting for Android](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html#doc-exporting-for-android)

---

## Step 1. Download Godot game engine

The apple thinning project was first build on Godot v3.4.3 stable version from [Index of /godotengine/3.4.3/ (downloads.tuxfamily.org)](https://downloads.tuxfamily.org/godotengine/3.4.3/)

Download the zipped folder, unzip it and move it your application folder (e.g., Program Files on Windows). I recommend you to create a shortcut to the executable file on a Desktop or Taskbar. 

## Step 2. Install OpenJDK 11

Download and install OpenJDK 11 [Latest Releases | Adoptium](https://adoptium.net/temurin/releases/?version=11) as stated in the official documentation [Exporting for Android — Godot Engine (latest) documentation in English](https://docs.godotengine.org/en/latest/tutorials/export/exporting_for_android.html). 

On the download page, you can select operation system and architecture. I recommend downloading installer (e.g., `.msi`, `pkg`) rather than zip file. Installer will automatically create the PATH in your system to JDK. 

Once installation is done, make sure OpenJDK 11 is set as default Java on your system by typing the following command on your OS CLI. As my example of downloading to Windows machine, it should show something like this.

```bash
C:\Users\user>java --version
openjdk 11.0.16.1 2022-08-12
OpenJDK Runtime Environment Temurin-11.0.16.1+1 (build 11.0.16.1+1)
OpenJDK 64-Bit Server VM Temurin-11.0.16.1+1 (build 11.0.16.1+1, mixed mode)
```

## Step 3. Download the Android SDK

There are either two ways to install Android SDK stated on [Exporting for Android — Godot Engine (latest) documentation in English](https://docs.godotengine.org/en/latest/tutorials/export/exporting_for_android.html).

1. Install Android Studio and use the SDK manager (GUI) to install the necessary tools (Recommended)
2. Install command line tools and run `sdkmanager` command to install and setup Android SDK

After experiencing three times of setup process, I find the first way is straightforward than the second one. 

Important note for Linux user on the documentation:

> If you are using Linux, **do not use an Android SDK provided by your distribution's repositories as it will often be outdated**.

#### Step 3 Option 1. Using Android Studio

Install [Android Studio version 4.1 or later](https://developer.android.com/studio/) on your machine. Once installed, open the Android Studio. Find a menu called "SDK Manager" somewhere in the starting menu. Android Studio Dolphin 2021.3.1 as an example, click on **More Actions** > **SDK Manager**. It opens Settings window and you should be already on the "Android SDK" section.

To export Godot project for Android, the following SDK with the right version needs to be installed:

- [Required package](https://developer.android.com/studio/intro/update#recommended) (It should be already installed unless you uninstall it)
- Android SDK Platform-Tools version 30.0.5 or later
- Android SDK Build-Tools version 30.0.3
- Android SDK Platform 31
- Android SDK Command-line Tools (latest)
- CMake version 3.10.2.4988404
- NDK version r23c (23.2.8568313)

The instructions for using the SDK manager is [Update your tools with the SDK Manager](https://developer.android.com/studio/intro/update#sdk-manager). Tick the checkbox of the tools to install, confirm installation, and finish setup. 

#### Step 3 Option 2. Using command line tools

Install the command line tools 

Run the following command. The required SDK versions might have changed but this is what was stated on 20th of September 2022. 

```bash
sdkmanager --sdk_root=<android_sdk_path> "platform-tools" "build-tools;30.0.3" "platforms;android-31" "cmdline-tools;latest" "cmake;3.10.2.4988404" "ndk;21.4.7075529"
```

## Step 4. Create a debug.keystore

Since the apple thinning game is a non-release APK, you need to setup a debug keystore file on your machine to sideload it to the machine. Skipping this step, Quest does not allow you to install the game. 

Before generating a new debug.keystore file, you want to check if you already have one. For Linux or macOS, the file should be in `~/.android` or `C:\Users\<user>\.android\` on Windows. `.android` is a hidden file. Use `ctrl + shift + .` in Linux or macOS to show hidden files. On Windows, go to the View setting of your file explorer and tick "Hidden Items".

If no debug.keystore is present, navigate to your user root directory and run the following command. The command is from JDK so make sure you have OpenJDK 11 installed on your machine as shown in the Step 1.

```bash
keytool -keyalg RSA -genkeypair -alias androiddebugkey -keypass android -keystore debug.keystore -storepass android -dname "CN=Android Debug,O=Android,C=US" -validity 9999 -deststoretype pkcs12
```

After the successful run, you will find `debug.keystore` in the current directory. Move this file to `.android` folder. 

## Step 5. Complete editor settings in Godot

Launch your Godot engine. Assuming you already know how to open the Apple Thinning project on your Godot, open the **Editor** > **Editor Settings** > **Export** > **Android**. On this section, you need to specify paths to your Android SDK and Debug Keystore file you prepared in the Step 3 and Step 4, respectively. 

To find Android SDK path, open your Android Studio and navigate to SDK manager in the starting menu. You will see "Android SDK Location: `<path-to-your-sdk>`". The path should be something like `C:\Users\<user>\AppData\Local\Android\Sdk` for Windows. Copy and paste it into the Godot editor settings input. 

If you followed the Step 4 instruction, the path to your debug.keystore should be something like `C:/Users/<user>/.android/debug.keystore` on Windows. 

Some Godot editor might ask you to set path to `Adb` and `Jarsigner`. I found my `Adb` file under `C:/Users/<user>/AppData/Local/Android/Sdk/platform-tools/adb.exe`. The `Jarsigner` was under `C:/Program Files/Eclipse Adoptium/jdk-8.0.322.6`

Leave the rest of the setting as is and close the editor settings.

## Step 6. Setup export template in Godot

#### Download and install Android export template

On the Godot engine, navigate to the top left menu **Project** > **Export**. The Presets section should be empty so click on "Add..." on the top of the Export window. Select **Android**. You will find an red error text at the bottom of the window saying "No export template found at the expected path:". To resolve this, click on "Manage Export Templates" to open "Export Template Manager". Leave the configuration as default and click "Download and Install" button. Once the installation is finished, close the export template manager. 

#### Specifying APK export path

Reopen the Export setting and keep setting up for Android export. Enable "Runnable" and specify the "Export Path" to be `build/.apk`. You need to create a `build` folder under `res://` folder. 

:warning: Important:  Committing a APK (Android export) file in the `apple-thinning` git repo will create an over 100MB commit. Due to the GitHub push size limit, you will not be able to push commits unless you delete the commit. To avoid this, make sure to create a `build` file which is already in added to the project `.gitignore` file. 

As long as you only install the app on Quest straight away using USB (detailed instructions in the later section), you don't actually create APK file in the export path. The case where APK file will be created is when you hit "Export Project" button on the bottom of Export window. 

#### Setup for VR

Assuming you are still opening the Export window of the Godot editor, navigate to **Options** > **Xr Features**. For **Xr Mode**, select `OpenXR`. For **Hand Tracking**, select `Optional`. 

## Step 7. Exporting to Quest

Without any setup, Quest only accepts verified app sold on Quest app store. To setup your Quest to be a developer mode, you need to enable developer mode. Follow the setup process stated [Device Setup from Oculus for Developers](https://developer.oculus.com/documentation/native/android/mobile-device-setup/). 

Once you create a new organization and have your Oculus Developer account verified, enable the developer mode on your headset. Connect your Quest to your machine using USB-C cable. Wear the headset to allow USB debugging. 

If the headset is mounted properly to your machine, you should now be able to see an Android icon on the right top of your Godot editor. Click on the Android icon and it will install and run the Apple Thinning game. 

Congratulations! If you made it up to this part, you should be having the Apple Thinning game running on your Quest. 

---

## Trouble shooting

#### Signing key error when USB debugging

A game installed on a device must have consistent debug.keystore file. Which means once you install the Apple Thinning game to a Quest from a machine with a signing key (debug.keystore), Quest will throw an error when you try to install Apple Thinning game from a machine with a different signing key. 

Making Quest forget about a previous signing key, simply go to **App** page on Oculus home on your Quest. In the Window, you will find a dropdown menu on the top saying "All (4)", with the number of app you have installed. Open the dropdown and select **Unknown Sources**. You will find the Apple Thinning game there. Uninstall the game to install the Apple Thinning game using another debug.keystore you would like to use. 

If you want to use multiple machines to test on a single Quest, migrate your debug.keystore from your other machine so that you have consistent signing key for one Quest. 