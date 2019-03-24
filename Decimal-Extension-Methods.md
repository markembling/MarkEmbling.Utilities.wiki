#### ToInt

    exampleDecimal.ToInt(ToIntMethod.IgnoreFraction);
    exampleDecimal.ToInt(ToIntMethod.Round);

Get an integer representation of the `decimal` value.

The method used to calculate the correct integer is defined by the ToIntMethod value provided:

* **`IgnoreFraction`**  
  The part after the decimal place is discarded (i.e `1.2` or `1.9` both would become `1`).
* **`Round`**  
  The number is rounded according to the usual rounding rules (`1.2` would become `1`, `1.9` would become `2`).