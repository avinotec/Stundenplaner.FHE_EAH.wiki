Android Studio can be downloaded [hier](https://developer.android.com/studio/) for free. We always work on the latest version auf Android Studio as far as it causes no problems. When a new update is available, we update. After this Android Studio often suggest updating further components like Android Emulator or some Build tools. Those updates should be installed as well.

### Android SDK
It is recommended to always test the app on a device with target/highest SDK level and minimum SDK. The levels can be found in the [build.gradle](https://github.com/avinotec/Stundenplaner.FHE_EAH/blob/master/app/fhemobile/build.gradle) under `targetSdk` and `minSdk`. Currently, this is level 33 and level 21. Both sdks need to be installed which can be done via enabling them under File>Settings>Appearance & Behavior>System Settings>Android SDK. <br>
<img src=https://github.com/avinotec/Stundenplaner.FHE_EAH/assets/87642253/19893c15-cbc9-411a-a197-9c19b4c673e1 width="500"> 
<img src=https://github.com/avinotec/Stundenplaner.FHE_EAH/assets/87642253/340f13ab-be8f-49c6-8fb9-85e1feb34067 width="400">


Furthermore, you need to install some SDK Tools the same way. The currently used version of the build tools can be found in the [build.gradle](https://github.com/avinotec/Stundenplaner.FHE_EAH/blob/master/app/fhemobile/build.gradle) under `buildToolsVersion`. <br>
<img src=https://github.com/avinotec/Stundenplaner.FHE_EAH/assets/87642253/93a62643-d476-44fa-83f6-71ba2bbb77eb width="500">

### Android Emulator
To test the app in the target and minimal sdk level, create new devices with those levels (unless you have an android phone with those sdks ready to debug on) in the Device Manager (found at the top right corner of Android Studio). <br>
<img src=https://github.com/avinotec/Stundenplaner.FHE_EAH/assets/87642253/862181d9-6d13-40ee-95fb-442b73fae5b7 width="400">

### Project Structure
The Project Structure should look like this: <br>
<img src=https://github.com/avinotec/Stundenplaner.FHE_EAH/assets/87642253/c202209d-c839-4ba1-ab11-a0f9fe65c0a7 height="300">
<img src=https://github.com/avinotec/Stundenplaner.FHE_EAH/assets/87642253/36ed8dc4-33ff-4c69-adc7-46138ee84e12 height="300">

We have to build variants: release and debug <br>
<img src=https://github.com/avinotec/Stundenplaner.FHE_EAH/assets/87642253/43df2ac4-f42b-4fc3-a635-79f82962cfe1 width="400">


### Git Token
To be able to push your commits to the repository, you need to log in with your GitHub account. To do so you go to Setting > Version Control > Github and press the little plus icon. Choose "Log In with Token". <br>
<img src=https://github.com/avinotec/Stundenplaner.FHE_EAH/assets/87642253/2b0df319-a2a5-472a-95de-065463b33230 height="300">

To get your personal GitHub token, you need to follow [this instruction](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-fine-grained-personal-access-token). It tells you to go to your Settings at github.com and to Developer Settings at the very bottom where you can create a new token (classic) under Personal Access Token.

