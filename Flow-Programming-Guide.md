This guide describes how to program page flows. Page flows are user interface components where multiple views with different content are integrated to perform single use case. Examples of this are for example wizards and data grids with row editing forms in separate views.

Site Kit page flow implementations contains two interfaces Flow and Flowlet. Flow is the interface joining together the different views in the flow. The root component of the flow implements Flow interface by extending AbstractFlow class. The views each in turn implement Flowlet interface by extending AbstractFlowlet class.

* [Flow.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/flow/Flow.java)
* [Flowlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/flow/Flowlet.java)

