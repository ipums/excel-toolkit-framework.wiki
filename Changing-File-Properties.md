These are instructions for setting the file properties of your Excel toolkit.
They are based on [instructions][] published by Chip Pearson.

[instructions]: http://www.cpearson.com/excel/createaddin.aspx


## Make the Add-In Visible

Rename the toolkit's development edition, replacing the `DEV` in its filename
with `NO-LOAD`.

  [[img/file-props/01_rename-as-NO-LOAD.png]]

The `NO-LOAD` marker will instruct the toolkit's bootstrap module to not load
any other modules when this edition is opened with macros enabled.
Macros have to be enabled in order for these instructions to work.
But because the toolkit must be saved after its file properties are changed,
we still need the toolkit's development edition to only contain the bootstrap
module.

Open this edition, and enable macros when prompted by Excel. 

  [[img/file-props/02_open-NO-LOAD.png]]

Open the Visual Basic Editor (VBE).
Your toolkit will be shown in the VBE.

  [[img/file-props/03_open-VBE.png]]

Open the VBE's Intermediate Window, and enter the statement shown below to
print the toolkit's Name and IsAddIn properties.

  [[img/file-props/04_name-and-IsAddIn.png]]

Set the toolkit's IsAddIn property to False.

  [[img/file-props/05_IsAddIn-False.png]]

Your toolkit is now displayed in the main Excel window.

  [[img/file-props/06_xlam-visible.png]]


## Modify the Toolkit's File Properties

In the main Excel application window, select the File menu to see the Backstage
view.
In that view, select the Info tab to display the toolkit's file properties
(on the right).

  [[img/file-props/07_File-Info.png]]

Scroll down to the bottom to expose the __Show All Properties__ text in the
lower right of the Info tab.

  [[img/file-props/08_show-all-props.png]]

Click the text to expose all the file properties, which will display the
Comments property near the top.
This property has the descriptive text that's displayed in Windows Explorer
when the cursor is positioned on the toolkit file.

  [[img/file-props/09_all-props.png]]

To edit the file's Title property, click on the property's text value.

  [[img/file-props/10_set-title.png]]

Set the file's Comments property by also clicking and editing its value.

  [[img/file-props/11_set-comments.png]]

To set the the Author property, __RIGHT__-click it to open its pop-up context
menu.
In the menu, select "Edit Property".

  [[img/file-props/12_edit-author.png]]

In the "Edit person" dialog box, enter your organization's name.

  [[img/file-props/13_edit-person.png]]

This is an example of how the Properties should appear after you've edited
the necessary values.

  [[img/file-props/14_all-props-set.png]]


## Save the Changes

Back in the VBE's Intermediate Window, set the toolkit's IsAddIn property to
its original value (`True`).

  [[img/file-props/15_IsAddIn-True.png]]

After restoring that property, note that the __Save__ button is disabled in
the main Excel window.

  [[img/file-props/16_save-disabled.png]]

So save the toolkit from the VB Editor.

  [[img/file-props/17_save-in-VBE.png]]

Exit the VB editor, and then exit Excel.
The updated properties should now appear in the pop-up info box for the
toolkit file in Windows Explorer.

  [[img/file-props/18_new-props.png]]

And finally, change the `NO-LOAD` marker in the toolkit's file name back to
`DEV`.

  [[img/file-props/19_rename-as-DEV.png]]
