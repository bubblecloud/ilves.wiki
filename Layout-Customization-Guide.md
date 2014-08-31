This guide describes how page layouts can be customized. Ilves renders HTML pages based on Vaadin View implementations. You can write your own Jade template for DefaultView under `src/main/resources/VAADIN/themes/ilves/layouts` like this:

* [default.jade](https://github.com/bubblecloud/ilves/blob/master/ilves-vaadin/src/main/resources/VAADIN/themes/ilves/layouts/default.jade)

To apply your own HTML template you need to write custom View implementation by extending DefaultView:

* [DefaultView.java](https://github.com/tlaukkan/bubblecloud/ilves/blob/master/ilves-vaadin/src/main/java/org/vaadin/addons/sitekit/site/DefaultView.java)

You can also use other Vaadin layout classes than CustomLayout:
* [FixedWidthView.java](https://github.com/bubblecloud/ilves/blob/master/ilves-vaadin/src/main/java/org/vaadin/addons/sitekit/site/FixedWidthView.java)

You can write your Vaadin functionality directly to View if you so wish and avoid Viewlet abstraction. This does mean that you need to have a base class for your view to share common page features like logos and navigation or alternatively replicate some boiler plate code to each view.