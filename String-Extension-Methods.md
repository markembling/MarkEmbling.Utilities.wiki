#### EqualsWithoutCase

    exampleString.EqualsWithoutCase("another string");

See if the string is equal to the other given string, ignoring upper/lower-case variations.

#### First

    var firstCharStr = exampleString.First();
    var firstThreeChars = exampleString.First(3);

Get a string containing just the first character of the original string, or get a string containing the first N characters of the original string.

#### Last

    var lastCharStr = exampleString.Last();
    var lastThreeChars = exampleString.Last(3);

Get a string containing just the last character of the original string, or get a string containing the last N characters of the original string.

#### Truncate

    var short = exampleString.Truncate(10);
    var withSuffix = exampleString.Truncate(10, "...");

Get a truncated version of the string with the given length. If provided, the returned string will have the given suffix, and this will be factored into the truncation.

#### TruncateOnCharacters

    var cutOnSpace = exampleString.TruncateOnCharacters(30, new[] {' '});
    var cutOnSpaceWithSuffix = exampleString.TruncateOnCharacters(30, "...", new[] {' '});

Get a string truncated just before the last instance of any of the provided characters (in this case, a space) which fits within the given length limit. If provided, the returned string will have the given suffix, and this will be factored into the truncation.

#### TruncateOnWhitespace

    var cutOnSpace = exampleString.TruncateOnWhitespace(30);
    var cutOnSpaceWithSuffix = exampleString.TruncateOnWhitespace(30, "...");

Get a string truncated just before the last instance of any whitespace character which fits within the given length limit. If provided, the returned string will have the given suffix, and this will be factored into the truncation.

#### ContainsAny

    exampleString.ContainsAny("a");
    exampleString.ContainsAny("lorum", "ipsum");

Returns true if the string contains any instances of any of the given strings.

#### Hash

    exampleString.Hash(SHA256.Create());
    exampleString.Hash(SHA512.Create(), Encoding.UTF8);

Returns a hexadecimal string representation of a hashed version of the given string using the provided hashing algorithm and, optionally, character encoding. If not specified, the default encoding is UTF-8.
