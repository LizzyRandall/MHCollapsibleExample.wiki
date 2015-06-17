MHTableViewCell is a subclass of UITableViewCell. It keeps track of its look based on a toggle for default and clicked. 

The default/click variables are:
UIViews for accessoryView
UITableViewCellSelectionStyle
UITableViewCellAccessoryType
UIColor for textLabel on the cell

`setCellDefaultsWithAccessory:(UITableViewCellAccessoryType)accessory style:(UITableViewCellSelectionStyle)style labelColor:(UIColor*)color accessoryView:(UIView*)view`
`setCellClickedWithAccessory:(UITableViewCellAccessoryType)accessory style:(UITableViewCellSelectionStyle)style labelColor:(UIColor*)color accessoryView:(UIView*)view`
These methods are setting the cells look for the toggling

`(void)changeCellStateWithToggle:(BOOL)toggle`
Based on "toggle" the current cell's look will change to default or clicked
