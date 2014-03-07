This guide describes how to change page content by defining master view and view descriptors.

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

Normal view descriptors describe which view specific Viewlets are placed on which location and their respective configurations:

```
final ViewDescriptor account = new ViewDescriptor("account", "Account", DefaultView.class);
account.setViewerRoles("user", "administrator");
account.setViewletClass("content", AccountFlowViewlet.class);
viewDescriptors.add(account);
```