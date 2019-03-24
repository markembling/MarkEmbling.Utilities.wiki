#### ToInt

    exampleDouble.ToInt(ToIntMethod.IgnoreFraction);
    exampleDouble.ToInt(ToIntMethod.Round);

Get an integer representation of the `double` value.

The method used to calculate the correct integer is defined by the ToIntMethod value provided:

* **`IgnoreFraction`**  
  The part after the decimal place is discarded (i.e `1.2` or `1.9` both would become `1`).
* **`Round`**  
  The number is rounded according to the usual rounding rules (`1.2` would become `1`, `1.9` would become `2`).

#### Equivalent

    bool isEquivalent = exampleDouble.Equivalent(1.5555, 0.001);

Determine if the number is equivalent to the other number provided, according to our chosen level of precision. The `precision` argument is a number which, if the difference between the two values is equal or smaller, the numbers are considered equivalent.