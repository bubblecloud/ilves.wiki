This guide describes how to program page flows. Page flows are user interface components where multiple views with different content are integrated to perform single use case. Examples of this are for example wizards and data grids with row editing forms in separate views.

Site Kit page flow implementations contains two interfaces Flow and Flowlet. Flow is the interface joining together the different views in the flow. The parent component of the flow implements Flow interface by extending AbstractFlowViewlet class. The views each in turn implement Flowlet interface by extending AbstractFlowlet class.

* [Flow.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/flow/Flow.java)
* [Flowlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/flow/Flowlet.java)

## Flows

The flow parent component defines the flowlets and root flowlet:
```
/**
 * @author Tommi S.E. Laukkanen
 */
public final class CompanyFlowViewlet extends AbstractFlowViewlet {

    /**
     * Serial version UID.
     */
    private static final long serialVersionUID = 1L;

    @Override
    protected void addFlowlets() {
        final Flowlet companysView = new CompaniesFlowlet();
        addFlowlet(companysView);
        final Flowlet companyView = new CompanyFlowlet();
        addFlowlet(companyView);
        setRootFlowlet(companysView);
    }

}
```

## Flowlets

In the flowlet code stepping deeper to flowlet tree can be executed by invoking forward method:

```
final CompanyFlowlet companyView = getFlow().forward(CompanyFlowlet.class);
```

Stepping to the previous flowlet can be executed by invoking back method:

```
getFlow().back();
```

Parent Flow component provides user with back button and visualization of the path to current flowlet.

Flowet isDirty method can be used to signal the flow that user should not be allowed to move back from the view before saving or discarding changes.

## Examples

* [CompanyFlowViewlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/viewlet/administrator/company/CompanyFlowViewlet.java)
* [CompaniesFlowlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/viewlet/administrator/company/CompaniesFlowlet.java)
* [CompanyFlowlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/viewlet/administrator/company/CompanyFlowlet.java)