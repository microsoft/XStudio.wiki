**Step 1:**

Download the `application.yml` following the [Guideline: Download the agent configuration](https://github.com/microsoft/HydraLab/wiki/Test-agent-setup#download-the-agent-configuration).

**Step 2:**

Run installer.sh: Unzip this [Hydra_Agent_Installer_Mac.zip](https://github.com/microsoft/HydraLab/releases/latest/download/Hydra_Agent_Installer_Mac.zip)
, copy the `application.yml` to the uncompressed folder, and run the `installer.sh` script:
```bash
chmod 755 installer.sh
./installer.sh
```

*Note: To restart the service, run the `restartAgent.sh` script in the same folder.*
