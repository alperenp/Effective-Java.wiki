# Consider Static Factory methods instead of constructors

## Advantages:
1. Unlike Constructors, they have names
2. Unlike Constructors, they are not required to create a new object each time they've invoked
3. Unlike Constructors, they can return an object of any type of their return type
4. The `class `of the returned object can vary from call to call as a function of the input parameters
5. Class of the returned object need not exist when the class containing the method is written

## Disadvantages:
1. Classes without public or protected constructors cannot be subclassed
2. They are hard for programmers to find

### Examples:
*  **from:** A type-conversation method that takes a single parameter and returns a corresponding instance of this type.

`Date d = Date.from(instant);`

*  **of:** An Aggregation method that takes multiple parameters and returns an instance of this type that incorporates them.

`Set<Rank> faceCards = EnumSet.of(JACK, QUEEN, KING);`

*  **instance** or **getInstance:** Returns an instance that is described by its parameter (if any) but cannot be said to have same value.

`StackWalker luke = StackWalker.getInstance(options);`

* **create** or **newInstance:** Like instance or getInstance, except that the method guarantees that each call returns a new instance.

`Object newArrray = Array.newInstance(classObject, arrayLen);`

* **getType:** Like getInstance, but used if the factory method is in a different class. Type is the type of object returned by the factory method.

`FileStore fs = Files.getFileStore(path);`

* **newType:** Like newInstance, but used if the factory method is in a different class. Type is the type of object returned by the factory method.

`BufferedReader br = Files.newBufferedReader(path);`

* **type:** A concise alternative to getType and newType

`List<Compliant> litany = Collections.list(legacyLitany);`
