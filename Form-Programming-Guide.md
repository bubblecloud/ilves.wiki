This guide describes how to program user friendly forms using ValidatorEditor class. ValidatingEditor fields are created based on FieldDescriptors. See [[Grid Programming Guide]] for details about FieldDescriptors. 

## Accessing Database

You can access database through JPA entity manager:

```
entityManager = getSite().getSiteContext().getObject(EntityManager.class);
```

## Constructing Editor

ValidatingEditor can be constructed by giving the constructor list of FieldDescriptors:
```
groupEditor = new ValidatingEditor(SiteFields.getFieldDescriptors(Group.class));
groupEditor.setCaption("Group");
```

## Editor State Listener

Editor state changes can be listened to by implementing and registering ValidatingEditorStateListener:

```
groupEditor.addListener((ValidatingEditorStateListener) this);
```

```
@Override
public void editorStateChanged(final ValidatingEditor source) {
    if (isDirty()) {
        if (isValid()) {
            saveButton.setEnabled(true);
        } else {
            saveButton.setEnabled(false);
        }
        discardButton.setEnabled(true);
    } else {
        saveButton.setEnabled(false);
        discardButton.setEnabled(false);
    }
}
```

## Action Buttons

ValidatingEditor does not include action buttons like 'Save' and 'Discard' but they are implemented separately:

```
saveButton = new Button("Save");
saveButton.setImmediate(true);
editorButtonLayout.addComponent(saveButton);
saveButton.addListener(new ClickListener() {
    /** Serial version UID. */
    private static final long serialVersionUID = 1L;

    @Override
    public void buttonClick(final ClickEvent event) {
        groupEditor.commit();
        entityManager.getTransaction().begin();
        try {
            entity = entityManager.merge(entity);
            entityManager.persist(entity);
            entityManager.getTransaction().commit();
            //entityManager.detach(entity);
        } catch (final Throwable t) {
            if (entityManager.getTransaction().isActive()) {
                entityManager.getTransaction().rollback();
            }
            throw new RuntimeException("Failed to save entity: " + entity, t);
        }
    }
});

discardButton = new Button("Discard");
discardButton.setImmediate(true);
editorButtonLayout.addComponent(discardButton);
discardButton.addListener(new ClickListener() {
    /** Serial version UID. */
    private static final long serialVersionUID = 1L;

    @Override
    public void buttonClick(final ClickEvent event) {
        groupEditor.discard();
    }
});
```

## Examples

* [GroupFlowlet.java](https://github.com/bubblecloud/ilves/blob/master/ilves-vaadin/src/main/java/org/vaadin/addons/sitekit/viewlet/administrator/group/GroupFlowlet.java)