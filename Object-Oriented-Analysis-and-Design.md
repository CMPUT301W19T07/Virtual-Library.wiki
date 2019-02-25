The basics of the program, explained via a UML diagram.

_**[Click here to see the full version](https://github.com/CMPUT301W19T07/Virtual-Library/blob/master/doc/VL%20UML.png)**_

[[images/VL UML.png]]

### Additional Notes 
- Status is not part of book as it is used to store the books into separate categories in firebase.
- It is unknown if all views shall use recyclerview so only MainPage has one.
- It is currently unknown how the photographs are stored in firebase, so it has the placeholder "Photo" type has been used until it can be determined. 
- SearchString is composed of other Strings found in Book, so it has no inputs for the setter and merely just reads the other variables for information. 
- Type Camera (used in ISBN Scanner) is not a primitive type, but rather imported from an android library.