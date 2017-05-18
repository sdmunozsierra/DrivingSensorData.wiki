__Welcome to the DrivingSensorData wiki!__
_This wiki contains information on how to set up the developer environment, clone from source, and install the APK._

# Set up application from source
This is for developers that would like to get in depth about how the application works from the inside out or who want to add/remove/modify features. Users might want to download the unsigned _(for now)_. APK instead [Link to APK]

## Part 1: Setting up the Environment
Before starting make sure you have Android Studio, and SDK Tools installed. Also you will need an emulator or an Android device with version 6.0 (Marshmallow) installed. Android Studio comes with an emulator pre-installed. 

### Download Android Studio, SDK Tools, and Emulator

You will need four (4) things:
1. Download and Install [Android Studio](https://developer.android.com/studio/index.html)
2. Install Android SDK Tools (You can get the Android Studio and SDK tools bundle from the link above)
3. Android Emulator (from Android Studio or third party) or Android Device (6.0 and up)
4. Git for your OS:
     * Windows [here](https://git-scm.com/download/win)
     * Arch Linux via pacman: `sudo pacman -Sy git`

## Part 2: Clone from source
In this part we will create a new project in Android Studio that you can compile and test in your own device or emulator.

### Set new Project at Android Studio 

1. Open Android Studio
2. Go to File > New > Project from Version control
* If you are using Windows OS you need to download [git](https://git-for-windows.github.io/)
3. 

Download and set up google play services in Android Studio. You must edit build.graddle to add the dependency and be sure you update the version number each time Google Play services is updated. __Add Photo__


## Create APK from Android Studio
We will now build our own signed or unsigned version of the source code.

1. In Android Studio go to __finish this part__


# Download APK
If you would like to quickly the application in your device with Android Marshmallow (6.0) and up you can grab the  _unsigned_ .APK from [here](Download link).

Use either ADB, and SD card or download direclty to the phone to install. 

# Part 3: Testing

## Test in Emulator
Download the latest Android x86 Image with Google API (Else won't work)

## Test in APK

### Download to phone

### Enable Developer Tools

### Enable Unknown Sources

# Part 4: Bugs and Forks

# Features

## Dependencies and Permissions
* Google Play Services
* Write External Storage (File Management)
* Access Fine Location (GPS Location)

## Working Features:
* Use GPS location services (Latitude, Longitude, Altitude)
* Use Accelerometer (X, Y, and Z axis)
* Interval readings (Times per second)
* Read readings
* Delete readings

## Missing Features:
* Add send through email

### NOTES:
Location is developed using Google Play Services. This is because the Android.Location services are not longer maintained and the documentation recommend to switch to Google Play Services.

