# IMenuItem
This interface is essentially to allow the [[MenuLink|MenuLink]] and [[MenuSub|MenuSub]] to both be included in the MenuItems List inside the Menu class.

## Methods

### Render(string userAccess) _returns string_
Method to generate the html for the IMenuItem. The userAccess is the current user's access level and will be checked against the Access property of the component (and any child elements of the component)

### Render() _returns string_
This method is an overload of the Render method that uses the default userAccess. It is not called by any other methods and is therefore only for users that wish to specifically generate the html for the IMenuItem outside of the [[Menu|Menu]]'s Render method.