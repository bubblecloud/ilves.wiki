This tutorial describes how to get into hands on development within 5 minutes time with Ilves. The tutorial is based on embedded Jetty but you can apply it to Vaadin arcetypes by using `org.vaadin.addons.sitekit.site.DefaultSiteUI` as the Vaadin UI implementation (See: [[WAR Project Guide]]).

### Prepare database (Optional)

* Install PostgreSQL (or MySQL) database software if you prefer them instead of HSQL.
* Create database with owner "site" and password "password".

### Prepare project

Prepare project by cloning seed and configuring.

1. Checkout ilves-seed project from git.

'git clone https://github.com/bubblecloud/ilves-seed.git'

2. Edit configuration file in the project root and choose configuration for your preferred database.

### Import project to IDE

Import the project to the IDE as maven project by choosing the pom.xml in the root folder.

### Run the Ilves main class from IDE to verify that project is working

Run the src/main/java/org/bubblecloud/ilves/Ilves.java and login to site with default credentials.

### Write a page with custom Vaadin functionality

Modify the src/main/java/org/bubblecloud/ilves/CustomViewlet to contain your custom Vaadin functionality. Viewlets are inherited from AbstractViewlet which in turn extends CustomComponent.

Modify src/main/resources/custom-localization.properties to add your own localization key value pairs for english.

Modify src/main/resources/VAADIN/themes/ilves/layouts/custom.jade to change the layout of your custom view.

In the src/main/java/org/bubblecloud/ilves/Ilves.java main class you can add more views and modify navigation.
