This guide describes how to write Viewlets.

Viewlet programming is normal Vaadin component development. Viewlets have methods to access SiteKit specific features like viewlet specific configuration, localization and user roles.

Viewlet classes inherit 'AbstractViewlet' class which extendeds Vaadin 'CustomComponent' class. Viewlet objects are placed to SiteKit views (See: [[5 Minute Tutorial]]).

AbstractViewlet super class provides methods to access Site object which in turn can be used to access viewlet configuration and localization & security providers.

The viewlet configuration is set when defining viewlet descriptor for the view:

```
viewDescriptor.setViewletClass("logo", ImageViewlet.class, "logo.png");
```

The viewlet configuration can be accessed as follows:
```
final String logoImageThemeFileName = getViewletDescriptor().getConfiguration();
```

See the following class for example implementation:

* [ImageViewlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/viewlet/anonymous/ImageViewlet.java)