# MenuSub
This class represents a dropdown list element in the navbar.

## Properties 

### DropdownLabel _(string)_
This is the display text for the dropdown menu.

### Access _(string)_
The access modifier for the dropdown. If this does not match the userAccess argument provided in the Render method, then the dropdown list and all of its links will not render.

### Links (List\<[[MenuSubLink|MenuSubLink]]\>
This is the list of [[MenuSubLink|MenuSubLink]] objects that will be rendered as links in the dropdown.

## Methods
### Render(string userAccess) _returns string_
Method to generate the html for this MenuSub and all the [[MenuSubLink|MenuSubLink]] items in the Links property. The userAccess is the current user's access level and will be checked against the Access property of each component.

### Render() _returns string_
This method is an overload of the Render method that uses the default userAccess. It is not called by any other methods and is therefore only for users that wish to specifically generate the html for the MenuSub outside of the Menu's Render method.