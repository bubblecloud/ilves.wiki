This guide describes how to program user friendly forms using ValidatorEditor class.

ValidatingEditor fields are created based on FieldDescriptors. See [[Grid Programming Guide]] for details about FieldDescriptors.

ValidatingEditor can be constructed by giving the constructor list of FieldDescriptors:
```
groupEditor = new ValidatingEditor(SiteFields.getFieldDescriptors(Group.class));
groupEditor.setCaption("Group");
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