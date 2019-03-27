A number of extension methods for various types which make working with numeric ranges easy.

#### RangeStringToTuples (string)

    "1-4,6,8,10-12".RangeStringToTuples();
    // Returns tuples: (1,4), (6,6), (8,8), (10,12)

Takes a string describing a range or collection of ranges and returns a collection of tuples which represent the range(s).

#### ToRangeTuples (IEnumerable\<int>)

    var numbers = new List<int> { 1,2,3,4,8,10,11,12 };
    numbers.ToRangeTuples();
    // Returns tuples: (1,4), (6,6), (8,8), (10,12)

Converts a collection of integers into a collection of tuples representing the range(s) covered by the integers.

#### NormaliseTuples (IEnumerable\<Tuple\<int, int>>)

    var ranges = new List<int> {
        Tuple.Create(1,1),
        Tuple.Create(2,2),
        Tuple.Create(3,3),
        Tuple.Create(10,15)
    };
    ranges.NormaliseRanges();
    // Returns tuples: (1,3), (10,15)

Normalise a collection range tuples to ensure the most succinct representation is used. Duplicates will also be removed.

#### RangeTupleToString (Tuple\<int, int>)

    Tuple.Create(1,3).RangeTupleToString();  // returns "1-3"
    Tuple.Create(1,1).RangeTupleToString();  // returns "1"

Returns a friendly string representation of a range tuple.

#### RangeTuplesToString (IEnumerable\<Tuple\<int, int>)

    var ranges = new List<int> {
        Tuple.Create(1,1),
        Tuple.Create(2,2),
        Tuple.Create(3,3),
        Tuple.Create(10,15)
    };
    ranges.RangeTuplesToString();
    // Returns "1,2,3,10-15"

Returns a friendly string representation of a collection of range tuples.

#### RangeTupleToInts (Tuple\<int, int>)

    Tuple.Create(1,3).RangeTupleToInts();  // returns [1,2,3]
    Tuple.Create(1,1).RangeTupleToInts();  // returns [1]

Returns a list of integers defined by a range tuple.

#### RangeTuplesToInts (IEnumerable\<Tuple\<int, int>)

    var ranges = new List<int> {
        Tuple.Create(1,1),
        Tuple.Create(2,2),
        Tuple.Create(3,3),
        Tuple.Create(10,15)
    };
    ranges.RangeTuplesToInts();
    // Returns [1,2,3,10,11,12,13,14,15]

Converts a collection of range tuples into a collection of integers contained in the ranges.