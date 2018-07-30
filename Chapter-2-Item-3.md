# Enforce the singleton property with a private constructor or an enum type
A _singleton_ is a class that is instantinated exactly once.
Making a class a singleton can make it difficult to test its clients because it's impossible to substitude a mock implemantation for a singleton unless it implements an interface that serves as its type.

## 1. Way: Member is a final field [Example code](https://github.com/alperenp/Effective-Java/blob/master/Chapter2Item3/src/singer/Elvis1.java)

Lack of public or protected constructor guarantees a 'monoelvistic' universe. Only one ceveat to this approach to change this, a privileges client can invoke the private constructor reflectively (Item 65) with the aid of `AccessibleObject.setAccessable` method. **To defend against it, modify constructor to make it throw an exception if it's asked to create a second instance.**

The main advantage of public field approach is that the API makes it clear that the class is singleton: public static field is final => always contain same reference. Second advantage is it is simpler.

## 2. Way: static factory [Example code](https://github.com/alperenp/Effective-Java/blob/master/Chapter2Item3/src/singer/Elvis2.java)
All calls to `Elvis.getInstance` return the same object reference (with same ceveat in way 1)

Advantage of static factory approach is it gives you the flexibility to change your mind about whether class is a singleton without changing its API. Second advantage is, you can write generic singleton factory if your application requires it (Item 30). Final advantage is method reference can be used as supplier, for example `Elvis::instance` is a `Supplier<Elvis>`. Unless one of those advantages is relevant, public field approach (way 1) is preferable.

Note: To make a singleton class that uses either of these approaches serializable (Chapter 12), it is not merely sufficient to add `implements Serializable` to its decleration. To maintain singleton guarantee, declare all instance fields as `transient `and provide `readResolve` method (Item 89). <link here>

## 3. Way: implement a singleton is to declare a single element enum [Example code](https://github.com/alperenp/Effective-Java/blob/master/Chapter2Item3/src/singer/Elvis3.java)
Similar to public field approach (way 1) but more concise, provides serialization machinery for free and provides an ironclad guarantee against multiple instantiation, even in the face of sophisticated serialization or reflection attacks.

Note: Single element enum type is often the best way to implement a singleton. However you cannot use this approach if your singleton must extend superclass other than `Enum`


