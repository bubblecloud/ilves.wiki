This guide describes how page layouts can be customized. Site Kit renders HTML pages based on Vaadin View implementations. You can write your own HTML template for CustomLayout under `src/main/resources/VAADIN/themes/sitekit/layouts` like this:

* [default.html](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/resources/VAADIN/themes/sitekit/layouts/default.html)

To apply your own HTML template you need to write custom View implementation:

* [DefaultView.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/site/DefaultView.java)

You can also use other Vaadin layout classes than CustomLayout:
* [FixedWidthView.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/site/FixedWidthView.java)

You can write your Vaadin functionality directly to View if you so wish and avoid Viewlet abstraction. This does mean that you need to have a base class for your view to share common page features like logos and navigation or alternatively replicate some boiler plate code to each view.