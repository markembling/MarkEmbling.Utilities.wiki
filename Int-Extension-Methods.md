#### ToOrdinal

    exampleInt.ToOrdinal();
    exampleInt.ToOrdinal("000");

Gets a string ordinal representation of the number (e.g. `4` becomes `4th`).

Optionally a format for the numeric portion can be provided and the ordinal suffix is always appended to that. Where a format is not provided, whatever the standard representation for that system and locale (i.e. that which is given by `.ToString()`) is used. This should be used with care because otherwise, as with the above example ("004th"), results may confuse users' expectations.

#### GetOrdinalSuffix

    exampleInt.GetOrdinalSuffix()

Gets the appropriate ordinal suffix for the given number. E.g. "st" for 1, "nd" for 2, "rd" for 3, "th" for 4, and so on.