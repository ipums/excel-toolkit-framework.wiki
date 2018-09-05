Modifications to the core components of your Excel toolkit are done in 3 phases:

1.  [[Prepare for the Changes  |Making Core Changes#prepare-for-the-changes]]
2.  [[Make the Specific Changes|Making Core Changes#make-the-specific-changes]]
3.  [[Save the Changes         |Making Core Changes#save-the-changes]]


## Prepare for the Changes

Rename the toolkit's development edition, replacing the `DEV` in its filename
with `NO-LOAD`.

  [[img/core-mods/1A_rename-as-NO-LOAD.png]]

The `NO-LOAD` marker will instruct the toolkit's bootstrap module to not load
any other modules when this edition is opened with macros enabled.
Macros have to be enabled in order for the core modifications to work.
But because the toolkit must be saved after those changes are completed,
we still need the toolkit's development edition to only contain the bootstrap
module.

Open this edition, and enable macros when prompted by Excel. 

  [[img/core-mods/1B_open-NO-LOAD.png]]

Open the Visual Basic Editor (VBE).
Your toolkit will be shown in the VBE.

  [[img/core-mods/1C_open-VBE.png]]

You are now ready to make the specific core changes as needed.


## Make the Specific Changes

The instructions for this phase depends upon what core components you need to
modify:

*  [[Changing File Properties]]
*  [[Updating Core Modules|Updating Your Toolkit#updating-core-modules]]


## Save the Changes

After modifying the toolkit's core components, you need to save the toolkit
from the VB Editor.

  [[img/file-props/17_save-in-VBE.png]]

Exit the VB editor, and then exit Excel.

Change the `NO-LOAD` marker in the toolkit's file name back to `DEV`.

  [[img/core-mods/3A_rename-as-DEV.png]]

And finally, commit the changed files to version control.
