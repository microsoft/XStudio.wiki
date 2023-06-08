Download the `application.yml` following the [Guideline: Download the agent configuration](https://github.com/microsoft/HydraLab/wiki/Test-agent-setup#download-the-agent-configuration).

# Setup Hydra Lab Agent on Windows(X86/X64)

Please refer to [One Line Installer Setup for Android Agent on Windows](./One-Line-Installer-Setup-for-Android-Agent-on-Windows) to conduct all the step for Android agent setup.

# Cross-platform agent (Windows + Android)

## PS. The WinAppDriver can't work normally if started by Windows Service.[Issue link](https://github.com/microsoft/WinAppDriver/issues/1772)
1. Update **restartAgent.bat**: comment line18,31 and uncomment line 20,29.

![image](https://user-images.githubusercontent.com/26757995/212009038-caa75de8-7465-49e6-a1d6-7e8ac28bcf90.png)

2. Start agent directly: open cmd/powershell (admin); cd to the install folder; execute **restartAgent.bat** script

If you want to keep your Windows test agent awake without locking itself over time, so as to run UI tests for Windows apps, consider leveraging the [PowerToy toolset - awake feature](https://github.com/microsoft/PowerToys/releases) | [Awake Utility](https://learn.microsoft.com/en-us/windows/powertoys/awake) to keep the Windows device active.