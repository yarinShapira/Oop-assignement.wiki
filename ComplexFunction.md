### This class represents a complex function of type y=g(f1(x), f2(x)).
f1 and f2 are simple or complex functions and both y and x are real numbers.

***
**ComplexFunction class methods:**
* f – calculate the value of the complex function at specific point
* initFromString - Creating an new object for ComplexFunction from string.
* copy - Creating deep copy of the ComplexFunction to a new one.
* plus - Add to the complex function other function.
* mul - Multiply complex function by other function.
* max\min - Computes the maximum\minimum (respectively) over one complex_function and other function.
* comp - Wrap the Complex Function (cf) with other function (f1) w: this.cf(f1(x)).
* div - Divides the complex functionto other function.
* left - Returns the left side of the complex function - this side should always exists.
* right - Returns the right side of the complex function - this side might not exists.
* toString – Return a string of the ComplexFunction
* equals – Compare two complex functions and return true if they are equals.

** note: When we check if one complex function equals another complex function (mult (x, x) == plus (x ^ 2,0)
The answer will be false, meaning the functions are different. But we can see that they are equal.
The reason is that the project structure does not reduce a complex function to a normal function, the option is to compare the two functions according to the values ​​obtained by calculating y of each function at any point between minus infinite and infinite. Because this method is not workable on the computer, the equals function checks whether the functions is written the same or not.
We also wrote the method "equalsIn"- to test whether two complex functions are equal in the domain and in the amount of steps the user has insert.
