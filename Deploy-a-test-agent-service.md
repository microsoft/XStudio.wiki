> If you are a Microsoft FTE and want to onboard to the internal Hydra Lab testing service, please visit [our SharePoint site](https://microsoftapc.sharepoint.com/teams/MMXDocument/SitePages/Hydra-Lab-test-automation-service-onboarding-guideline.aspx) to learn more about the internal service instance.

**We are deprecating this wiki and revamp it in [Test-agent-setup](https://github.com/microsoft/HydraLab/wiki/Test-agent-setup)**

## Set Up Your PC Environment 
### For Android Agent

You can try the **installer-Android.ps1** script to set up a new Windows agent for Android if the PC is brand new or its environment is clean enough. 
[Hydra_Agent_Installer_Windows.zip](https://github.com/microsoft/HydraLab/releases/latest/download/Hydra_Agent_Installer_Windows.zip). We are leveraging the [winsw](https://github.com/winsw/winsw) to wrap and manage the Spring Boot agent Jar application as a Windows service.


### For iOS-Windows agent, the following 2 tools need to be installed
1. Install iTunes on Microsoft store (The iOS devices need to connected to iTunes and set as a trusted device). 
2. Install tidevice: pip3 install -U "tidevice[openssl]"
3. We also provide a script named as **installer-iOS.ps1** for iOS-Windows agent. [installer.zip](https://github.com/microsoft/HydraLab/releases/latest/download/Hydra_Agent_Installer_Windows.zip)


### iOS-Mac agent
1. Install: You can run the installer.sh script in this zip [Hydra_Agent_Installer_Mac.zip](https://github.com/microsoft/HydraLab/releases/latest/download/Hydra_Agent_Installer_Mac.zip)
to setup the environment.
2. Restart: Install: You can run the restartAgent.sh script in zip of first step.

### You can also set up manually.


#### 1. Install dev kits:

The following are fundamental:
1. Install [JDK/JRE](https://www.oracle.com/kr/java/technologies/javase-downloads.html) (at least JDK 11)
2. Install [Android SDK](https://developer.android.com/studio)
3. Install FFmpeg: Download [ffmpeg-release-essentials.7z](https://www.gyan.dev/ffmpeg/builds/), unzip and add bin folder into PATH
4. Install the command line tool by ```xcode-select --install```

The following are required for the Appium test runner:
1. Install [Node.js](https://nodejs.org/en/download/)
2. Install Appium execute `npm install -g appium`
3. Install [WinAppdriver 1.2.1](https://github.com/microsoft/WinAppDriver/releases)

And the below is for smart test runner:
Required for smart test: Install Python 3.7+ [link](https://www.python.org/downloads/release/python-3810/)

#### 2. Config Environment Variables - **System variables**

Below is a table of configuration samples:
|Type| Variable Name| Value |
|--|--|--|
| Java | JAVA_HOME |C:\Program Files\Java\jdk-11.0.14|
| Java | Path |%JAVA_HOME%\bin|
| Python | Path | C:\Python38\|
| Python | Path | C:\Python38\Scripts\|
| FFmpeg | Path| C:\Program Files\ffmpeg-4.4.1-essentials_build\bin |
| Android | ANDROID_HOME | C:\Users\demo\AppData\Local\Android\Sdk |
| Android | ANDROID_PLATFORM_TOOLS | C:\Users\demo\AppData\Local\Android\Sdk\platform-tools |
| Android | Path | %ANDROID_HOME%\platform-tools |
| Node | NODE_PATH | C:\Users\demo\AppData\Roaming\npm\node_modules |
| Node | Path | C:\Users\demo\AppData\Roaming\npm;C:\Program Files\nodejs |
| Appium | APPIUM_BINARY_PATH | C:\Users\demo\AppData\Roaming\npm\node_modules\appium\build\lib\main.js |


## Setup Hydra Lab Agent on Windows(X86/X64)
1. Register an agent in **Hydra Lab Center** WebSite. (Please contact hydra_lab_support@microsoft.com if you are Microsoft FTE and want to use the MS internal network)

![image](https://user-images.githubusercontent.com/26757995/174573510-205ba43a-bacd-4f33-91bb-db8019c90eb8.png)

2. Create a new **folder** in you PC.
3. Download the latest [agent.jar](https://github.com/microsoft/HydraLab/releases/latest/download/agent.jar) or build the agent project as **agent.jar**. Then, copy the file to the **folder**. To build the agent, run the following command in the project root dir:
```bash
gradlew :agent:bootJar
```
4. Unzip [Hydra_Agent_Installer_Windows.zip](https://github.com/microsoft/HydraLab/releases/latest/download/Hydra_Agent_Installer_Windows.zip) to the **folder**, the folder shows like this picture.

![image](https://user-images.githubusercontent.com/26757995/212006511-73307f3d-deb4-4bab-8c34-314b378ae9b8.png)

5. Download application.yml from portal (a sample configuration is available here: [sample YAML config](https://github.com/microsoft/HydraLab/blob/main/agent/application-sample.yml))

![image](https://user-images.githubusercontent.com/26757995/220030872-4912770a-119e-4a20-830d-27ec7e8b05fa.png)

   - app.registry.server
     - The hostname + port of the center server. For instance, if it's running on a machine with the hostname of testagent.hydralab.com and servicing on port 9886, then this value should be "testagent.hydralab.com:9886".
   - app.registry.id
   - app.registry.secret
   - app.registry.name
   - app.registry.agent-type (An int value to indicate the type of test devices for Testing)
     -  Value 1 represents WINDOWS PC + n * ANDROID devices -> For Android test agent.
     -  Value 2 represents WINDOWS PC + 1 * ANDROID device, support running Appium Test case on Windows  -> For Windows-Android cross-platform agent.
     -  Value 3 represents WINDOWS/MAC PC + n * iOS devices -> For iOS test agent.
   - management.metrics.export.prometheus.pushgateway.enabled (Optional; If true, will send metrics to our stability monitor. When an exception happens, we will receive emails.)


## Start/Stop Hydra Lab Agent
### 1. Android or iOS agent
1. Setup log file location: modify **AgentService.xml** and replace {LOG_FILE_LOCATION}

2. Install it as a Windows Service: open cmd/powershell (admin), execute command : **.\AgentService.exe install**

![image](https://user-images.githubusercontent.com/26757995/212007378-db1c602f-1e26-4827-9e9e-d84284a064dc.png)

3. Open Windows Services and find a service named **Hydra Lab Agent Service**.

![image](https://user-images.githubusercontent.com/26757995/174572881-223cbf12-bd52-4e6e-9090-47c6927c29f2.png)

4. You can start/stop the service.

![image](https://user-images.githubusercontent.com/26757995/174573003-e9d7c81d-3ae2-4da7-a5f5-aa5ccb3280ec.png)

5. If it starts successfully, the agent will show up in HydraLab center portal. BTW, only the agent connected with devices will be displayed on the page.

![image](https://user-images.githubusercontent.com/26757995/174573180-272422c9-1323-451e-96c0-5a3136daf0ce.png)

### 2. Cross-platform agent (Windows + Android)

#### PS. The WinAppDriver can't work normally if started by Windows Service.[Issue link](https://github.com/microsoft/WinAppDriver/issues/1772)
1. Update **restartAgent.bat**: comment line18,31 and uncomment line 20,29.

![image](https://user-images.githubusercontent.com/26757995/212009038-caa75de8-7465-49e6-a1d6-7e8ac28bcf90.png)

2. Start agent directly: open cmd/powershell (admin); cd to the install folder; execute **restartAgent.bat** script

If you want to keep your Windows test agent awake without locking itself over time, so as to run UI tests for Windows apps, consider leveraging the [PowerToy toolset - awake feature](https://github.com/microsoft/PowerToys/releases) | [Awake Utility](https://learn.microsoft.com/en-us/windows/powertoys/awake) to keep the Windows device active.

## Test Device Onboarding

### Android Phone

To ensure your Android Test Phone can be stably connected to the agent/center service, please follow the below 2 steps as onboarding guides:
1. [Turn on the Android Debug mode](https://developer.android.com/studio/debug/dev-options#enable) on your phone and connect the phone to the PC with cable or [ADB wireless mode](https://developer.android.com/studio/command-line/adb#connect-to-a-device-over-wi-fi) ([Another guideline for wireless setup](https://medium.com/android-news/wireless-debugging-through-adb-in-android-using-wifi-965f7edd163a)).
2. [Set the phone lock mode as 'None'](https://blog.esper.io/how-to-disable-the-lock-screen-on-android/) in the Phone lock screen setting page: Settings > Security > Screen Lock, and if prompted, enter your current lock screen code > None > Delete.



After a successful test run, you will find that a new app is installed on the phone called "HydraLab Client", which chiefly helps record test run videos on the phone. For some phones with customized rom (e.g.: Xiaomi), you may need to manually allow the HydarLab Client app display over other apps:

![image](https://user-images.githubusercontent.com/30514480/215718578-cd62d10a-09fb-49bc-b704-375f61580867.png)

You can also add the app to the battery save mode whitelist to secure the recording service running consistently. We have pragmatically enabled it with [this relevant code](https://github.com/microsoft/HydraLab/blob/aa540c527838028cdc333436abf341f3ae87e4d5/android_client/app/src/main/AndroidManifest.xml#L12) and [this](https://github.com/microsoft/HydraLab/blob/aa540c527838028cdc333436abf341f3ae87e4d5/android_client/app/src/main/java/com/microsoft/hydralab/android/client/MainActivity.java#L198), but on some phones with customized rom you may need to configure it manually in the Setting, e.g.: Settings > Battery > Battery Optimization.



### iPhone

After connecting the iPhone and PC with a USB wire, you need to [Choose "trust the computer"](https://support.apple.com/en-us/HT202778#:~:text=Change%20your%20settings%20for%20trusted%20computers&text=Go%20to%20Settings%20%3E%20General%20%3E%20Transfer,whether%20you%20trust%20that%20computer.) on the phone. And then you need to install the [WebDriverAgent(WDA)](https://github.com/facebookarchive/WebDriverAgent) on the phone, which is the same one used in [Appium iOS testing](https://github.com/appium/ruby_lib/blob/2adbb0e03e55f57f0c4001d1577d1577dfd63ae2/docs/ios_xcuitest.md#xcuitest). We offer internal support for this integration within Microsoft. Please contact Nathan or Millard to get the internal integration wiki.

## Performance Testing

### For battery testing on Windows, the following 2 prerequisites are required

1. Requires a Windows device with a battery, such as a laptop.
2. Need to disable UAC popup manually since the elevated privileges is required which would blocking the performance testing.  
![image](https://user-images.githubusercontent.com/10386842/223952789-054687a9-4432-4547-acf2-7f77dad67bf8.png)
