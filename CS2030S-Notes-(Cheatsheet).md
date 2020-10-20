# Introduction 
Hello all! I was wildly confused about these topics when they were first introduced. Here are some resources that have helped me and I hope that they will be useful to you as well! This page comprises of topics covered up till recess week. 

***

# Get Started with Vim
- The [Unix 101: NUS SoC Workshop](https://nus-unix-workshop.github.io/2021-s1/) is very helpful.

***

# [Immutable Objects in Java](https://www.baeldung.com/java-immutable-object)
An immutable object is an object whose internal state remains constant after it has been entirely created. This means that the public API of an immutable object guarantees us that it will behave in the same way during its lifetime. An example of mutability (can change) is:
```java
String name = "i love cs2030?";
String newName = name.replace("?", "!");
```
In immutability, we shouldn't be able to change (set) the internal state of the object, we should only have read-only (get) methods. 

One way we can enforce immutability is by using the **final** keyword. Variables are mutable by default so by using the final keyword, the compiler will prevent us from changing the value of that variable. In CS2030, we have to use the final keyword when declaring immutable objects:
```java
class Student {
    private final String name;
    private final int age;
    // ...
}
```



***

# [OOP Principles](https://stackify.com/oops-concepts-in-java/) 
<details>
<summary>Abstraction</summary>

## What is it?
- Abstraction means using simple things to represent complexity. For example, we all know how to eat cordon bleu, but we don’t need to know how to cook it in order to enjoy it.
- In Java, abstraction means simple things like objects, classes, and variables represent more complex underlying code and data. This prevents the codes from repeating the same work multiple times. 

## How it works 
- Abstraction as an OOP concept in Java works by letting programmers create useful, reusable tools. 
- For instance, a class of variable might be a student. The class might specify that each student object shall have a name, faculty, year, and contact number. The objects, in this case, might be science students, art students, or computing students etc.

</details>


<details>
<summary>Encapsulation</summary>

## What is it?
This is the practice of keeping fields within a class private, then providing access to them via public methods. It’s a protective barrier that keeps the data and code safe within the class itself. This way, we can re-use objects like code components or variables without allowing open access to the data system-wide.

</details>


<details>
<summary>Inheritance</summary>

## What is it?
It lets programmers create new classes that share some of the attributes of existing classes. This lets us build on previous work without reinventing the wheel.

## How it works 
It works by letting a new class adopt the properties of another. We call the inheriting class a subclass or a child class. The original class is often called the parent. We use the keyword extends to define a new class that inherits properties from an old class.

</details>


<details>
<summary>Polymorphism</summary>

## What is it?
This Java OOP concept lets programmers use the same word to mean different things in different contexts. One form of polymorphism in Java is method overloading. That’s when different meanings are implied by the code itself. The other form is method overriding. That’s when the different meanings are implied by the values of the supplied variables. (More on overloading and overriding later)

</details>


***

# [SOLID Object-Oriented Design Principles](https://www.jrebel.com/blog/solid-principles-in-java)
<details>
<summary>Single Responsibility Principle</summary>
A class should have one, and only one, reason to change. This means that every class, or similar structure, should have only one job to do. Everything in the class should be related to that single purpose, not that your classes should only contain one method or property. 

</details>


<details>
<summary>Open Closed Principle</summary>
You should be able to extend a classes behavior, without modifying it. You should design your classes such that new functionalities can be added as new requirements are generated. Also, you shouldn't modify the developed classes except to correct bugs. 

Generally you achieve this by referring to abstractions for dependencies (i.e. abstract classes or interfaces) rather than concrete classes. Functionality can be added by creating new classes that implement the interfaces. 

</details>



<details>
<summary>Liskov Substitution Principle</summary>
All subclasses must, therefore, operate in the same manner as their base classes. The specific functionality of the subclass may be different but must conform to the expected behaviour of the base class. To be a true behavioural subtype, the subclass must not only implement the base class’s methods and properties, but also conform to its implied behaviour. In general, if a subtype of the supertype does something that the client of the supertype does not expect, then this is in violation of LSP. 

A typical example that violates LSP is a Square class that derives from a Rectangle class. The Square class always assumes that the width is equal with the height. If a Square object is used in a context where a Rectangle is expected, unexpected behaviour may occur because the dimensions of a Square cannot (or rather should not) be modified independently.

</details>



<details>
<summary>Interface Segregation Principle</summary>
Make fine grained interfaces that are client specific. The Interface Segregation Principle (ISP) states that clients should not be forced to depend upon interface members they do not use. 

</details>


<details>
<summary>Dependency Inversion Principle</summary>
Depend on abstractions, not on concretions. DIP also allows us to test things in isolation, details like database are plugins to our system. For example: 

```java
public interface Reader { 
    char getchar(); 
}

public interface Writer { 
    void putchar(char c);
}

class CharCopier {
    void copy(Reader reader, Writer writer) {
        // ...
    }
}

public Keyboard implements Reader { ... }
public Printer implements Writer { ... }
```

</details>

***


# [Overriding vs. Overloading in Java](https://www.programcreek.com/2009/02/overriding-and-overloading-in-java-with-examples/)
- Overloading occurs when two or more methods in **one class** have the same method but different parameters. 
- Overriding means having two methods with the same method name and parameters (i.e. method signature). One of the methods is in the **parent class** and the other is in the **child class**. Overriding allows a child class to have its own specific implementation of a method that is already provided in the parent class. (e.g. toString methods). 


***

# [Inheritance and Composition](https://www.tutorialspoint.com/difference-between-inheritance-and-composition-in-java)
- Inheritance is an "is-a" relationship while Composition is a "has-a". Relationship 

## Example of Inheritance

```java
class Animal {
    String name = "Peter";
}
class Cat extends Animal {
    String type = "Cat";
    // ...
}
```

## Example of Composition

```java
public class Student {
}
public class NUS {
    private final Student student;
    public NUS(Student student) {
        this.student = student;
    }
}
```

***

# [Access Modifiers](https://www.javatpoint.com/access-modifiers)
- **Private**: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.
- **Default**: The access level of a default modifier is only within the package (and class). It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.
- **Protected**: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.
- **Public**: The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

***

# Concrete Classes, Abstract Classes, and Interfaces 
The article on the [Difference Between Interface and Abstract Class](https://javapapers.com/core-java/abstract-and-interface-core-java-2/difference-between-a-java-interface-and-a-java-abstract-class/) is very helpful. 
In summary, the main difference is methods of a Java interface are implicitly abstract and cannot have implementations. A Java abstract class can have instance methods that implement a default behaviour. Also, variables declared in a Java interface is by default final. An abstract class may contain non-final variables.

Java interface should be implemented using keyword “implements”; A Java abstract class should be extended using the keyword “extends”. An interface can extend another Java interface only, an abstract class can extend another Java class and implement multiple Java interfaces. A Java class can implement multiple interfaces but it can extend only one abstract class.

Example of an Interface
```java
interface Animal {
    public String animalSound();
    public void sleep();
}
```

***


# Generics & Collections 
A generic type is a type with formal type parameters. e.g. 
```java
interface Collection<E> {
    // ...
}
```
A parameterised type is an instantiation of a generic type with actual type arguments. e.g. 
```java
Collection<String> coll = new LinkedList<String>();
```


[Why do we need generics?](https://www.baeldung.com/java-generics) Take these lines of codes for example: 
```java
List list = new LinkedList();    
list.add(new Integer(1)); 
Integer i = list.iterator().next();
```
The compiler will have an issue with the last line because it doesn't know what data type is returned. The compiler will require an explicit casting:
```java
Integer i = (Integer) list.iterator().next();
```
While the code above isn't wrong, the casting can be cumbersome because we already know that the data type in the list is an Integer. It would be a lot more efficient if programmers could express their intention of using specific types and the compiler can just handle checking the correctness of the type. This is where generics come into play. 
We can change the first line in the code above by adding a `<>` containing the type:
```java
List<Integer> list = new LinkedList<>();
```
Put simply, generics force type safety in Java. Without generics, various bugs may only be revealed in runtime. With generics, the compiler highlights issues in compile time itself, making your code more robust and easier to debug and test. In summary, [generics add stability to your code by making more of your bugs detectable at compile time](https://howtodoinjava.com/java/generics/complete-java-generics-tutorial/). 

<details>
<summary>Generic Classes or Interfaces</summary>

## What is it?

For example: 
```java
public class Entry<K, V> { 
    private K key;  
    private V value; 
 
    public Entry(K k, V v) {
        value = v;
        key = k;        
    }     
} 
```
To invoke the general class, we can do this for example: 
```java
Entry<Integer, String> myEntry = new Entry<Integer, String>(2, "two");
```
When harnessing the power of Java generics, you let the compiler do the checking work for you. for example: 
```java
List<String> names = new ArrayList<String>();
names.add("Megan");
names.add("Amy");
names.add(Boolean.FALSE); // compilation error!
```


</details>


<details>
<summary>Generic Methods</summary>

## What is it?
Generic methods are methods that can be called with arguments of different types. The compiler will ensure the correctness of whichever type is used. For example: 
```java
public <T> List<T> fromArrayToList(T[] a) {   
    return Arrays.stream(a).collect(Collectors.toList());
}
```



</details>


<details>
<summary>Generic Type Arrays</summary>
In Java, pushing any incompatible type in an array on runtime will throw `ArrayStoreException`. Java does not permit the instantiation of generic arrays. E.g. `public T[] array = new T[5];` causes a compiler error. 

Another reason why arrays do not support generics is that arrays are _covariant_. In Java, arrays are covariant (more on this later) which implies that an array of type T[] may contain elements of type T and its subtypes. It also implies that an array of type S[] is a subtype of T[] if S is a subtype of T.


</details>


<details>
<summary>Wildcards</summary>
In generic code, the question mark (?), called the wildcard, represented an unknown type. The wildcard can be used as the type of a parameter, field, or local variable and sometimes as a return type. Here are some examples: 

```java
Collection<?> coll = new ArrayList<String>(); 
List<? extends Number> list = new ArrayList<Long>(); 
Pair<String,?> pair = new Pair<String,Integer>();
```

Here are some invalid examples of the use of wildcard that will raise an error: 
```java
List<? extends Number> list = new ArrayList<String>();  // String is not subclass of Number
Comparator<? super String> comparator = new RuleBasedCollator(new Integer(10)); // Integer is not superclass of String
```

## Upper bounded wildcards 
Type parameters can be bounded, meaning "restricted". We can restrict types that can be accepted by the method. For example, say you want to write a method that works on List<String>, List<Integer>, and List<double> you can achieve this by using an upper bounded wildcard e.g. you would specify `List<? extends Number>`. Here Integer, Double are subtypes of Number class. In layman’s terms, if you want the generic expression to accept all subclasses of a particular type, you will use upper bound wildcard using **'extends'** keyword. Example:
```java
private Number sum(List<? extends Number> numbers){
      double s = 0.0;
      for (Number n : numbers)
         s += n.doubleValue();
      return s;
}
```

## Lower bounded wildcards
Let's say there are three classes: `SuperClass`, `ChildClass` and `GrandChildClass`. GrandChildClass is subtype of ChildClass and SuperClass as well. So any generic list of SuperClasses and ChildClasses is capable of holding GrandChildClasses as well. We can use lower bound wildcard using **'super'** keyword. Example:
```java
public static void addGrandChildren(List<? super GrandChildClass> grandChildren) {
    grandChildren.add(new GrandChildClass());
}
```

</details>


***

# Covariance and Contravariance
Is a List < Cat > a List < Animal > ? The answer is no, and here's why:
```java
List<Cat> cats = new List<Cat>();
List<Animal> animals = cats;
animals.add(new Dog());
Cat cat = cats.get(0); // Does not make sense
```
It's important to note that generics are invariant. With generic types, Java has no way of knowing at runtime the type information of the type parameters, due to type erasure.

To enforce covariance, we can make use of wildcards: 
```java
List<?> covList = new ArrayList<Animal>();
List<? extends Animal> covList = new ArrayList<Animal>(); // this means a List of objects that are instances of subclasses of Animal (e.g. Cat, Dog)
List<? super Animal> covList = new ArrayList<Animal>(); // this means the list is typed to either the Animal class or a superclass of Animal 
```
The third line above is not suitable for this example above but added here for completeness.


***

# Java's null value 
[Null Pointer References: The Billion Dollar Mistake]( https://medium.com/@hinchman_amanda/null-pointer-references-the-billion-dollar-mistake-1e616534d485) is a really interesting article regarding Java's null.


***

# [Reflection](https://www.geeksforgeeks.org/reflection-in-java/)
A Reflection (API) in Java allows us to get information about a class (could be an unknown object). Through reflection, we can also access the private variables and methods of a class with the help of its class object.
Some methods for reflection include: 
- `getClass()` method is used to get the name of the class to which an object belongs.
- `getConstructors()` method is used to get the public constructors of the class to which an object belongs.
- `getMethods()` method is used to get the public methods of the class to which an object belongs.

While reflection allows extensibility of features, it may cause an exposure to internals.
[Another useful link on Java Method Reflection.](https://www.baeldung.com/java-method-reflection)


***

# [Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
Lambda expressions allow for methods in functional interfaces to be defined directly as such:
`(x,y) -> x + y` instead of:

```
new BiFunction<Integer, Integer, Integer>() {
    Integer apply (Integer x, Integer y) {
        return x + y;
    }
}
```

For the following functional interfaces, lambda expressions tend to be of the following forms:
* `Function`: `x -> do something on x to give back something` (Becomes Function apply method, commonly used for map)
* `Predicate`: `x -> test for x to give back boolean` (Becomes Predicate test method, commonly used for filter)
* `BiFunction`: `(x,y) -> do something on x and y to give back something` (Note the brackets required for inputs)
* `Supplier`: `() -> give back something` (Nullary lambda that takes no arguments, note the brackets. Any input is from side-effect)
* `Consumer`: `x -> do something on x but get back nothing` (For no return values)

***

# [Exception Handling](https://www.javatpoint.com/exception-handling-in-java)

***

# Other useful resources 
- [Understanding classes and objects](https://www.ncl.ucar.edu/Document/HLUs/User_Guide/classes/classoview.shtml)
- [How to access methods from another class](https://stackoverflow.com/questions/6576855/java-how-to-access-methods-from-another-class)
- [Difference between List and ArrayList in Java](https://www.geeksforgeeks.org/difference-between-list-and-arraylist-in-java/)
- [Java Generics Tutorial](https://howtodoinjava.com/java/generics/complete-java-generics-tutorial/)
- [Core Java Lang Syntax on GitHub](https://github.com/eugenp/tutorials/tree/master/core-java-modules/core-java-lang-syntax)
- [Generic And Parameterized Types](http://www.angelikalanger.com/GenericsFAQ/FAQSections/ParameterizedTypes.html)
- [Why are arrays covariant but generics are invariant?](https://stackoverflow.com/questions/18666710/why-are-arrays-covariant-but-generics-are-invariant)
- [Java Interface](https://www.w3schools.com/java/java_interface.asp)



