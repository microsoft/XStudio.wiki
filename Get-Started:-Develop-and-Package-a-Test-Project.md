# Test Type Confirm
Choose a test type from the Hydra Lab supporting list:
   - INSTRUMENTATION (Default)
   - APPIUM
   - APPIUM_CROSS
   - SMART
   - MONKEY

## Expresso

### Develop
1. Complete Test cases ahead of testing.  
2. Complete Test suite which is required for Hydra Lab ahead of testing.

### Package 
Add a **pipeline** for overall workflow by integrating above artifacts with the following steps (sample pipeline content **inline**):  
Pipeline should include at least the following steps:
   - Generate app package (Hydra Lab requires tested app to be in form of .apk)  
   ```
   Sample: 
   - task: Gradle@2
      displayName: 'gradlew :app:bundle$(flavor)$(ltwFlavor)Debug'
      inputs:
        gradleWrapperFile: 'android\apps\YPC\gradlew'
        workingDirectory: 'android\apps\YPC\'
        tasks: ':app:bundle$(flavor)$(ltwFlavor)Debug'
        options: '-Pado_reader=$(ado_reader) -Pado_reader_ms_pass=$(ado_reader_ms_pass) -Pado_reader_mmxsdk_pass=$(ado_reader_mmxsdk_pass) -Pado_reader_onedrive_pass=$(ado_reader_onedrive_pass) -Pado_reader_office_pass=$(ado_reader_office_pass) -Pado_reader_msasg_pass=$(ado_reader_msasg_pass)'
        publishJUnitResults: false
        gradleOptions: '-Xmx3072m'
        javaHomeOption: 'JDKVersion'
        jdkVersionOption: '1.11'
   ```

   - Generate test apk
   ```
   Sample:  
   - task: Gradle@2
      displayName: 'gradlew :app:assemble$(flavor)$(ltwFlavor)DebugAndroidTest'
      inputs:
        gradleWrapperFile: 'android\apps\YPC\gradlew'
        workingDirectory: 'android\apps\YPC\'
        tasks: ':app:assemble$(flavor)$(ltwFlavor)DebugAndroidTest'
        options: '-Pado_reader=$(ado_reader) -Pado_reader_ms_pass=$(ado_reader_ms_pass) -Pado_reader_mmxsdk_pass=$(ado_reader_mmxsdk_pass) -Pado_reader_onedrive_pass=$(ado_reader_onedrive_pass) -Pado_reader_office_pass=$(ado_reader_office_pass) -Pado_reader_msasg_pass=$(ado_reader_msasg_pass)'
        publishJUnitResults: false
        gradleOptions: '-Xmx3072m'
        javaHomeOption: 'JDKVersion'
        jdkVersionOption: '1.11'
   ```

## Appium
https://github.com/microsoft/Hydra-Lab/wiki/4.-How-to-Develop-Appium-Test-Project

## Taps to Cases (T2C)
https://github.com/microsoft/HydraLab/wiki/How-to-Record-T2C-Test-Cases