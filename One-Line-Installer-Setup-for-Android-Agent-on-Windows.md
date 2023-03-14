## 1. Create HydraLab folder
Open **Powershell** in your Windows, execute following instruments.

```powershell
cd C:\
mkdir HydraLab  
cd HydraLab
```

## 2. Get the Agent Configuration file
 - Go to the Center portal, select **Authentication**, and click **Add Agent** to create your Agent.  
  
 ![image](https://user-images.githubusercontent.com/43837899/222374099-31a2ab72-14cf-430c-9c4e-e65de1cced97.png)
 - Download the Configuration file into folder `C:\HydraLab\application.yml`  
  
 ![image](https://user-images.githubusercontent.com/43837899/223049681-81b3de48-81c9-4d29-aa13-b7b6c60f6546.png)
 ![image](https://user-images.githubusercontent.com/43837899/224891086-9fab260e-33ea-42a2-8e59-635d9264801a.png)

## 3. Back to Powershell and input the following instrument.
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser; Invoke-WebRequest -Uri "https://raw.githubusercontent.com/microsoft/HydraLab/master/agent/one-line-installer-windows.ps1" -OutFile ./HydraLabInstaller.ps1; powershell ./HydraLabInstaller.ps1
```

## 4. **IMPORTANT NOTE**
  - There will be an Android Agreement pop-up window, and enter **'Y'** to continue.
  ![image](https://user-images.githubusercontent.com/43837899/224894265-ae78fc2a-ba1a-4119-be5c-fef561013c88.png)
