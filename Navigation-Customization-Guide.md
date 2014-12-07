This guide describes how to change navigation hierarchy. Default navigation containing base site functionality is provided by:

* [DefaultContentProvider.java](https://github.com/bubblecloud/ilves/blob/master/ilves-vaadin/src/main/java/org/vaadin/addons/sitekit/site/DefaultContentProvider.java)

You can either write your own content provider or modify the default navigation in main class or your own version of UI class.

You can add new pages to navigation hierarchy as follows:
```
Ilves.addRootPage(0, "custom", DefaultValoView.class);
Ilves.setPageComponent("custom", Slot.CONTENT, WelcomeComponent.class);
Ilves.setPageComponent("custom", Slot.FOOTER, CommentingComponent.class);
Ilves.setDefaultPage("custom");
```
