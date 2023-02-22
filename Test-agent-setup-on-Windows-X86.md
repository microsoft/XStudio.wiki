
# Android Espresso Agent

You can try the **installer-Android.ps1** script to set up a new Windows agent for Android if the PC is brand new or its environment is clean enough. 
[Hydra_Agent_Installer_Windows.zip](https://github.com/microsoft/HydraLab/releases/latest/download/Hydra_Agent_Installer_Windows.zip). We are leveraging the [winsw](https://github.com/winsw/winsw) to wrap and manage the Spring Boot agent Jar application as a Windows service.

# For iOS-Windows agent, the following 2 tools need to be installed
1. Install iTunes on Microsoft store (The iOS devices need to connected to iTunes and set as a trusted device). 
2. Install tidevice: pip3 install -U "tidevice[openssl]"
3. We also provide a script named as **installer-iOS.ps1** for iOS-Windows agent. [installer.zip](https://github.com/microsoft/HydraLab/releases/latest/download/Hydra_Agent_Installer_Windows.zip)



# Setup Hydra Lab Agent on Windows(X86/X64)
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