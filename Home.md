__Welcome to the DrivingSensorData wiki!__
_This wiki contains information on how to set up the developer environment, clone for source, and install the APK._

# Part 1: Setting up the Environment

## Download Android Studio and SDK Tools
Android Studio (Include Link)
Android SDK Tools (Include Link)
Android Emulator (Include Link)

 
# Part 2: Clone from source

## Clone from source
Download and set up google play services in Android Studio. You must edit build.graddle to add the dependency and be sure you update the version number each time Google Play services is updated. __Add Photo__

## Download as zip

# Part 3: Testing

## Test in Emulator
Download the latest Android x86 Image with Google API (Else won't work)

## Test in APK

### Create APK archive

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

