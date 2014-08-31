This guide describes how to customize the default Ilves theme.

1. Copy the following Ilves theme Sass style sheet to your project `src/main/resources/VAADIN/themes/ilves`-directory:
  * [styles.sass](https://github.com/bubblecloud/ilves/blob/master/ilves-vaadin/src/main/resources/VAADIN/themes/ilves/styles.sass)
2. Refer to Vaadin theming guide for details about how to theme Vaadin components:
  * [Book of Vaadin / Themes] (https://vaadin.com/book/-/page/themes.html)
3. You can override any images or add new images by placing them to the same directory structure as in the site kit theme.
 
You can switch entirely to your own theme instead of customizing sitekit theme by writing your own version of SiteKit default UI implementation:
* [DefaultSiteUI.java](https://github.com/bubblecloud/ilves/blob/master/ilves-vaadin/src/main/java/org/vaadin/addons/sitekit/site/DefaultSiteUI.java)