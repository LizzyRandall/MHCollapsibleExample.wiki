MHCollapsibleSection is a class that got created mid way through the process so that the MHCollapsibleViewManager would not be so bulky. The code for collapsing/expanding was a simple piece that could be put in another class for sub sections due to a hierarchy.

MHCollapsibleSection is the ultimate delegate as it delegates for UIPickerViews, UITextFields and UITableViews. It also is the data source for UITableViews and UIPickerViews.
This is the interface definition:
`@interface MHCollapsibleSection : NSObject <UIPickerViewDelegate,
                                            UIPickerViewDataSource,
                                            UITextFieldDelegate,
                                            UITableViewDelegate,
                                            UITableViewDataSource>`

The FilterViewController gets notified by the MHCollapsibleViewManager to create a modal, it will create the viewcontroller and then assign the section as the delegate/data source depending on the type.

Other than handling the delegate methods for the modal types, it also has an array of MHFilterLabels. These labels correspond to the cells shown in the UI under the header cell, so Survey Questions under Survey.

The MHCollapsibleSection shares a few design features with the manager:
* Idenfitiers - the section has a plural and single identifier like the manager
* ToggleCollapse code - the code piece that actually expands/collapses rows by deleting/inserting in tableview is very similar to the manager
* Expanded boolean - both manager and section have a boolean corresponding if they are expanded or collapsed

Notable methods:

`- (void)setSelectedIdentifierWithSingleIdentifier:(NSString *)singleIdentifier pluralIdentifier:(NSString*)pluralIdentifier`

The manager calls this method for each section to set a plural and single Idenfitier. They would include a adverb(?) and the entity. Ex: "selected labels"

`(void)setCurrentModalIndexWithRow:(NSUInteger)row`
This method is to set the current modal index, the section will use this when interacting with the delegate methods for pickers/textfields/tableviews. For a Textbox kind (textfield) the results array gets initialized since it doesn't get set by the filterviewcontroller unless the filterviewcontroller is sub classed to do that. There could certainly be a value in the text field before the user even selects one, this would be the case for a filter already loaded, user going back to the filter they set previously.

`(NSUInteger)countOneSelectedRowForSubtitleText`
This method does not count all selected rows, just the minimal "At least one" is selected in the filterdata for the MHCollapsibleSection. The filters are looped through and the loop stops when it hits a selected record. This is called by the manager only for each section. Manager example: 3 Surveys selected, while multiple questions could be selected for each survey.

`(NSUInteger)selectedCountForSubTitleText`
This is the actual text shown for the section, ex # selected questions, this does not pertain to the MHFilterLabel results, so if the user selected multiple results from a modal, that number does not show in the section or on the cells. Instead, the results of what they picked show in the cell.

`saveChanges, clearSections, cancelChanges`
These methods are called from the FilterViewController whenever a modal is interacted with for specific buttons. The section then selects the current MHFilterLabel (currentModalIndex in array) and performs the corresponding methods explained in the MHFilterLabel page.

`(void)toggleCollapse: (UITableView*)tableView indexPath:(NSIndexPath*)indexPath`
This is quite similar to the manager toggleCollapse method but the section does not need to notify anything that it did collapse, it simply deletes and inserts based on its current range. This range is modified by the manager with method `resetRangeWithNum`

