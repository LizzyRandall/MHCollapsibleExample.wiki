ExampleSubclassFilterViewController is the ThisIsAReallyLongNameForASubclass example controller.

Requirements for a subclass to actually show data and function:
* Populate managerArray with MHCollapsibleViewManagers
* Dismiss modal on buttonTapped for save button

This shows how the data can be setup and how to successfully subclass the FilterViewController as is.

`(void)createManagersAndPopulateData` is an empty method on FilterViewController but this can be subclassed and is a good title for what the method should do.

A subclassed FilterViewController can populate its managerArray. This example shows labels, surveys and interactions.

Surveys are the complicated piece since they make a hierarchy in the UI such as:

Surveys

Survey 1

Survey Question 1 - each with modal interaction/data

Survey Question 2 - each with modal interaction/data

Survey 2
..

This example uses methods to return hard coded data for each array
'self.returnGuestbookArray..self.returnEngelsScaleArray..self.returnInternationalStudentsArray`

With the data implemented, see the buttonTapped method code

    (void)buttonTapped:(UIBarButtonItem *)sender{
    
    [super buttonTapped:sender];
    
    if(!self.modalCurrentlyShown && [sender.title isEqualToString:@"Save"]){
        
        [self dismissViewControllerAnimated:YES completion:nil];
    }
The dismissing of the view controller itself is left up to the subclass so that the subclass can do more with the filtered data. If the dismissing was up to the filterviewcontroller, it could dismiss before notifications are sent out, etc. on the subclass and the subclass would have to override the buttonTapped method and rewrite it, not the best. This is why dismissing itself is up to the subclass.


