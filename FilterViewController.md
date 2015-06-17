FilterViewController (probably pending title to MHFilterViewController) is a view controller that interacts with the MHCollapsibleViewManager and its MHCollapsibleSections.

This controller is meant to be subclassed so that MissionHub can have it's own controller handling API calls, etc. while the base class functions interact with the other classes.

It handles the following:
* Creating temporary view controllers that are modals or "half modal". Half modal is really a child view controller that animates to half the page. This is for the uipicker and textfield types.
* Handles the button interactions for the filterviewcontroller tableview itself and the clear button for both itself and the modals it creates.
* It has generic methods above to do this so that if it is subclassed, the look and settings for the modals can be changed easily
* It stores an array of MHCollapsibleViewManagers and based on selected cells or cells that are showing, corresponding methods are called for that specific manager (based on row in tableview)

What it will be doing in MissionHub:
In MH, the subclass will be connecting to the API to get the actual data to pass to the managers and to send the actual data to the peoplelist (main contact page in MissionHub)

Notable Methods:
`(IBAction)buttonTapped:(UIBarButtonItem*)sender`
For controller created in storyboard (or not) this is the method to connect the Clear, Save and Cancel buttons to. The Filter Package from the managers are saved when the button "save" is pressed. This method would most likely need to be subclass (calling parent first) and then the filterviewcontroller can parse the PackagedFilter to whatever the MissionHub API needs.

`- (void)createModalWithType:(CRUCellViewInteractionType)cellType section:(MHCollapsibleSection *)section rowPath:(NSIndexPath *)rowPath`
This is the delegate method that can be implemented for the Manager, it must be implemented if the type of data needs modals for user to interact with.

`(void)setButtonsAndColorWithController:(UIViewController*)viewController bgColor:(UIColor*)bgColor
                                  cancel:(UIBarButtonItem*)cancel save:(UIBarButtonItem*)save clear:(UIBarButtonItem*)clear`
Generic method to pass a view controller to and set the navigationItems to the cancel, save and clear button.

`(void)setSettingsForNavWithController:(UINavigationController*)navigationController cgSize:(CGSize)size offSet:(CGPoint)offset`
Generic method to set navigationController settings for a "half modal"

`void)bringUpHalfModalWithController:(UINavigationController*)navigationController cgSize:(CGSize)size offSet:(CGPoint)offset`
`(void)removeHalfModalWithController:(UINavigationController*)navigationController cgSize:(CGSize)size offSet:(CGPoint)offset`
These two methods are used for bringing up the half modal and removing it. The placement of the overlay and the view controller are based on the GCPoint for the offset. This is normall the tableView content offset.

`save..cancel..clearChangesForCurrentSection`
These methods call the current sections corresponding method and deal with the current type accordingly (removing half modal or dismissing real modal). Save will refresh the row corresponding to the label (to show results user saved), the header row for that section (to instantly see # selected entity update) and the top row (applicable to hierarchy managers)

