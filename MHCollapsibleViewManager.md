This class drives collapsing/expanding functionality for itself and an array of MHFilterSections. 

Important methods:

`(void)setDataWithFilterNames:(NSArray*)filterNames headerTitles:(NSArray*)headerTitles` - This method can take a double array (array of arrays) or single array for filterNames. If the double array contains only one array it treats the setup the same as a single array, which means a non-hierarchy manager.

Example Arrays:
Single array of MHFilterLabels - [ Freshman Label, Sophomore Label..]

Double array/array of array of MHFilter Labels [ \[Survey Question Label, Survey Question Label, Survey Question Label\], [Survey Question Label, Survey Question Label]. This would correspond as an array of surveys, each with their own survey question arrays full of labels.

Double array/array of MHFilterLabels (only one array) [\[Interaction Label, Interaction Label\]] This would correspond to one interaction with labels such as Personal Evangelism, etc. and is treated like the single array

A non-hierarchy manager means the manager does not care to collapse/expand, the single section in its section array keeps track of itself. 
An example of this would be Labels
Labels -> MHFilter Section
* Freshman
* Sophomore

A hierarchy manager means the manager itself will keep track of it's top row and expand/collapse the sections underneath. The children of the hierarchy manager would collapse/expand themselves as well.
An example of this is the following:
* Surveys - hierarchy manager
*    Survey Question - MHfilterSection, array index 1 - collapses/expands itself
*     Survey Answer - index 1 of Section array of MHFilterLabels
*     Survey Answer - index 2 of Section array of MHFilterLabels
*    Survey Question - MHfilterSection, array index 2 - collapses/expands itself

`- (void)setTextIdentifierAndIndexWithSingleIdentifier:(NSString *)singleIdentifier pluralIdentifier:(NSString*)pluralIdentifier managerIndex:(NSUInteger)managerIndex`

The identifiers are for the text shown on the collapsing/expanding cells such as  1 selected label. "selected label" is a string itself so that different languages that switch the kind of text around could override the Localizable.string file. There is a plural and singleIdentifier for this very reason, once there are more than one selected entities, the text will change to plural.

`- (MHTableViewCell*)createCellWithtableView:(UITableView*)tableView interactionType:(CRUCellViewInteractionType)type checked:(BOOL)checked`

This method was created the set the "defaults" for a MHTableViewCell. MHTableViewCell has default accessoryView and a clicked accessoryView. This gives the look for the expanding/collapsing with the arrow up and down and the look for a cell that allows one selection (checking Freshman)

`-(MHTableViewCell*)returnCellWithIndex:(NSIndexPath*)indexPath tableView:(UITableView*)tableView`

The viewcontroller for the filter modal will call this on the specific manager to get the cell for the tableView delegate. The manager loops through the MHCollapsibleSections and checks if the row is in one of those sections, if it is, it gets information such as the text, if it has been selected (changing cell look) and detail text. If the index row is 0 and its hierarchy, it returns information on itself instead to be sent to createCellWithtableView

`- (void)selectedRowAtIndexPath:(UITableView*)tableView indexPath:(NSIndexPath*)indexPath`
This method is what the filterviewcontroller modal will call when a cell has been selected. If the enum type for the cell is picker, checklist, or text box this means the MHFilterLabel has sub children (results array) so a modal would need to popup for the user to pick value(s). This is where the manager calls its delegate who handles the method `createModalWithType`
If the type of the cell is header or checktoggle (non modal types) then the sections are searched for the corresponding row and the collapsing piece is toggled/expanded for the headers and the checktoggle kinds are toggled (check appears on cell). Do note, a hierarchy manager will notify the rest of the sections **before** the section even collapses. This is so the rows will line up properly when createIndex gets called from the tableView delegation. The method that gets called to do this is `updateOtherSectionLocationsWithSection`

`- (void)toggleCollapse:(UITableView*)tableView indexPath:(NSIndexPath*)indexPath`
This method simply handles the deleting/inserting rows based on the sections it has, it first loops through the sections, checks if they are expanded, notifies the other sections and toggles the section. Then it deletes the rows.

`- (NSMutableArray*)returnPackagedFilter`
This method packages up the filter in a class called MHPackagedFilter. That class is pretty simple, it's a glorified Key/Value pair that has an array of its own key/value pairs. The separate class was created since there could be duplicate keys. NSDictionary does not allow for duplicate keys.
For example, the same question could have multiple answers the user wants to filter on:
How long have you been in America? 2+ years
How long have you been in America? 6 months

NSDictionary wouldn't do this and be an overkill since it would need an array of NSDictionarys to loop through.