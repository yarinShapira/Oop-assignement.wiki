### Function_GUI class methods:

* itFromFile - Read a new collection of functions from a file using scanner.
* saveToFile - Write a new collection of functions to a file.
* drawFunctions - Draws all the functions in the collection in a GUI window.
* drawFunctions(String json_file) - Draws all the functions in the collection in a GUI window using the given JSON file using external Gson.jar and StdDraw for drawing.


### Collections methods
note: these methods are implements from LinkedList(Collection C) class in Java.

* size - Returns the number of elements in this list.
* isEmpty -Returns true if this list contains no elements.
* contains -Returns true if this list contains the specified element
* iterator - Create an iterator over the elements in the list.
* toArray - Create an array contains all of the elements in the list (from the first to the last element).
* add - adding a new element to the end of the list.
* remove - This function removes a single object from the collection. If the collection has changed after the process, the function returns true, if the collection didn't change, the function returns false.
* containsAll - Returns true if the Collection is containing all of the elements of the specified collection.
* addAll - Appends all of the elements in the specified collection to the end of this list, in the order that they are returned by the specified collection's Iterator
* removeAll - Remove all of the elements on the collections that are contained in the specified collection.
* retainAll - Retains only the elements in the list that are contained in the specified collection.
* clear - Removes all of the elemets from the list.

note: You will not be able to find tests for these methods for the reason that they belong to LinkedList class in Java. 