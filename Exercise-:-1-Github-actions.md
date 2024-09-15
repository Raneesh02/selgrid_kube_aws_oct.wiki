# Creating a Github Action for Maven with Java Selenium

## 1.  Fork the repository
Login to github and fork this repository : https://github.com/Raneesh02/Selenium4_POM_Basic 

![image](https://github.com/user-attachments/assets/396a9638-5dc3-448a-96c3-bfd26ffca862)


***



## 2.  Go to Actions and create a new workflow for Java Ci with Maven
<img width="1727" alt="Screenshot 2024-08-28 at 9 44 48 PM" src="https://github.com/user-attachments/assets/3e0b24d8-5ff6-4481-be96-a43f828676c5">

Changes in yaml file
1. Include on for just on pull request
2. Java version usage 22
3. Remove dependabot
4. Include installing chrome on ubuntu for our execution
5. Finally add a maven command 

our yaml will look like this :

```
name: Java CI with Maven

on:
  pull_request:
    branches: [ "main" ]

jobs:
  build:

    runs-on: ubuntu-latest # image of the virtual machine to run on 

    steps:
    - uses: actions/checkout@v4 # checkout the repository so your workflow can access it
    - name: Set up JDK 22
      uses: actions/setup-java@v4
      with:
        java-version: '22'
        distribution: 'temurin'
        cache: maven
    - name: Install Google Chrome # Using shell script to install Google Chrome
      run: |
          chmod +x ./scripts/InstallChrome.sh
                      ./scripts/InstallChrome.sh
    - name: test with maven
      run: mvn clean test
```

 


What is a yaml ? https://spacelift.io/blog/yaml 

official documentation : https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions

***

## 3. Adding reporting to execution

Search for test reporters while editing workflow : 
Add this at the end of the document

```
     - name: Report test results
        uses: dorny/test-reporter@v1.9.1
        with:
          name: Maven Surefire
          path: "**/surefire-reports/TEST-*.xml"
          reporter: java-junit
```


<img width="1357" alt="Screenshot 2024-08-28 at 10 13 06 PM" src="https://github.com/user-attachments/assets/46546dab-0348-417c-90d0-a8a6391db11f">


###  Note : Disable the workflow so that it does not continuously run for all the pull requests and you may run out of free credits 