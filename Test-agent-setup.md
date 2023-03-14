> If you are a Microsoft FTE and want to onboard to the internal Hydra Lab testing service, please visit [our SharePoint site](https://microsoftapc.sharepoint.com/teams/MMXDocument/SitePages/Hydra-Lab-test-automation-service-onboarding-guideline.aspx) to learn more about the internal Hydra Lab service instance.

If you don't know what is a test agent, visit [Glossary](./Glossary) to learn common concepts in the Hydra Lab project.

# Agent machine environment setup guideline

Depending on your auto-testing demands and device status, there are several types of Hydra Lab test agent you can set up, so please choose the right agent setup instructions according to your requirements:

| Test Agent Machine OS  | Test Framework Support  | Instruction  |
|--|--|--|
| Windows(X86/X64) | Android Espresso | [Link](./Test-agent-setup-on-Windows-X86) |
| Windows(X86/X64) | Appium Android | [Link](./Test-agent-setup-on-Windows-X86) |
| Windows(X86/X64) | Appium Cross Device E2E Test | [Link](Test-agent-setup-on-Windows.md) |
| Windows(X86/X64) | Appium iOS | [Link](./Test-agent-setup-on-Windows-X86) |
| MacOS | Appium iOS | [Link](./Test-agent-setup-on-MacOS) |
| Linux | Android Espresso | [Link]() |
| Linux | Appium | WIP |
| Windows(ARM64) | Appium Cross Device E2E Test | [Link](./Test-agent-setup-on-Windows-ARM) |

## Common Dependencies

You need to download the `application.yml` which contains your agent identity token. Please navigate to the below page in your center and follow the steps to download the yml that belongs to your agent.

![image](https://user-images.githubusercontent.com/26757995/174573510-205ba43a-bacd-4f33-91bb-db8019c90eb8.png)

![image](https://user-images.githubusercontent.com/26757995/174573634-63868e2c-690e-4435-997b-ae2c0b88c558.png)

- JDK (11 and above).
- FFMPEG.
