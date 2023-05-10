> If you are a Microsoft FTE and want to onboard to the internal Hydra Lab testing service, please visit [our SharePoint site](https://microsoftapc.sharepoint.com/teams/MMXDocument/SitePages/Hydra-Lab-test-automation-service-onboarding-guideline.aspx) to learn more about the internal Hydra Lab service instance.

If you don't know what is a test agent, visit [Glossary](./Glossary) to learn common concepts in the Hydra Lab project.

# Agent machine environment setup guideline

Depending on your auto-testing demands and device status, there are several types of Hydra Lab test agent you can set up, so please choose the right agent setup instructions according to your requirements:

| Test Agent Machine OS  | Test Framework Support  | Instruction  |
|--|--|--|
| Windows(X86/X64) | Android Espresso | [Link](./One-Line-Installer-Setup-for-Android-Agent-on-Windows) |
| Windows(X86/X64) | Appium Android | [Link](./Test-agent-setup-on-Windows-X86) |
| Windows(X86/X64) | Appium Cross Device E2E Test | [Link](./Test-agent-setup-on-Windows) |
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
