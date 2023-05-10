## Android Espresso Agent

We are leveraging the [winsw](https://github.com/winsw/winsw) to wrap and manage the Spring Boot agent Jar application as a Windows service. You may try the following steps:

## 1. Create HydraLab folder
Open **Powershell** in your Windows, execute following instruments.

```powershell
cd C:\
mkdir HydraLab  
cd HydraLab
```

## 2. Get the Agent Configuration file
 - Please refer to the [Download the agent configuration](https://github.com/microsoft/HydraLab/wiki/Test-agent-setup#download-the-agent-configuration) and download the Configuration file into the folder `C:\HydraLab\application.yml`  
 ![image](https://user-images.githubusercontent.com/43837899/224891086-9fab260e-33ea-42a2-8e59-635d9264801a.png)

## 3. Open Powershell and input the following instrument.
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser; Invoke-WebRequest -Uri "https://raw.githubusercontent.com/microsoft/HydraLab/master/agent/one-line-installer-windows.ps1" -OutFile ./HydraLabInstaller.ps1; powershell ./HydraLabInstaller.ps1
```

## 4. **IMPORTANT NOTE**
  - There will be an Android Agreement pop-up window, and enter **'Y'** to continue.
  ![image](https://user-images.githubusercontent.com/43837899/224894265-ae78fc2a-ba1a-4119-be5c-fef561013c88.png)
