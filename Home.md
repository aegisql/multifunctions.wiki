# Multifunctions

In this project, some extensions of Java functional interfaces are collected. Over the years since their introduction in Java8, I have accumulated a collection of useful solutions and patterns that I have transferred from project to project, and which were never implemented in the standard version. The first release of the extensions covers the following aspects:

* Extension of the set of interfaces
* Currying and partial application
* Interception
* Exception handling
* Multimethods


## Maven dependency

The library is written in Java 21 and has no dependencies.

[mvnrepository](https://mvnrepository.com/artifact/com.aegisql.multifunction/multifunction)

```xml
<dependency>
    <groupId>com.aegisql.multifunction</groupId>
    <artifactId>multifunction</artifactId>
    <version>1.1</version>
</dependency>
```

## Extension of the set of interfaces

In Java, functional interfaces supporting no more than two arguments are standard. These include interfaces such as BiFunction, BiConsumer, BinaryOperator, and some others. It is practically useful to have an ability to indefinitely increase the number of arguments as needed, as well as to avoid unnecessary repetitions. Moreover, all interface extensions are uniformly implemented and are interconnected with each other.

### About the names of interfaces

There are two main types of interfaces - functions and consumers. A function returns a result. A consumer does not (type void).
Accordingly, all interfaces for functions are named Function1, Function2, … FunctionN, according to the number of their arguments. Similarly for consumers: Consumer1, Consumer2…ConsumerN.
A function with zero arguments is represented by the interface SupplierExt.
A consumer with zero arguments is represented by the interface RunnableExt.
Also, interfaces such as Predicate[N] and ToInt[N]Function, analogous to Predicate and ToIntFunction from the standard collection of interfaces, are defined. Currently, they play a supportive role and have not been fully developed. This may change in the future.
In the first release, the maximum number of arguments is ten. These are the interfaces Function10 and Consumer10. The number of arguments can be increased to any practically necessary value using code generation utilities.

### Instantiation of interfaces.

Like all other functional interfaces, by declaring a variable of the functional type with specification of the type of each argument.
```java
Function2<Double,Double,Double> min2 = Math::min;
Function3<Double,Double,Double,Double> min3 = (x,y,z)->Math.min(x,Math.min(y,z));
```
Even with the example of a short three-parameter function, it is evident that the complexity of definition quickly increases. For this example, unfortunately, there is no alternative, since the Math module contains different versions of the min() method for different types, and the compiler requires explicit hints. However, if there is no ambiguity, each interface includes a static method of(…), which significantly simplifies input.
```java
public static String hello(String greet, String user) {
    return greet+", "+user+"!";
}
…
var greet = Function2.of(Greetings::hello);
```
Similarly for any number of arguments.

## Currying and partial application

Java remains primarily an object-oriented language. Addition of first-class functions in Java, on one hand, incredibly expanded the capabilities and expressiveness of the language, but on the other hand, disappointed many fans of Functional Programming languages.

Currying – in mathematics, a transformation of a function with many arguments into a set of nested functions, each of which is a function of a single argument. In a softer formulation - the transformation of a function with a large number of arguments into a function with fewer arguments.

Currying offers the following advantages:

* A simpler interface with fewer parameters.
* Fixing some arguments allows obtaining a function dependent only on the variable arguments, which reduces the likelihood of its incorrect application.
* Partial application allows deriving a whole family of functions from one function with a more clearly defined purpose.
* Lazy execution. Arguments can be partially applied where and when they are available. The final binding of all arguments occurs only at the moment of executing the final function with the remaining arguments.
 
Unfortunately, the standard library does not demonstrate how one can implement currying, even using the example of BiFunction, so beginner OO programmers either are completely unaware of the existence of such a powerful method or experience difficulties in its implementation.

Each Nth-order interface has N pairs of methods applyArg[i] for functions and acceptArg[i] for consumers. Pairs, because one of the methods takes a value, and the other takes a Supplier for the value. The method returns a Function or Consumer of order N-1.

**Examples:**
Let's say we have a method generating a greeting for addressing a client:
```java
public String hello3(String greet, String pref, String user) {
    return greet+" "+pref+" "+user+"!";
}
```
According to the client's gender, the prefix can be Mr. or Mrs.
The method hello3 can be transformed into a family of functions, each with its own prefix value. Note that the prefix is the second argument of the method, meaning that for its partial application, the method applyArg2(String arg) will be needed:
```jv
var greet3 = Function3.of(this::hello3);
var maleGreet = greet3.applyArg2("Mr.");
var femaleGreet = greet3.applyArg2("Mrs.");
```
maleGreet and femaleGreet have the type Function2, meaning that from three arguments, two remain: greet and user.
```java
String smithGreet = maleGreet.apply("To:", “Smith"); //To: Mr Smith!
String leeGreet = femaleGreet.apply("Dear", “Lee"); //Dear Mrs. Lee!
```
It's possible to continue and obtain a function that requires only the user's name.
```java
var toMaleGreet = maleGreet.applyArg1("To:");
String smithGreet = toMaleGreet.apply("Smith");
```
You can capture all the parameters at once, obtaining a parameterless SupplierExt.
```java
SupplierExt<String> helloWorldGreet = greetр.lazyApply(“Hello”,”Brave New", “World"); 
var helloWorld = helloWorldGreet.get();//Hello Brave New World!
```

Another example.
You need to get position of the object in the stream.
```java
        List.of(10,20,30,40,50,60,70,80,90,100)
                .stream().forEach(Consumer2.of((Integer i,Integer x)->{
                    System.out.println(i+"*"+x+"="+(i*x));
                }).acceptArg1(SupplierExt.ofConst(new AtomicInteger()).transform(AtomicInteger::getAndIncrement)));
    }
```
forEach method of the stream can only accept a single parameter Consumer.
To satisfy this requirement we transform Consumer2 into Consumer1 by partialy applying argument 'Integer i'.

Note how method acceptArg1 takes the SupplierExt.ofConst and then transform the AtomicInteger into Integer.

### Uncurrying

If a function is obtained by currying another function, it can be "unpacked" to retrieve the original function.
```java
Function3<Object, String, String, String> uncurry = maleGreet.uncurry();
```
Note that currying results in loss of information about the type and position of the argument. Therefore, the correct restoration of the argument types must be done manually.
```java
Function3<String, String, String, String> uncurry = maleGreet.uncurry();
```
If uncurrying is not desired, simply wrap the function with the of() method of the corresponding interface. An attempt to uncurry will cause an UnsupportedOperationException.
```java
var mrGreet = Function2.of(greet3.applyArg2("Mr."));
mrGreet.uncurry(); // throws an exception
```
It can also be noted that the uncurry() method returns a function with a dimension one greater than the one to which it is applied, therefore it cannot be implemented for the last interface in the series. In our case, it is not present in the interfaces Function10 and Consumer10. In the code, it is commented out. When automatically expanding the number of interfaces beyond 10, Function10 and Consumer10 will receive this method.

## Interception

Sometimes it is necessary to perform certain actions before or after the main function. For example, validate parameters, log a message, or send a notification about the function call. For consumers, the context before and after is fully determined by the arguments. Therefore, additional consumers of the same dimension and argument type as the main consumer are used as interceptors.
For functions, the context before the call is also determined only by arguments, but afterward, a new element appears - the result, which must be taken into account in the postfix consumer. Its dimension is one greater and includes the result type.
Also, all functions support the method andThen, familiar from standard interfaces, which allows transforming the result to another value or type.

**Example:**
We want to calculate percentages using the following method:
```java
public static double div(double x, double y) {
    return x/y;
}
```
Before the call, we need to ensure that both numbers are positive and that the divisor is not zero.
After the calculation, we want to print the arguments and the result.
The result should be converted into a string with a precision of 0.1, and ending with a percent sign.
```java
var div = Function2.of(RandomTest::div);
var intercepted = div.before((x, y) -> {
            if (x < 0 || y < 0) throw new RuntimeException("arguments must be positive");
            if (y == 0) throw new RuntimeException("y cannot be zero");
        })
        .after((x, y, res) -> {
            System.out.println(x + "/" + y + "=" + res);
        })
        .andThen(res->"%.1f%%".formatted(100*res));

intercepted.apply(1d,-10d); //This will throw an exception

String res = intercepted.apply(11.0, 37.0); 
//29.7%
```
## Exception Handling

Exception handling in Java often comes under criticism. The addition of functional interfaces to the standard library has exposed the core of existing grievances from practicing programmers. Dozens of standard and widely used methods turned out to be poorly compatible with the new paradigm. Java functional interfaces do not forbid us from using any types of exceptions, but at the same time, the standard library does not provide any support to ease working with existing code.

The question we need to answer when facing the need to handle exceptions is what effect we want to produce. Actually, there are not many options. We can:
* Ignore the exception and continue execution as if nothing happened.
* Wrap the caught exception in a RuntimeException and re-throw it.
* Return a default value, including null.
* Return Optional.empty().
* Perform some additional actions, after which execute something from the list above.

All these methods of working with exceptions can be used in this library. Inside each functional interface, there is an inner functional interface Throwing with the same signature, differing only in that the interface method throws an exception.
```java
@FunctionalInterface
public interface Function3 <A1,A2,A3,R> {
   @FunctionalInterface
    interface Throwing<A1,A2,A3,R>{ R apply(A1 a1,A2 a2,A3 a3) throws Exception; }
…
```
### The throwing Methods

The family of static methods throwing(…) works similarly to the method of(…),
but unlike it, they can accept functions that throw exceptions and return a function wrapped in a try-catch block. Throwing can also be applied to functions that throw RuntimeExceptions, if it is desirable to catch them.

The next example I would like to present in the form of a completed mini-project.
Suppose we want to calculate a size of a directory, with or without delving into subdirectories. For this, you can use the standard method [Files.walkFilesTree](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Files.html#walkFileTree-java.nio.file.Path-java.util.Set-int-java.nio.file.FileVisitor-)

which is defined as follows:
```java
public static Path walkFileTree(Path start,
                                Set<FileVisitOption> options,
                                int maxDepth,
                                FileVisitor<? super Path> visitor)
                         throws IOException
```

It looks complicated.
The first thing we see is that the method takes 4 parameters, returns a Path, and throws an IOException. Let's start with the obvious - wrap the method in an instance of Function4 with exception handling.
```java
public static final Function4<Path, Set<FileVisitOption>, Integer, FileVisitor<Path>, Path> FILE_TREE_WALKER = Function4.throwing(Files::walkFileTree);
```
This function hasn't significantly simplified our task, except that we have gotten rid of the exception. If desired, other variants of the throwing(…) method could be applied. With their help, you can change the format of the error message, replace the default RuntimeException with any other derived from it, or completely intercept the error handling along with the entire context of the function call.

Let's look further. The enum FileVisitOption offers only one option—follow symbolic links. The corresponding set can either be empty (do not follow) or contain FOLLOW_LINKS (follow). Great! Let's further transform our function into two with a smaller dimensionality.
```java
public static final Function3<Path, Integer, FileVisitor<Path>, Path> FOLLOW_LINKS_FILE_TREE_WALKER = FILE_TREE_WALKER.applyArg2(Set.of(FOLLOW_LINKS));
public static final Function3<Path, Integer, FileVisitor<Path>, Path> NO_FOLLOW_LINKS_FILE_TREE_WALKER = FILE_TREE_WALKER.applyArg2(Collections::emptySet);
```
Next, maxDepth sets the depth of recursion for traversing the directory tree. Common sense suggests that in 90% of cases, we will be interested in either the size of the first-level directory or the total size, including all subdirectories. Excellent! Let's eliminate another dimension.
```java
public static final Function2<Path, FileVisitor<Path>, Path> DEEP_FOLLOW_LINKS_FILE_TREE_WALKER = FOLLOW_LINKS_FILE_TREE_WALKER.applyArg2(Integer.MAX_VALUE);
public static final Function2<Path, FileVisitor<Path>, Path> SHALLOW_FILE_TREE_WALKER = NO_FOLLOW_LINKS_FILE_TREE_WALKER.applyArg2(1);
public static final Function2<Path, FileVisitor<Path>, Path> DEEP_NO_FOLLOW_LINKS_FILE_TREE_WALKER = NO_FOLLOW_LINKS_FILE_TREE_WALKER.applyArg2(Integer.MAX_VALUE);
```
Let's deal with the visitor. There are no alternatives here. We will need to create a visitor to calculate the size of the directory. For simplicity and to save space, we propose the following option.
```java
public static class SizeCountingFileVisitor extends SimpleFileVisitor<Path> {
    private final AtomicLong counter = new AtomicLong();
    public long getCollectedSize() {return counter.get();}
    @Override
    public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) throws IOException {
        counter.addAndGet(attrs.size());
        return CONTINUE;
    }
}
```
In the next section, we will look at what alternatives to visitors are possible, but for now, this class simply contains an atomic counter that increases the size by the size of each file found. It also includes an interface to access the accumulated value.

In principle, this can already be used. However, not all possibilities have been implemented yet.
The first issue is the need to obtain a Path instance every time. We understand that in reality, all we need is a simple string indicating the path to the directory.
The second issue, which is ugly and poor in terms of design, is that one function is responsible for traversing the tree, while access to the counter is obtained through an entirely different object. We would like to have a guarantee that this object cannot be accidentally replaced with another. From the logic of the task, all we need is a function that will take a path string and return the size.
```
String path -> long size
```
Converting a string to a Path is essentially a Function1.
```java
public static final Function1<String, Path> PATH_OF = Function1.of(Path::of);
```
And here's the last step. Let's put it all together. For example, like this.
```java
public static final SupplierExt<Function1<String,Long>> NEW_COUNTING_SHALLOW_FILE_TREE_WALKER = ()->{
    var visitor = new SizeCountingFileVisitor();
    var sizeCountingWalker = SHALLOW_FILE_TREE_WALKER.applyArg2(visitor);
    var walker = PATH_OF.andThen(sizeCountingWalker);
    return walker.andThen(_ -> visitor.getCollectedSize());
};

public static final SupplierExt<Function1<String,Long>> NEW_COUNTING_DEEP__FILE_TREE_WALKER = ()->{
    var visitor = new SizeCountingFileVisitor();
    var sizeCountingWalker = DEEP_NO_FOLLOW_LINKS_FILE_TREE_WALKER.applyArg2(visitor);
    var walker = PATH_OF.andThen(sizeCountingWalker);
    return walker.andThen(_ -> visitor.getCollectedSize());
};
```
Let's see how to use it.
```java
var shallowWalker = NEW_COUNTING_SHALLOW_FILE_TREE_WALKER.get();
System.out.println("Shallow Size: "+shallowWalker.apply("./src/main/java/com/aegisql/multifunction/"));

var deepWalker = NEW_COUNTING_DEEP_FILE_TREE_WALKER.get();
System.out.println("Deep Size: "+deepWalker.apply("./src/main/java/com/aegisql/multifunction/"));
```
Вывод:
```sh
Shallow Size: 333399
Deep Size: 351563
```
Thus, we have obtained an entire family of useful and safe functions without creating any extra classes. (Except for the visitor, which was required by the interface)

### Methods optional and orElse

Another way to handle exceptions is to return an Optional or a default value.

Consider, for example, the function for division:
```java
Function2<Integer,Integer,Integer> div = (x,y)->x/y;

Integer res = div.apply(10, 0);
//java.lang.ArithmeticException: / by zero
```
Division by zero caused an exception.
```java
Function2<Integer, Integer, Optional<Integer>> divOptional = div.optional();
Optional<Integer> resOptional = divOptional.apply(10, 0);
```
Safe operation. The function returned Optional.empty().

If converting the return type to Optional is not desirable, a default value can be used.
```java
Function2<Integer, Integer, Integer> divDef = div.orElse(() -> null); 

Integer resDef = divDef.apply(10, 0);
//NULL
```
In this case, as a default value, we chose null, which cannot result from normal division. The use of "magic values" should be applied with caution.

Another version of the orElse method takes a specific value that should be returned in case of an exception.

## Multimethods

Multimethod or multiple dispatch is a mechanism in programming languages that allows selecting one of several functions depending on the dynamic types or values of the arguments. In languages like Java, the need to implement multimethods leads to the appearance of cross-dependencies in the code, as well as to an excessive complication of the logic of these multimethods. An alternative is the use of the visitor pattern, which many also find overly complex and confusing to implement.

In this library, a very straightforward approach to dispatching is applied. It is assumed that the set of arguments passed to the dispatch function is sufficient both for resolving the dispatch task and for calling any of the internal functions. There are no restrictions on the arguments themselves or their number, but at least one argument is necessary.

The library features two types of dispatch(…) methods. In the Function[N] interfaces, dispatchers return a Function[N], "wrapping" the logic of the dispatcher and the called functions into a single function. Correspondingly, in the Consumer[N] interfaces, a Consumer[N] is returned.

The first dispatch method takes a Predicate[N] as the first argument, and two Function[N]s. The first function is called if the predicate returns true. The second - if false.

The second dispatch method takes a ToInt[N]Function as the first argument, and an array of variable length of Function[N]s. The ToInt[N]Function should return as a result the index of the needed function in the passed array.

**Example:**
Imagine that you need to write something like a calculator that performs various mathematical operations on a pair of numbers. As input, you receive the name of the operation and a pair of numbers. The result is always a number, if the operation is feasible, or an exception.
```java
Function3<String,Double,Double,Double> dispatch = Function3.dispatch(
        (op,_,_)->switch (op.toUpperCase()) {
            case "MIN" -> 0;
            case "MAX" -> 1;
            case "POW" -> 2;
            case "ROOT_N" -> 3;
            case "MUL" -> 4;
            case "DIV" -> 5;
            default -> throw new UnsupportedOperationException(STR."Unsupported operation: \{op}");
        },
        (_,x,y)->Math.min(x,y),
        (_,x,y)->Math.max(x,y),
        (_,x,y)->Math.pow(x,y),
        (_,x,y)->Math.pow(x,1/y),
        (_,x,y)->x*y,
        (_,x,y)->x/y
);

Double min = dispatch.apply("MIN", 10d, 15d);
//10
Double max = dispatch.apply("MAX", 10d, 15d);
//15
Double pow = dispatch.apply("POW", 2d, 3d);
//8
Double root = dispatch.apply("ROOT_N", 8d, 3d);
//2
Double mul = dispatch.apply("MUL", 2d, 3d);
//6
Double div = dispatch.apply("DIV", 2d, 3d);
//0.66666667
dispatch.apply(“LOG_N",2d,1024d);
// throws “UnsupportedOperationException”
```

## Conclusion

I hope this article has been useful to you in some way. The code presented can be used "as is", freely copied, and distributed with the preservation of authorship information. The author would be pleased to learn about other patterns of functional interface application that you have encountered in your projects. Perhaps they will be included in future releases.