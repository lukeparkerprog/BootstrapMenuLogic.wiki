# MenuLink
This class represents a link element in the navbar (but not a link inside a dropdown menu of the navbar, see [[MenuSubLink|MenuSubLink]] if this is what you are looking for)

## Properties

### Action _(string)_
This is the action associated with this link. eg: `www.example.com/controller/action`

### Controller _(string)_
This is the controller associated with this link. eg: `www.example.com/controller/action`

### LinkText _(string)_
The text to be displayed for this link.

### Access _(string)_
The access level for this link.

## Methods

### Render(string userAccess) _returns string_
Method to generate the html for this MenuLink. The userAccess is the current user's access level and will be checked against the Access property of the component.

### Render() _returns string_
This method is an overload of the Render method that uses the default userAccess. It is not called by any other methods and is therefore only for users that wish to specifically generate the html for the MenuLink outside of the Menu's Render method.