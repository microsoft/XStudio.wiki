## 1. Create HydraLab folder
Open **Powershell** in your Windows, execute following instruments.

```powershell
cd C:\
mkdir HydraLab  
cd HydraLab
```

## 2. Get the Agent Configuration file
Go to the Center portal, select **Authentication**, and click **Add Agent** to create your Agent.
![image](https://user-images.githubusercontent.com/43837899/222374099-31a2ab72-14cf-430c-9c4e-e65de1cced97.png)
Download the Configuration file into folder `C:\HydraLab\application.yml`
![image](https://user-images.githubusercontent.com/43837899/222375094-8af7884f-160b-4264-a4a6-9d75ef3f4574.png)

## 3. Back to Powershell and input the following instrument.
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser; Invoke-WebRequest -Uri "https://raw.githubusercontent.com/microsoft/HydraLab/master/agent/one-line-installer-windows.ps1" -OutFile ./HydraLabInstaller.ps1; powershell ./HydraLabInstaller.ps1
```
