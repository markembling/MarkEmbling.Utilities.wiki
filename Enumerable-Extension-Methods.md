#### Shuffle

    var shuffled = exampleEnumerable.Shuffle();

    var random = new Random();
    var shuffled = exampleEnumerable.Shuffle(random);

Returns a shuffled version of the given `IEnumerable`.

**Note:** this method internally uses `.ToList` and therefore will trigger any deferred Linq execution.

The optional argument takes an instance of `System.Random` so calling code may manage this itself. If none is provided, a new one will be created and used at time of calling.