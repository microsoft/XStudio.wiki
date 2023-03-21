## 1. Clone repo code


## 2. In root folder or your IDE, run the following commands to build center and agent modules and generate jar packages:
```
.\gradlew :center:bootJar
```
```
.\gradlew :agent:bootJar
```


## 2. Start center.jar
Run the following command under the parent folder of center.jar:
```
java -jar center.jar --app.storage.type=LOCAL
```
- If you want to enable other storage types, specify the value of app.storage.type with other corresponding variables for the selected storage service:
  - app.storage.type: AZURE
    - app.storage.azure.connection: ${Your Azure BLOB connection string}
  - Other storage types TO BE supported.


## 3. Get the Agent Configuration file
 - Go to the Center portal, select **Authentication**, and click **Add Agent** to create your Agent.  
![image](https://user-images.githubusercontent.com/41765758/226501742-f8734ea2-b209-4731-aac2-d0bd1b47a9e7.png)
 - Download the configuration YAML file.
![image](https://user-images.githubusercontent.com/41765758/226503238-8b17fde3-b0f1-4a68-934b-3b5b8c27ef0d.png)
 - Copy the file into the same folder of your agent.jar package.



## 4. Start agent.jar
Run the following command under the parent folder of agent.jar:
```
java -jar agent.jar
```
