Here is the deploy approach for Hydra Lab Center docker image.

## 1. Center env file setup
Include all the env variables that you would like to overlap in an env, see the [application.yml](https://github.com/microsoft/HydraLab/blob/main/center/src/main/resources/application.yml) for available env variables (in form of ${XXX_YYY}).

Notice:
- If the connected agent is started within docker, the env variable LOCAL_STORAGE_ENDPOINT for Center should be changed to the IP (public/private based on usage) of Center instance.
- If the connected agent is started using jar package, no env variable is required to be set.

## 2. Center image startup
docker run --env-file ${PATH_TO_YOUR_ENV_FILE} ghcr.io/microsoft/hydra-lab-agent:latest

## 3. Go to portal for agent registration


See also for connection from Agent to Center:
- [Agent docker startup]() (TODO)
- If you are using Agent.jar, see: [Agent jar package startup](https://github.com/microsoft/HydraLab/wiki/Start-Services-with-Default-Configuration/_edit#3-get-the-agent-configuration-file)

## 5. If you are using Agent docker:
### 5.1. Change app.registry.server to [IP]:[port] other than localhost (Docker cannot map localhost to the correct host)
### 5.2. Agent image startup: follow the README here: