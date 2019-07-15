1) A multi-module project is built from an aggregator POM.
The aggregator is in the project’s root directory and must have packaging of type pom and the submodules are regular Maven projects.
2) Maven supports inheritance and aggregation. 
Parent POM that leverages this functionality is called an aggregate POM.Basically, this kind of POM declares its modules explicitly in its pom.xml file.
3) Submodules or subprojects are regular Maven projects that inherit from parent POM.
 ## 4) Building the Application:
 ### 4.1) Generating Parent POM:
First, create a parent project:  
```
mvn archetype:generate \
-DarchetypeGroupId=org.apache.maven.archetypes \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DarchetypeVersion=RELEASE \
-DgroupId=in.nimbo \
-DartifactId=search-engine \
-DinteractiveMode=false
```
 **Having set the interactiveMode false, batch-mode will automatically use default values instead of asking you via prompt for those values.**  
Now we have to open the **pom.xml** file located in the parent’s directory and change the packaging to pom:  
```xml
<packaging>pom</packaging>
```

By setting packaging to pom type, we’re declaring that project will serve as a parent or an aggregator – it won’t produce further artifacts.  
However, we need to note, this is the place where all the configuration to be shared is located and eventually re-used in child modules. Among other things, we can make use of **dependencyManagement** or **pluginManagement** here.

 ### 4.2) Creating Submodules:  
```
cd search-engine
mvn archetype:generate \
-DarchetypeGroupId=org.apache.maven.archetypes \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DarchetypeVersion=RELEASE \
-DgroupId=in.nimbo \
-DartifactId=UI  \
-DinteractiveMode=false

mvn archetype:generate \
-DarchetypeGroupId=org.apache.maven.archetypes \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DarchetypeVersion=RELEASE \
-DgroupId=in.nimbo \
-DartifactId=Service  \
-DinteractiveMode=false

mvn archetype:generate \
-DarchetypeGroupId=org.apache.maven.archetypes \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DarchetypeVersion=RELEASE \
-DgroupId=in.nimbo \
-DartifactId=EngineCore  \
-DinteractiveMode=false
```  

After that, Maven will generate three submodules and modify for us the parent’s pom.xml file by adding some tags:
```xml
<modules>  
   <module>UI</module>  
   <module>Service</module>  
   <module>EngineCore</module>  
</modules>
```

 ### 4.3) configuring parent:  
After all, if we wish to share all the configuration with our submodules, in their pom.xml files, we’ll have to declare the parent:

```xml
<parent>
    <groupId>in.nimbo</groupId>
    <artifactId>search-engine</artifactId>
    <version>1.0-SNAPSHOT</version>
</parent>
```

[click to see source link](https://www.baeldung.com/maven-multi-module)