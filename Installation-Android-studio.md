Is tutorial, I explain how to install Android Studio and which packages Android Studio needs and what mistakes have occurred to me. Finally, I show how to display the first program "Hello World" on an emulator.
A link for other pages is marked [like this](https://github.com/christianpfitzner/ohm_coffee/wiki/Installation-Android-studio).

### Installations
First of all, you have to install the [Android Studio](https://developer.android.com/studio/). Java is also needed and should be downloaded as well ([Java](https://www.oracle.com/technetwork/java/javase/downloads/index.html)). Here you have to choose the right download for your operating system.

#### Java 
Check if the path for Java is deposited in the operating system. For this go to <p>
_Start > Control Panel > System > Advanced System Settings > Environment Variables System Variables > Path_
<p>If the path don't exist update it with the path of the Java folder, for example (C:\Program Files\Java\jdk1.8.0_191).

#### Android Studio (AndSt)
While downloading Android Studio, all instructions should be followed. If the download was successful, the studio can be opened with a double-click. The first step is to verify if all of the SDK folders are present. Click configure at the bottom of the screens and go to SDK here should all be hacking set. If this is not the case, the rest should be downloaded.<p>
![](https://user-images.githubusercontent.com/44081288/47779361-38a36580-dcf9-11e8-9956-e9ee64b9f4e8.JPG)

Go back to _Welcome to Android Studio_ window, click _Start a new Android Studio project_ to create a new project. In the _Create New Project_ window, enter the following values:<p>
**Application Name**: "My First App"<p>
**Company Domain**: "example.com"<p>
Leave the other options as they are. Click **Next**. In the _Target Android Devices_ screen, keep the default values and click Next. In the _Add an Activity to Mobile_ screen, select Empty Activity and click **Next**. In the _Configure Activity_ screen, keep the default values and click **Finish**.
It should look something like this.
![](https://user-images.githubusercontent.com/44081288/47779562-a2bc0a80-dcf9-11e8-9d35-d2bad4b0003c.JPG)
#### Erros
Should an error occur that is approximately like this __gradle project sync failed. Basic functionality__ then the SDK works not good. For this go in AndSt to <p>_File > Settings > Appearance & Behavior > System Settings > Android SDK_ <p>and download everything from **SDK Platforms** and **SDK Tools**. That can take a few hours.

![image](https://user-images.githubusercontent.com/44081288/47433098-faa9bd00-d79f-11e8-8937-28147b8ea1a9.JPG)