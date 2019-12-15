### This class represents a list of Monoms, defined by the structure: a1 * x^b1+a2 * x^b2+…+an * x^bn. 

***

**Polynom class methods:**

* Create an empty polynom.
* initFromString- Create polynom object by type the polynom as a string.
* area – Calculate the area between two point of the polynom in epsilon steps.
* Add monom to polynom
* multiply polynom by monom. 
* multiply polynom by other polynom. 
* Sub and add between two polynoms.
* Derivative- The derivative of the polynomial.
* is-zero (return true if the polynom equal to zero).
* copy (deep copy of the polynom to a new one).
* iterator (return monoms iterator of the polynom).
* f- Calculate the polynomial value at point x.
* equals (return true if two polynoms are the same).
* find the root and area (compute Riemann's integral) functions.
* toString- returns a string (of the polynom).