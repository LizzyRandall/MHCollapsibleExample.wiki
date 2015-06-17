MHFilterLabel is a class to represent the following:

The corresponding data for a child cell under the MHCollapsibleSection header, so the text displayed in the cell, the type of cell interactions and keeping track of whether the cell has been selected or not.

The modals require more data to be kept for this hierarchy entity, a good example is survey questions need survey answers. Those answers are in the following data pieces:

Results Array - this is an array of booleans to say the cell/text area/picker has been selected or not. This determines what the user sees the next time when they bring up a modal since data can be saved or canceled.

Mutable Results Array - this is also an array of booleans, the size/indexes are the same as results. This is what the user actually "interacts" with, so when a cell/picker/text field is selected, this array gets updated. The `saveChanges` method actually makes result a copy of the mutable results.

Result Keys Array - this is the actual text for the tableview/picker/text field. This array also matches the length/indexing of the other two arrays. The text area puts its permanent value after a save in this array (just one value) and this is only used to see the data for a tableview or picker.

Depending on the type there are some specific pieces only used by that type.

Picker type - currentPickedRow and previousPickedRow are for keeping track of what row should be focused on when the user brings up the modal
TextField - currentText and placeHolderText are specifically for the textfield type. currentText operates like the mutable results but it is text instead of boolean. placeHolderText is what shows up if there is no text typed by the user, good for description on what the user should do

All types use the result keys/mutable results/results combo but the tableView/"CheckList" type is what has multiple values for those arrays. The mutableresults array is what gets looped and shown the user. A cancel makes results override mutableresults while a save makes results set as mutableresults.

Notable methods:

`(NSString*)getDescription`
Returns the results currently for that label, i.e. what user selected before. This shows on the detail text on the cell.

`(NSArray*)returnSelectedArray`
Used by Manager to get the actual selected records to package them.

`(void)toggleCheckedValueForRow:(NSUInteger)row`
Toggles checkmark for CheckList type and toggles which row is selected for picker type

`clearMutableResults versus clearSelectedResults`
clearSelectedResults actually calls clearMutableResults but for certain types, other updates need to happen. clearMutableResults is exposed so the section can just clear the mutable results without changing modal information, which isn't needed for a full clear

`(void)clearAndSaveChanges`
This is a hard clear, meaning, mutableResults is completely cleared and then results is set as that copy
