[[_TOC_]]

# Operations in Center 

Swagger-UI: https://hydradevicenetwork.azurewebsites.net/swagger-ui/index.html#/

## 1. Upload Agent jar

API: /api/package/addAgentPackage

![image](https://user-images.githubusercontent.com/26757995/184077619-0e270aa1-eef9-4e45-b508-46b306ac7e81.png)

## 2. Choose an Agent to Update

API: /api/agent/updateAgent

![image](https://user-images.githubusercontent.com/26757995/184077649-b9435df5-057c-4e6d-9883-d3890a329776.png)

## 3. Get Update Status and Messages


API: /api/agent/getUpdateInfo

![image](https://user-images.githubusercontent.com/26757995/184077681-cd59ff5e-0280-49ce-97ff-ee45695014cd.png)

After auto restarting the value of updateStatus will be changed to SUCCESS.


# Updates for Agent Owner
## For Windows

1. There is no need to do this, if restartAgent.bat has been existed in the installer folder. 
2. Copy restartAgent.bat in [restartAgent.zip](https://github.com/microsoft/Hydra-Lab/files/9306712/restartAgent.zip) to the install folder of Hydra Lab Agent.
3. Make sure you have enabled Windows service for Hydra Lab.

![image](https://user-images.githubusercontent.com/26757995/184077705-9aa422d4-9bc4-457d-8b93-c31132126a13.png)

## For Linux

1. There is no need to do this, if restartAgent.sh has been existed in the installer folder.
2. Copy and Chmod -R 777 restartAgent.sh in [restartAgent.zip](https://github.com/microsoft/Hydra-Lab/files/9306712/restartAgent.zip) to the install folder of Hydra Lab Agent. 

![image](https://user-images.githubusercontent.com/26757995/184077730-1ecc95f2-62af-4e67-8679-d61e937467a3.png)