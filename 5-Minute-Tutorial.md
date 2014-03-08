This tutorial describes how to get into hands on development within 5 minutes time with Vaadin Site Kit. The tutorial is based on embedded Jetty but you can apply it to Vaadin arcetypes by using `org.vaadin.addons.sitekit.site.DefaultSiteUI` as the Vaadin UI implementation (See: [[WAR Project Guide]]).

### Prepare database

* Install PostgreSQL (or MySQL) database software.
* Create database with owner "site" and password "password".

### Prepare project

Prepare project by choosing from the following options:

1. Checkout vaadin-sitekit-tutorial project from git.
2. Use existing or archetype created Vaadin maven project and copy from example pom the missing parts.
3. Create new project as follows:

Create the standard maven directory structure your project root directory.

```
src/main/java
src/main/resources
src/test/java
src/test/resources     
```

If you are not using archetype then create pom.xml to project root directory. You can copy the POM file from the following example. If you do not build snapshot yourself please update sitekit dependency to latest release version:

[pom.xml](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit-tutorial/pom.xml)

Add configuration file to the project root:

[site-ext.properties](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit-tutorial/site-ext.properties)

Add log4j.xml file to project root:

[log4j.xml](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit-tutorial/log4j.xml)

Add localization file to resources folder:

[custom-localization.properties](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit-tutorial/src/main/resources/custom-localization.properties)

Add main class from the following example:

[TutorialSiteMain.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit-tutorial/src/main/java/sitekit/tutorial/TutorialSiteMain.java)

### Import project to IDE

Import the project to the IDE of your choice.

### Run the main class to verify that project is working

Run the main class and login to site with default credentials.

### Write a page with custom Vaadin functionality

Write a custom viewlet to contain your custom Vaadin functionality. Viewlets are inherited from AbstractViewlet which in turn extends CustomComponent.

Example viewlet:

[HelloWorldViewlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit-tutorial/src/main/java/sitekit/tutorial/HelloWorldViewlet.java)

In the main class create descriptor for the new page with your custom viewlet as content.
```
final ViewDescriptor myPageDescriptor = new ViewDescriptor("mypage", "Custom Title", DefaultView.class);
myPageDescriptor.setViewletClass("content", HelloWorldViewlet.class);
siteDescriptor.getViewDescriptors().add(myPageDescriptor);
```

In the main class add your custom page to navigation:
```
navigationVersion.addRootPage(0, "feedback");
```

In the main class add your custom localization properties to localization providers list:
```
DefaultSiteUI.setLocalizationProvider(new LocalizationProviderBundleImpl(LOCALIZATION_BUNDLE, "custom-localization"));
```
