### 1) Go to https://sonarcloud.io/, make login with your GitHub account, analyze new project and make a request.

### 2) Create new token in https://sonarcloud.io/account/security/ called SONAR_TOKEN;

### 3) Copy the value of the token and go to travis-ci;

    Then, go to your repository, click in More options > Settings and create an Environment Variables called SONAR_TOKEN with the value you are copied before;

    Travis-ci and SonarCloud configs are done!

### 4) Now, in your root project you need to create two files,

        .travis.yml
        sonar-project.properties

### 5) Put in your .travis.yml the code below:
```
language: java
jdk:
  - oraclejdk8
  - openjdk8
script:
  - mvn cobertura:cobertura
cache:
  directories:
    - '$HOME/.m2/repository'
    - '$HOME/.sonar/cache'
after_success:
  - bash <(curl -s https://codecov.io/bash)
addons:
  sonarcloud:
    organization: "nimbo3"
    token:
      secure: ${SONAR_TOKEN}
```

### 6) put in your sonar-project.properties file:
```
sonar.projectKey=nimbo3
sonar.organization=nimbo3
sonar.host.url=https://sonarcloud.io
sonar.projectName=search-engine
sonar.projectVersion=1.0-SNAPSHOT
sonar.login=${SONAR_TOKEN}
sonar.language=java
```
