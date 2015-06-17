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
