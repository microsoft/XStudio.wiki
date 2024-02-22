# Trigger a test task from ADO pipeline

## Gradle Plugin
1. Apply the Gradle plugin to your project.
- see [Gradle plugin README](https://github.com/microsoft/HydraLab/blob/main/gradle_plugin/README.md) for usage detail of Gradle plugin.
- see [Release Notes](https://github.com/microsoft/HydraLab/wiki/Release-Notes) for brief release notes and version numbers of the latest versions.
- **Known issue**: Gradle plugin leverages GSON for serialization/deserialization between JSON and Java objects. For Gradle with JVM >= 17, there may be some issue like the following on some Java built-in modules:
  > Caused by: com.google.gson.JsonIOException: Failed making field 'java.io.File#path' accessible; either change its visibility or write a custom TypeAdapter for its declaring type.
  - Workaround: run Gradle plugin command with the following param: "-Dorg.gradle.jvmargs=--add-opens=java.base/java.io=ALL-UNNAMED", substitute the module name to the one you may encounter with.
 
2. Run Gradle task **_requestHydraLabTest_** implemented in the Gradle plugin for running test.
   ```
    - task: Gradle@2
      displayName: Trigger Hydra Lab UI test
      inputs:
        gradleWrapperFile: 'UIAutomation/gradlew'
        workingDirectory: 'UIAutomation'
        tasks: 'requestHydraLabTest -PappPath=$(build.artifactstagingdirectory) -PtestAppPath=$(build.artifactstagingdirectory)\testApk -PtestSuiteName=$(testSuiteName) -PqueueTimeOutSeconds=$(testQueueTimeOut) -PrunTimeOutSeconds=$(testRunTimeOut) -PdeviceIdentifier=$(Android.Device.Identifier) -PgroupTestType=$(groupTestType) -PextraArgs="type=$(Build.Reason),buildId=$(Build.BuildId)" -PreportAudience=TestLabOwner -PauthToken=$(authToken) -PpkgName=$(pkgName) -PtestPkgName=$(testPkgName)'
        publishJUnitResults: false
   ```
> If you would like to enable check for test failure within the task, set **publishJUnitResults** to true, and the task will fail if there's any test failure.

> By default the `runTimeOutSeconds` is set to 45*60 (45min) if not provided. So if you expect to have a longer test run please update the value of it.

![Config test run timeout in WebUI](https://user-images.githubusercontent.com/8344245/220328658-ac58b0e3-6221-4eaf-95b3-1663574e11cb.png)

3. PublishTestResults task for publishing test result to tests tab in pipeline result page.  
   ```
    - task: PublishTestResults@2
      displayName: 'Publish Test Results $(build.sourcesdirectory)/${PATH_TO_YOUR_SUBMODULE_ROOT_WITH_PLUGIN}/build/testResult/**/hydra_result_*.xml'
      inputs:
        testResultsFiles: '$(build.sourcesdirectory)/${PATH_TO_YOUR_SUBMODULE_ROOT_WITH_PLUGIN}/build/testResult/**/hydra_result_*.xml'
        testRunTitle: 'Test-Result'
        failTaskOnFailedTests: true
   ```
    The "authToken" in the parameter list of pipeline can be found on the HydraLab Portal: 
![image](https://user-images.githubusercontent.com/26757995/184091146-94510abe-f8c1-409d-a996-f468ebe49a5a.png)

## Testing Result
- Test result can be found in _Tests_ tab of pipeline running result page:  
![image](https://user-images.githubusercontent.com/26757995/184092129-b255ed01-029e-458c-8186-298b7af680ac.png)
- Click on error items on above image to see detailed stack traces:  
![image](https://user-images.githubusercontent.com/26757995/184092244-6eb314c0-00a2-4981-a4ed-fa36517247d2.png)
- The link of related testing video will also show in pipeline log.

# Trigger a test task from Web UI.
## Upload Test Package
![image](https://user-images.githubusercontent.com/26757995/184080644-3b06682c-807c-4e86-9f7a-58313d6e2c1e.png)
![image](https://user-images.githubusercontent.com/26757995/184080661-8ddf7594-faf0-410d-beee-60f5f85e35f2.png)

## Choose Device and Config Test Task
![image](https://user-images.githubusercontent.com/26757995/184080781-951bfc44-b852-40b2-a7c5-ed237b5ea34f.png)
![image](https://user-images.githubusercontent.com/26757995/184080793-0f5e8963-b963-47bf-9f8c-e9031746f492.png)
![image](https://user-images.githubusercontent.com/26757995/184080878-4ebef1e0-42c7-4a04-92bf-87abd453c254.png)

## View Test Result

![image](https://user-images.githubusercontent.com/26757995/184081040-315a0d1c-dee6-4825-8b06-a12caee5a5e1.png)
![image](https://user-images.githubusercontent.com/8344245/184085332-98e1976c-120f-4d1e-9b2d-7c831a32d8b9.png)


