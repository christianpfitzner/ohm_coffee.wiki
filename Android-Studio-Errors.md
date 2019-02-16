This chapter describes instructions for resolving errors. Also shown is how not available configurations are set. Links can point to other websites that explain the solution.

### Put Images to Android Studio
If you want to add some own images to your project, the folder **drawable-xxhdpi** should present. If this is not the case, got to this Website ([stackoverflow drawable folder](https://stackoverflow.com/questions/29294287/android-studio-drawable-folder-how-to-put-images-for-multiple-dpi))  and follow the introductions.

### Java class displays errors
When creating a new page or a new Java class, it can happen that an error occurs during compilation. It should be checked if the class is stored in the AndroidMainfest.xml.

If this is not the case, it must be entered as follows.
`<activity android:name=".ClassName"></activity>`

### App can not be downloaded to the phone
If you want to download a specially developed app on an Android phone you must follow the following steps.
In the settings, you have to search `build number` and then press it seven times. Then you're a developer and can download apps to your phone. If you want to download the app from the Android Studio, the option `USB debugging` must be enabled on the connection
