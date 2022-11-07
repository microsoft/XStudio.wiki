# Installation
### 1. Download T2C recorder via pipeline
Go to the [pipeline](https://dlwteam.visualstudio.com/Next/_build?definitionId=739&_a=summary) link to download T2C release. We recommend choosing the latest build with success.

![image.png](https://s2.loli.net/2022/09/16/OfqbkxB2ManUS8g.png)

Click <u>artifact</u> to download Install package.

![image.png](https://s2.loli.net/2022/09/16/xujDLIZG2fJ7QqM.png)

### 2. Environment
Before install Taps_to_Cases.exe, please enable your powershell script execution permission:

1. Launch "Powershell" app in your windows.

2. Input "Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy unrestricted" in the command line to unrestrict the execution policy.

Click *Next*. After loading, T2C installation will automatically run an environment configuration script.

![image.png](https://s2.loli.net/2022/09/16/zGJoa1jdeE6XUrt.png)

- Choose the folder to download installation packages


 ![image.png](https://s2.loli.net/2022/09/16/ehIox3bJdSBkgPm.png)
- This script will automatically download the dependencies required by T2C, and you just need to select the installed version and press enter.

![image.png](https://s2.loli.net/2022/09/16/HaJ7B1642gw3pWI.png)
- If you have downloaded and installed the dependency, just enter `y` to skip

![image.png](https://s2.loli.net/2022/09/16/O9crvbLNUEFXugz.png)

### 3. Finish
You are now finish the installation.

![image.png](https://s2.loli.net/2022/09/16/NxQ9eiDg4w3FhTX.png)

# Getting Start
### 1. Connect to server
Click the *startSever* button in T2C Recorder, it will pop up a sever alert.

![image.png](https://s2.loli.net/2022/09/16/zGFKra28b3lyjxN.png)

Click `Start Sever` button in sever alert. If the alert status becomes the following, the server connection succeeded.
Minimize this window.

![image.png](https://s2.loli.net/2022/09/16/DA6PoRg9pFT5tad.png)

### 2. Start session
Select a connected device and an initialized app if needed. Then click the *Start Session* button in the lower right corner.

![image.png](https://s2.loli.net/2022/09/16/pUyoNQaRYiAmu8e.png)

# Record test case
### 1. Start recording
Click *Start Recording* button, T2C will start recording your next actions.

![image.png](https://s2.loli.net/2022/09/16/anwyC1Q9UpZKWLx.png)
### 2. Actions
- Select an element on page you want to operate on
- select action in action panel


![image.png](https://s2.loli.net/2022/09/16/3uymvPnUZfLTKz2.png)

### 3. Tap Detection for Android 
You are able to operate the touch actions on the phone to generate the test case directly.
- The current connected device is an Android device
- Click *Tap to Case* Button
- Supported touch actions
![image.png](https://s2.loli.net/2022/09/16/fzy3p8ek9Qd15mP.png)

### 4. Drag & Drop for Windows
Drag & Drop by Element

![image](https://user-images.githubusercontent.com/30514480/200250289-8aae6d0d-f4d1-4f30-8b1e-88df18d45eda.png)


Drag & Drop by Coordinates

![image](https://user-images.githubusercontent.com/30514480/200250411-cf7b1561-264e-4ad2-9450-5bf666394de8.png)

### 5. Switch Devices
You are able to switch to another device to record cross-platform test cases. Just select the device that you want to switch to, then click the `Switch` button.

![image](https://user-images.githubusercontent.com/30514480/200252600-9320a5c9-70f5-4590-9d0f-358a34141e20.png)


### 5. Test case
The recorded test cases will be displayed in the Recorder panel.
You can perform the following operations on the test cases:

- reorder
- delete
- clear all
- action type and attributes editing
- choose case is optional

![image.png](https://s2.loli.net/2022/09/16/vbfwHQGFhCp2Nt1.png)

### 6. Export as Json File
After the test case is recorded, click save case and select the save path and filename.


![image.png](https://s2.loli.net/2022/09/16/PS57ptfMz6QCoVa.png)

# Run T2C Test Task
### 1. Run T2C test task from Web UI
See [Trigger a test task from Web UI](https://github.com/microsoft/HydraLab/wiki/2.-Get-Started-%E2%80%94-Run-a-Test-Task-in-Hydra-Lab#trigger-a-test-task-from-web-ui)

For T2C test, upload the Json File as the test file:

![image](https://user-images.githubusercontent.com/30514480/200245738-b9245e26-bb02-41f0-a66c-21f8582591b2.png)

Tigger the test task and select the JSON-Described Test
![image](https://user-images.githubusercontent.com/30514480/200246189-e467e696-0890-46f6-83c7-b756b965031c.png)


### 2. Run T2C test task from ADO pipeline
See [Trigger a test task from ADO pipeline](https://github.com/microsoft/HydraLab/wiki/2.-Get-Started-%E2%80%94-Run-a-Test-Task-in-Hydra-Lab#trigger-a-test-task-from-ado-pipeline)

The T2C test results can be found in the `Extensions` tab

![image](https://user-images.githubusercontent.com/30514480/200247442-8df24abf-2c0c-4437-af94-bf4fbf0bba8a.png)


