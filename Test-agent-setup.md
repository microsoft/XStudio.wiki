> If you are a Microsoft FTE and want to onboard to the internal Hydra Lab testing service, please visit [our SharePoint site](https://microsoftapc.sharepoint.com/teams/MMXDocument/SitePages/Hydra-Lab-test-automation-service-onboarding-guideline.aspx) to learn more about the internal Hydra Lab service instance.

If you don't know what is a test agent, visit [Glossary](./Glossary) to learn common concepts in the Hydra Lab project.

# Agent machine environment setup guideline

Depending on your auto-testing demands and device status, there are several types of Hydra Lab test agent you can set up, so please choose the right agent setup instructions according to your requirements:

| Test Agent Machine OS  | Test Framework Support  | Instruction  |
|--|--|--|
| Windows(X86/X64) | Android Espresso | [Link](./One-Line-Installer-Setup-for-Android-Agent-on-Windows) |
| Windows(X86/X64) | Appium Android | [Link](./Test-agent-setup-for-Windows-X86-Android-Appium) |
| Windows(X86/X64) | Appium Cross Device E2E Test | [Link](./Test-agent-setup-on-Windows-Android-Appium-Cross-platform) |
| Windows(X86/X64) | Appium iOS | [Link](./Test-agent-setup-for-Windows-X86-iPhone) |
| MacOS | Appium iOS | [Link](./Test-agent-setup-on-MacOS) |
| Linux | Android Espresso | [Link]() |
| Linux | Appium | WIP |
| Windows(ARM64) | Appium Cross Device E2E Test | [Link](./Test-agent-setup-on-Windows-ARM) |

# Common MUST-HAVE

## Download the agent configuration

You need to download the `application.yml` which contains your **agent identity token** and put it under the same folder with `agent.jar` as the additional application configuration. And in this YAML file, you can also customize your agent test lifecycle according to [this wiki](https://github.com/microsoft/HydraLab/wiki/Test-Task-Customization#test-lifecycle-action-customization). Please **navigate to the below page** in your center portal, **create a new agent**, and **follow the steps illustrated by the screenshots** to download the `application.yml` that belongs to your agent.

![Create a new agent under the Auth page](https://user-images.githubusercontent.com/8344245/224963548-60629f39-87dd-4048-892f-b99e3fc480ee.png)

![Click this button to download your configuration](https://user-images.githubusercontent.com/8344245/224962212-4838972a-eb6d-4a0c-9f57-2960a2169ffc.png)


## Common Dependencies

- JDK (11 and above).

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