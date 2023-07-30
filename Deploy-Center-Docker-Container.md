Here is the deploy approach for Hydra Lab Center docker image.

## 1. Center env file setup
If you would like to overlap some env variables to enable/disable some submodules of Hydra Lab, you may include the key-value pairs in an env file. Format of the content should be as followed:
```
KEY1=VALUE1
KEY2=VALUE2
```
See the [application.yml](https://github.com/microsoft/HydraLab/blob/main/center/src/main/resources/application.yml) for available env variables (in form of ${XXX_YYY}).

Notice:
- If the connected agent is started within docker, the env variable LOCAL_STORAGE_ENDPOINT (by default http://localhost:9886) for Center should be changed to "host.docker.internal" or the IP (public/private based on usage) of Center instance.
- If the connected agent is started using jar package, no env variable is required to be set.



## 2. Center image startup
docker run -p "$(YOUR_PORT)":9886 [--env-file "${PATH_TO_YOUR_ENV_FILE}"] ghcr.io/microsoft/hydra-lab-center:latest

Notice: 
- When Center docker image is using local storage (i.e. env variable STORAGE_TYPE=LOCAL), the env variable LOCAL_STORAGE_ENDPOINT in [application.yml](https://github.com/microsoft/HydraLab/blob/main/center/src/main/resources/application.yml) needs to be changed according to the value of "$(YOUR_PORT)".

### Use Azure Blob Storage Service

Hydra Lab currently supports [Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs/) as cloud file storage solution to persist various file types such as log files, video, app package, etc.
Any contribution to integrating other third-party storage services is welcome. (Here's the UML class diagram for this module as a reference: [storage service structure](https://github.com/microsoft/HydraLab/blob/main/docs/images/UML/storage_system_design.png).)

Some extra environment variables need to be specified in the command according to the storage service type.

If you want to use Azure Blob storage, please go to your Azure portal, open an Azure Blob storage account, and get the [connection string](https://learn.microsoft.com/en-us/azure/storage/common/storage-configure-connection-string).
Brief steps: [Login Azure](https://azure.microsoft.com/) -> [Portal](https://portal.azure.com/#home) -> [Storage Accounts](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Storage%2FStorageAccounts) -> Create new storage account (you may disable the public access for the container) -> In the created storage account, find `Access Keys` tab -> copy `Connection string`.
![image](https://user-images.githubusercontent.com/8344245/216729523-387dc162-54d8-41dd-b136-f2e3c780b10a.png)

You may write the following content in an env file (e.g. env.properties):
```
STORAGE_TYPE=AZURE
BLOB_CONNECTION_STR=${YOUR_BLOB_CONNECTION_STR}
```

Then pass the path of the file to docker container

```bash
docker run --env-file env.properties -p 9886:9886 --name=hydra-lab ghcr.io/microsoft/hydra-lab-uber:latest
```

Or simply run with the env parameter -e:

```bash
docker run -e STORAGE_TYPE=AZURE -e BLOB_CONNECTION_STR=${YOUR_BLOB_CONNECTION_STR} -p 9886:9886 --name=hydra-lab ghcr.io/microsoft/hydra-lab-uber:latest
```

### To run a test with Uber image and any third-party storage service, additional steps are required:
- Download [record_release.apk](https://github.com/microsoft/HydraLab/blob/Release/1.12.0/common/src/main/resources/record_release.apk) and [record_androidTest.apk](https://github.com/microsoft/HydraLab/blob/Release/1.12.0/common/src/main/resources/record_androidTest.apk) from GitHub.
- On the front-end page, go to `Runner` tab and click `Upload`.
- Select the downloaded app `record_release.apk` for `APK/IPA FILE` and test app `record_androidTest.apk` for `TEST APK/JAR/JSON FILE`.
- Click `Upload` and wait for it to finish.
- Follow the steps of 1. to run the test.

Notice: 
- The package record shown on the page is preloaded for LOCAL storage only. If you try to run it with a different storage type, you will get an error.
- You need to upload the package again if you want to use your own storage service instead of LOCAL storage.
- You can never use more than one storage type in the official service. The above specific situation only occurs in Uber image where the context and database are set up with LOCAL storage as the default option for new users.

![Package upload steps](https://github.com/microsoft/HydraLab/blob/main/docs/images/package-upload-steps.png?raw=true)


## See also
For connection from Agent to Center:
- If you are using Agent docker, see: [Agent docker startup](https://github.com/microsoft/HydraLab/wiki/Deploy-Agent-Docker-Container)
- If you are using Agent.jar, see: [Agent jar package startup](https://github.com/microsoft/HydraLab/wiki/Start-Services-with-Default-Configuration/_edit#3-get-the-agent-configuration-file)
