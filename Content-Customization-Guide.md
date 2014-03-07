This guide describes how to change page content by defining master view and view descriptors.

Default views containing base site functionality are provided by:

* [DefaultContentProvider.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/site/DefaultContentProvider.java)

You can either write your own content provider or modify the content in main class or your own version of UI class.

Master view descriptor describes what kind of Viewlets are placed on which location and their respective configurations:

```
final ViewDescriptor master = new ViewDescriptor("master", "Master", DefaultView.class);
master.setViewerRoles("superuser");
master.setViewletClass("logo", ImageViewlet.class, "logo.png");
master.setViewletClass("navigation", MenuNavigationViewlet.class);
master.setViewletClass("profile", ProfileImageViewlet.class);
master.setViewletClass("footer", CompanyFooterViewlet.class);
viewDescriptors.add(master);
```

Normal view descriptors describe which view specific Viewlets are placed on which location and their respective configurations. In addition view descriptors define the roles which are allowed to access the view:

```
final ViewDescriptor account = new ViewDescriptor("account", "Account", DefaultView.class);
account.setViewerRoles("user", "administrator");
account.setViewletClass("content", AccountFlowViewlet.class);
viewDescriptors.add(account);
```