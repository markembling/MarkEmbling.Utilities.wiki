#### GetDescription

    enumValue.GetDescription()

Get the description (from a `System.ComponentModel.DescriptionAttribute`) for the enumeration member. If the member has no description attribute, the raw name of the member is returned.

#### GetNumericValue

    enumValue.GetNumericValue()

Get the underlying numeric value of an enumeration member. Effectively a more explicit version of casting to `int` for the majority of enums.

