
WARNING. This guide may be out of date. If you need to do this and face problems please contact tommi.s.e.laukkanen@gmail.com.

You can use suitable Vaadin archetype to generate base maven project. Please refer to '[[5 Minute Tutorial]]' for general project dependencies and content.

The difference to Embedded Jetty project is that instead of doing static initialization in the main class you need to do that in ServletContextListener:

```
// Configure logging.
DOMConfigurator.configure("./log4j.xml");
// Configure Java Persistence API.
DefaultSiteUI.setEntityManagerFactory(PersistenceUtil.getEntityManagerFactory(PERSISTENCE_UNIT, PROPERTIES_CATEGORY));
// Configure security provider.
DefaultSiteUI.setSecurityProvider(new SecurityProviderSessionImpl("administrator", "user"));
// Configure content provider.
DefaultSiteUI.setContentProvider(new DefaultContentProvider());
// Configure localization provider.
DefaultSiteUI.setLocalizationProvider(new LocalizationProviderBundleImpl(LOCALIZATION_BUNDLE,
        "custom-localization"));

// Get default site descriptor.
final SiteDescriptor siteDescriptor = DefaultSiteUI.getContentProvider().getSiteDescriptor();
// Describe custom view.
final ViewDescriptor customDescriptor = new ViewDescriptor("custom", "Custom Title", DefaultView.class);
customDescriptor.setViewletClass("content", HelloWorldViewlet.class);
siteDescriptor.getViewDescriptors().add(customDescriptor);
// Add custom view to navigation.
final NavigationVersion navigationVersion = siteDescriptor.getNavigation().getProductionVersion();
navigationVersion.setDefaultPageName("custom");
navigationVersion.addRootPage(0, "custom");
```