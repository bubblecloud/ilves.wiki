This guide describes how page layouts can be customized. You can customize the basic page layout by making your own version of DefaultValoView:

* [DefaultValoView.java](https://github.com/bubblecloud/ilves/blob/master/ilves-vaadin/src/main/java/org/vaadin/addons/sitekit/site/view/DefaultValoView.java)

The view class needs to be set to each page you want to apply it for. All built-in pages default to DefaultValoView.java.

You can write your Vaadin functionality directly to View if you so wish and avoid Viewlet abstraction. This does mean that you need to have a base class for your view to share common page features like logos and navigation or alternatively replicate some boiler plate code to each view.