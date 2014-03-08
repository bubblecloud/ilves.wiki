This guide describes how to use [Grid](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/grid/Grid.java) class to program advanced data grids supporting filtering and formatting with minimal amount of boilerplate code.

The basis for both viewing data in both Grid and ValidatingEditor are Items containing properties and respective list of FieldDescriptors. The field descriptors define how each property are viewed and edited. Easiest way of defining field descriptors for Java beans is to use FieldSetDescriptor:

```
// Describe feedback view fields.
final FieldSetDescriptor feedbackFieldSetDescriptor = new FieldSetDescriptor(Feedback.class);
feedbackFieldSetDescriptor.setVisibleFieldIds(new String[]{
   "title", "description", "emailAddress", "firstName", "lastName", "organizationName", "organizationSize"
   });
FieldSetDescriptorRegister.registerFieldSetDescriptor("feedback", feedbackFieldSetDescriptor);
```

Alternatively FieldDescriptors can be defined explicitely:

```
SiteFields.add(Company.class, new FieldDescriptor("maxFailedLoginCount", "Max Failed Logins",
    TextField.class, new StringToIntegerConverter(), 50, null, Integer.class, null,
    false, true, false).addValidator(new IntegerRangeValidator("Invalid value", 1, 10)));
```