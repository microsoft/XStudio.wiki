## Background


## APK Scanner
Introduce...
![image](https://github.com/microsoft/HydraLab/assets/26757995/cebcd990-31db-421e-a127-10db73ef9461)

### Scan by Gradle Plugin
1. **Gradle plugin version > 1.1.15**
2. Ref: [Trigger task by Gradle plugin](https://github.com/microsoft/HydraLab/wiki/Trigger-a-test-task-run-in-the-Hydra-Lab-test-service)
3. Config **_analysisConfigs_**

### Scan by REST API
1. Request url：https://{hostname}/api/test/task/run
2. Request type: POST
3. Authorization: Bearer Token: Get From portal
![image](https://github.com/microsoft/HydraLab/assets/26757995/f6af4f80-3d97-470c-9543-1cb0330f0a5b)

4. Body:
```
{
    "fileSetId": "{fileSetId}",
    "pkgName": "{pkgName}",
    "runningType": "APK_SCANNER",
    "testRunnerName": "androidx.test.runner.AndroidJUnitRunner",
    "analysisConfigs": [
        
        {
            "analysisType": "FILE_SIZE",
            "executor":"apkcanary",
            "analysisConfig": {}
        },
        {
            "analysisType": "FILE_SIZE",
            "executor":"apkanalyzer",
            "analysisConfig": {}
        },
        {
            "analysisType": "LEAK_INFO",
            "executor":"apkleaks",
            "analysisConfig": {
                "API_Key": "AKIA[0-9A-Z]{16}"
            }
        }
    ]
}
```
PS:
1. How to get 'fileSetId'
![image](https://github.com/microsoft/HydraLab/assets/26757995/eac61673-95f3-43bd-ab36-8b5b5cf71cab)
