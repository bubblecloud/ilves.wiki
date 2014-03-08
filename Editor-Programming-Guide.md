This guide describes how to program user friendly forms using ValidatorEditor class. ValidatingEditor fields are created based on FieldDescriptors. See [[Grid Programming Guide]] for details about FieldDescriptors. 

ValidatingEditor can be constructed by giving the constructor list of FieldDescriptors:
```
groupEditor = new ValidatingEditor(SiteFields.getFieldDescriptors(Group.class));
groupEditor.setCaption("Group");
```

ValidtingEditor does not include action buttons like 'Save' and 'Discard' but they are implemented separately:

```
final Button addButton = getSite().getButton("add");
childListButtonLayout.addComponent(addButton);
addButton.addClickListener(new ClickListener() {
    /** Serial version UID. */
    private static final long serialVersionUID = 1L;

    @Override
    public void buttonClick(final ClickEvent event) {
        final GroupMember groupMember = new GroupMember();
        groupMember.setGroup(entity);
        groupMember.setCreated(new Date());
        final GroupUserMemberFlowlet userGroupMemberFlowlet = getFlow().forward(GroupUserMemberFlowlet.class);
        userGroupMemberFlowlet.edit(groupMember, true);
    }
});

final Button removeButton = getSite().getButton("remove");
childListButtonLayout.addComponent(removeButton);
removeButton.addClickListener(new ClickListener() {
    /** Serial version UID. */
    private static final long serialVersionUID = 1L;

    @Override
    public void buttonClick(final ClickEvent event) {
        childContainer.removeItem(childGrid.getSelectedItemId());
        childContainer.commit();
    }
});
```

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

## Examples

* [GroupFlowlet.java](https://github.com/tlaukkan/vaadin-sitekit/blob/master/vaadin-sitekit/src/main/java/org/vaadin/addons/sitekit/viewlet/administrator/group/GroupFlowlet.java)