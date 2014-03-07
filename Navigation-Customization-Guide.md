This guide describes how to change navigation hierarchy. Default navigation containing base site functionality is provided by:

* [DefaultContentProvider.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/site/DefaultContentProvider.java)

You can either write your own content provider or modify the default navigation in main class or your own version of UI class.

You can add new pages to navigation hierarchy as follows:
```
final NavigationVersion navigationVersion = siteDescriptor.getNavigation().getProductionVersion();
navigationVersion.addRootPage(0, "feedback");
navigationVersion.setDefaultPageName("feedback");
```

Navigation can be rendered by your own navigation Viewlet class or one of the following:

* [MenuNavigationViewlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/viewlet/anonymous/MenuNavigationViewlet.java) - Horizontal multi-level navigation.
* [HorizontalNavigationViewlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/viewlet/anonymous/HorizontalNavigationViewlet.java) - Horizontal single Level Nagivation
* [VerticalNavigationViewlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/viewlet/anonymous/VerticalNavigationViewlet.java) - Vertical single level navigation.