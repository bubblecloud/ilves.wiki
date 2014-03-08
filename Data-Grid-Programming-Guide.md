This guide describes how to use [Grid](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/grid/Grid.java) class to program advanced data grids supporting filtering and formatting with minimal amount of boilerplate code.

```
        final List<FieldDescriptor> fieldDefinitions = SiteFields.getFieldDescriptors(Company.class);

        final List<FilterDescriptor> filterDefinitions = new ArrayList<FilterDescriptor>();
        filterDefinitions.add(new FilterDescriptor("companyName", "companyName", "Company Name", new TextField(), 101, "=", String.class, ""));

        entityContainer = new EntityContainer<Company>(entityManager, true, false, false, Company.class, 1000,
                new String[] { "companyName" },
                new boolean[] { false }, "companyId");
        for (final FieldDescriptor fieldDefinition : fieldDefinitions) {
            entityContainer.addContainerProperty(fieldDefinition.getId(), fieldDefinition.getValueType(), fieldDefinition.getDefaultValue(),
                    fieldDefinition.isReadOnly(), fieldDefinition.isSortable());
        }

        final Table table = new Table();
        entityGrid = new Grid(table, entityContainer);
        entityGrid.setFields(fieldDefinitions);
        entityGrid.setFilters(filterDefinitions);
```