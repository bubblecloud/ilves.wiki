This guide describes how page layouts can be customized. Site Kit renders HTML pages based on Vaadin View implementations. You can write your own HTML template for CustomLayout under `src/main/resources/VAADIN/themes/sitekit/layouts` like this:

* [default.html](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/resources/VAADIN/themes/sitekit/layouts/default.html)

To apply your own HTML template you need to write custom View implementation:

* [DefaultView.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/site/DefaultView.java)

You can also use other Vaadin layout classes than CustomLayout:
* [FixedWidthView.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/site/FixedWidthView.java)