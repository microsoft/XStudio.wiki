### 1. Get the Agent configuration file from the Center you'd like to connect to
 - Go to the Center portal, select **Authentication**, and click **Add Agent** to create your Agent.  
![image](https://user-images.githubusercontent.com/41765758/226501742-f8734ea2-b209-4731-aac2-d0bd1b47a9e7.png)
 - Download the configuration YAML file.
![image](https://user-images.githubusercontent.com/41765758/226503238-8b17fde3-b0f1-4a68-934b-3b5b8c27ef0d.png)

### 2. Change variable within the YAML file
Change app.registry.server to [IP / host.docker.internal]:[PORT NUMBER] of target Center, instead of localhost(Docker cannot map localhost to the correct host).

### 3. For starting the agent docker, see: [Agent README](https://github.com/microsoft/HydraLab/blob/main/agent/README.md).

