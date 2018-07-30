# Consider a builder when faced with many constructor parameters
Static factories and constructors share a limitation: they do not scale well to large numbers of optional parameters.

1. Traditionally programmers use telescoping constructor pattern. [Example code](https://github.com/alperenp/Effective-Java/blob/master/Chapter2Item2/src/NutritionFacts/NutritionFacts1.java)

In short, telescoping constructor pattern works, but it is hard to write client code when there are many parameters, and harder still to read it.

2. JavaBeans Pattern is another alternative to use. [Example code](https://github.com/alperenp/Effective-Java/blob/master/Chapter2Item2/src/NutritionFacts/NutritionFacts2.java)

This pattern has none of disadvantages of telescoping pattern however it may be longer to set values. Unfortunately has serious disadvantages: (i) may be in an inconsistent state partway through its construction, (ii) precludes the possibility of making a class immutable

3. Builder pattern eliminates all disadvantages mentioned above.Instead of making the desired object directly, the client calls a constructor (or static factory) with all of the required parameters and gets a builder object. [Example code](https://github.com/alperenp/Effective-Java/blob/master/Chapter2Item2/src/NutritionFacts/NutritionFacts3.java). This client code is easy to write and read.

The Builder pattern is well suited to class hierarchies. [Example code](https://github.com/alperenp/Effective-Java/tree/master/Chapter2Item2/src/Pizza)