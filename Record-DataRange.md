This record implementing value ranges has two instance variables:

* **minValue**, which is the minimal admitted value.

* **maxValue**, which is the maximal admitted value.
 
The record offers the public instance method **apply**, which maps a given value to a value in the admitted range, which coincides either with the value itself, if it is already in the range, or with the closest bound, otherwise.

The record offers another public static method **apply**, which applies the previous instance method **apply**, component by component, to a given array of values and a given array of data ranges.
