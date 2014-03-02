This tutorial describes how to get into hands on development within 5 minutes time with Vaadin Site Kit. The tutorial utilizes Embedded Jetty as it provides fast development cycle.

### 1. Directory Structure

Create standard maven directory structure under project root directory
```
src/main/java
src/main/resources
src/test/java
src/test/resources     
```

### 2. Maven POM

Create pom.xml to project root directory. You can either use Vaadin archetypes and add database driver dependencies or copy the POM file from the following example:

[[Example Site Maven POM]]

### 3. Main Class

Add main class from the following example:

[Example Site Main Class](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/example/ExampleSiteMain.java)

### 4. Import to IDE

Import the project to the IDE of your choice.

### 5. Run the Main Class

Run the main class and login to site with default credentials.