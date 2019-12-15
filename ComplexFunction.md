### This class represents a complex function of type y=g(f1(x), f2(x)).
f1 and f2 are simple or complex functions and both y and x are real numbers.

***
**ComplexFunction class methods:**

* f – calculate the value of the polynom at specific point
* equals – Compare polynom to an object and return true if both equals.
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
