# Complete Java Revision Document
# 1. Java Overview

## What is Java?
Java is a **high-level, object-oriented, platform-independent, secure, and robust** programming language.

## Key Features of Java
- **Simple**: Easy syntax, no pointers, automatic memory management.
- **Object-Oriented**: Everything is based on objects and classes.
- **Platform Independent**: Write Once, Run Anywhere.
- **Secure**: No explicit pointers, bytecode verification, security manager.
- **Robust**: Strong exception handling and memory management.
- **Multithreaded**: Supports concurrent execution.
- **High Performance**: Uses JIT compiler.

---

# 2. JDK, JRE, JVM

## JDK - Java Development Kit
Used for **developing** Java applications.

Contains:
- JRE
- Compiler (`javac`)
- Debugger
- Development tools

## JRE - Java Runtime Environment
Used for **running** Java applications.

Contains:
- JVM
- Core libraries
- Runtime components

## JVM - Java Virtual Machine
Executes Java bytecode.

### JVM Architecture
1. **Class Loader**
   - Loads `.class` files into memory.
2. **Bytecode Verifier**
   - Verifies code legitimacy.
3. **Interpreter**
   - Executes bytecode line by line.
4. **JIT Compiler**
   - Improves performance by compiling hot code to native code.
5. **Garbage Collector**
   - Frees unused memory.

### JVM Memory Areas
- **Method Area**: Class metadata, static variables.
- **Heap**: Objects and arrays.
- **Stack**: Method calls, local variables.
- **PC Register**: Current instruction address.
- **Native Method Stack**: Native method execution.

---

# 3. Java Program Structure

## First Java Program
```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

## Important Points
- File name must match the **public class** name.
- `main()` is the entry point.
- Java is case-sensitive.

---

# 4. Variables and Data Types

## Variables
A variable is a named memory location.

```java
int age = 20;
double salary = 50000.50;
char grade = 'A';
boolean isActive = true;
String name = "Java";
```

## Primitive Data Types
| Type | Size | Default | Example |
|------|------|---------|---------|
| byte | 1 byte | 0 | `byte b = 10;` |
| short | 2 bytes | 0 | `short s = 100;` |
| int | 4 bytes | 0 | `int i = 1000;` |
| long | 8 bytes | 0L | `long l = 100000L;` |
| float | 4 bytes | 0.0f | `float f = 5.5f;` |
| double | 8 bytes | 0.0d | `double d = 9.99;` |
| char | 2 bytes | `\u0000` | `char c = 'A';` |
| boolean | JVM dependent | false | `boolean flag = true;` |

## Non-Primitive Types
- String
- Array
- Class
- Interface

---

# 5. Operators

## Types of Operators
### Arithmetic
```java
+, -, *, /, %
```

### Relational
```java
==, !=, >, <, >=, <=
```

### Logical
```java
&&, ||, !
```

### Assignment
```java
=, +=, -=, *=, /=, %=
```

### Unary
```java
++, --, !
```

### Ternary
```java
int result = (a > b) ? a : b;
```

### Bitwise
```java
&, |, ^, ~, <<, >>, >>>
```

---

# 6. Control Statements

## Conditional Statements

### if-else
```java
if (age >= 18) {
    System.out.println("Adult");
} else {
    System.out.println("Minor");
}
```

### switch
```java
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    default:
        System.out.println("Invalid");
}
```

### Modern switch expression Java 14+
```java
String result = switch(day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    default -> "Invalid";
};
```

## Loops

### for loop
```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

### enhanced for loop
```java
int[] arr = {1, 2, 3};
for (int x : arr) {
    System.out.println(x);
}
```

### while loop
```java
int i = 0;
while (i < 5) {
    System.out.println(i);
    i++;
}
```

### do-while loop
```java
int i = 0;
do {
    System.out.println(i);
    i++;
} while (i < 5);
```

## Jump Statements
- `break`
- `continue`
- `return`

---

# 7. Arrays

## Single Dimensional Array
```java
int[] numbers = new int[5];
numbers[0] = 10;

int[] values = {1, 2, 3, 4, 5};
```

## Multidimensional Array
```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6}
};
```

## Array Properties
- Fixed size
- Homogeneous elements
- Stored in heap memory

---

# 8. Object-Oriented Programming in Java

## Four Pillars of OOP
1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

---

# 9. Classes and Objects

## Class
A blueprint for creating objects.

## Object
An instance of a class.

```java
class Student {
    String name;
    int age;

    void display() {
        System.out.println(name + " " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();
        s.name = "Rahul";
        s.age = 21;
        s.display();
    }
}
```

---

# 10. Constructors

## What is a Constructor?
A special method invoked automatically when an object is created.

## Types
1. Default constructor
2. Parameterized constructor
3. Copy constructor

## Example
```java
class Student {
    String name;

    Student() {
        name = "Unknown";
    }

    Student(String name) {
        this.name = name;
    }
}
```

## Constructor Overloading
Multiple constructors with different parameter lists.

---

# 11. this Keyword

## Uses of `this`
- Refers to current class instance variable
- Invokes current class method
- Invokes current class constructor
- Passes current object as argument

```java
class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}
```

---

# 12. static Keyword

## static Variables
Shared among all objects.

```java
class Student {
    static int count = 0;

    Student() {
        count++;
    }
}
```

## static Methods
Can be called without creating an object.

```java
class MathUtil {
    static int square(int x) {
        return x * x;
    }
}
```

## static Block
Executed when class is loaded.

```java
static {
    System.out.println("Class loaded");
}
```

---

# 13. final Keyword

## final Variable
Value cannot be changed.

```java
final int MAX = 100;
```

## final Method
Cannot be overridden.

```java
final void show() {}
```

## final Class
Cannot be inherited.

```java
final class ImmutableClass {}
```

---

# 14. Inheritance

## What is Inheritance?
One class acquires properties of another class.

## Example
```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}
```

## Types of Inheritance Supported
- Single inheritance
- Multilevel inheritance
- Hierarchical inheritance

## Not Supported
- Multiple inheritance through classes
  - To avoid ambiguity/diamond problem

---

# 15. super Keyword

## Uses
- Access parent class variable
- Call parent class method
- Call parent class constructor

```java
class Parent {
    Parent() {
        System.out.println("Parent constructor");
    }
}

class Child extends Parent {
    Child() {
        super();
        System.out.println("Child constructor");
    }
}
```

---

# 16. Method Overloading and Overriding

## Method Overloading
Same method name, different parameter list, same class.

```java
int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}
```

## Method Overriding
Same method signature in parent and child class.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Bark");
    }
}
```

## Differences
| Overloading | Overriding |
|------------|------------|
| Same class | Parent-child class |
| Compile-time polymorphism | Runtime polymorphism |
| Different parameters | Same signature |

---

# 17. Polymorphism

## Compile-Time Polymorphism
- Method overloading
- Constructor overloading

## Runtime Polymorphism
- Method overriding
- Dynamic method dispatch

## Example
```java
Animal obj = new Dog();
obj.sound();
```

---

# 18. Abstraction

## What is Abstraction?
Hiding implementation details and showing only functionality.

## Ways to Achieve Abstraction
1. Abstract class
2. Interface

---

# 19. Abstract Classes

## Example
```java
abstract class Shape {
    abstract void draw();

    void color() {
        System.out.println("Colored");
    }
}

class Circle extends Shape {
    void draw() {
        System.out.println("Drawing circle");
    }
}
```

## Rules
- Can have abstract and non-abstract methods
- Cannot instantiate
- Must be extended

---

# 20. Interfaces

## What is an Interface?
A blueprint of a class with abstract methods.

## Example
```java
interface Printable {
    void print();
}

class Report implements Printable {
    public void print() {
        System.out.println("Printing report");
    }
}
```

## Interface Features
- Supports 100% abstraction
- Multiple implementation
- Variables are `public static final`
- Methods are `public abstract` by default

## Since Java 8
Interfaces can have:
- `default` methods
- `static` methods

```java
interface Vehicle {
    default void start() {
        System.out.println("Starting vehicle");
    }
}
```

## Since Java 9
Interfaces can have private methods.

---

# 21. Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|--------|----------------|-----------|
| Methods | Abstract + concrete | Mostly abstract, can have default/static |
| Multiple inheritance | Not supported | Supported |
| Constructor | Yes | No |
| Variables | Any type | public static final |
| Use case | Partial abstraction | Full abstraction |

---

# 22. Encapsulation

## Definition
Wrapping data and methods together and restricting direct access.

## Example
```java
class Employee {
    private String name;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

## Benefits
- Data hiding
- Controlled access
- Flexibility

---

# 23. Packages

## What is a Package?
A group of related classes and interfaces.

## Types
- Built-in packages: `java.util`, `java.io`, `java.sql`
- User-defined packages

## Example
```java
package com.example;

public class MyClass {
    public void show() {
        System.out.println("Hello");
    }
}
```

---

# 24. Access Modifiers

| Modifier | Class | Package | Subclass | World |
|----------|-------|---------|----------|-------|
| private | Yes | No | No | No |
| default | Yes | Yes | No | No |
| protected | Yes | Yes | Yes | No |
| public | Yes | Yes | Yes | Yes |

---

# 25. String Handling

## String Creation
```java
String s1 = "Java";
String s2 = new String("Java");
```

## String Pool
- Literal strings are stored in String Pool.
- `new String()` creates object in heap.

## Immutability
String objects cannot be changed once created.

## Important Methods
```java
length()
charAt()
substring()
equals()
equalsIgnoreCase()
compareTo()
toLowerCase()
toUpperCase()
trim()
split()
replace()
contains()
isEmpty()
```

## equals() vs ==
```java
String a = "Java";
String b = "Java";

System.out.println(a == b);      // true
System.out.println(a.equals(b)); // true
```

- `==` compares references
- `.equals()` compares content

## StringBuilder and StringBuffer
```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");
```

| Class | Mutable | Thread-safe | Performance |
|-------|---------|-------------|-------------|
| String | No | Yes | Immutable |
| StringBuilder | Yes | No | Faster |
| StringBuffer | Yes | Yes | Slower |

---

# 26. Object Class Methods

Important methods:
- `toString()`
- `equals(Object obj)`
- `hashCode()`
- `getClass()`
- `clone()`
- `wait()`
- `notify()`
- `notifyAll()`

## equals and hashCode contract
If two objects are equal, they must have the same hash code.

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Student)) return false;
    Student student = (Student) o;
    return age == student.age && name.equals(student.name);
}

@Override
public int hashCode() {
    return Objects.hash(name, age);
}
```

---

# 27. Exception Handling

## What is an Exception?
An abnormal condition that disrupts normal program flow.

## Exception Hierarchy
```
Throwable
 ├── Error
 └── Exception
      ├── RuntimeException
      └── Other checked exceptions
```

## Checked Exceptions
Checked at compile time.

Examples:
- `IOException`
- `SQLException`
- `ClassNotFoundException`

## Unchecked Exceptions
Runtime exceptions.

Examples:
- `NullPointerException`
- `ArrayIndexOutOfBoundsException`
- `ArithmeticException`

## try-catch-finally
```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero");
} finally {
    System.out.println("Always executes");
}
```

## throw vs throws
```java
throw new ArithmeticException("Invalid operation");

void method() throws IOException {
    // code
}
```

## Custom Exception
```java
class InvalidAgeException extends Exception {
    InvalidAgeException(String message) {
        super(message);
    }
}

class Voter {
    void checkAge(int age) throws InvalidAgeException {
        if (age < 18) {
            throw new InvalidAgeException("Not eligible");
        }
    }
}
```

## try-with-resources
```java
try (FileReader fr = new FileReader("file.txt")) {
    // use resource
} catch (IOException e) {
    e.printStackTrace();
}
```

Resource must implement `AutoCloseable`.

---

# 28. Multithreading

## What is Multithreading?
Executing multiple threads concurrently.

## Thread Creation

### Extending Thread
```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread running");
    }
}

MyThread t = new MyThread();
t.start();
```

### Implementing Runnable
```java
class MyTask implements Runnable {
    public void run() {
        System.out.println("Thread running");
    }
}

Thread t = new Thread(new MyTask());
t.start();
```

## Thread Lifecycle
1. New
2. Runnable
3. Running
4. Waiting/Blocked
5. Terminated

## Thread Priority
```java
t.setPriority(Thread.MAX_PRIORITY);
```

## sleep()
```java
Thread.sleep(1000);
```

## join()
```java
t.join();
```

## Synchronization
Ensures only one thread accesses shared data at a time.

### Synchronized method
```java
synchronized void display() {
    // code
}
```

### Synchronized block
```java
synchronized (this) {
    // critical section
}
```

## volatile Keyword
Ensures visibility of changes across threads.

```java
volatile int count;
```

## wait(), notify(), notifyAll()
Used for inter-thread communication.

## Deadlock
Two or more threads waiting forever for each other's locks.

## Producer-Consumer Concept
Uses wait/notify with shared buffer.

---

# 29. Java Concurrency Utilities

## Executor Framework
```java
ExecutorService executor = Executors.newFixedThreadPool(3);

executor.submit(() -> {
    System.out.println("Task running");
});

executor.shutdown();
```

## Callable and Future
```java
Callable<Integer> task = () -> 10 * 20;
ExecutorService executor = Executors.newSingleThreadExecutor();
Future<Integer> future = executor.submit(task);
System.out.println(future.get());
```

## Locks
```java
Lock lock = new ReentrantLock();
lock.lock();
try {
    // critical section
} finally {
    lock.unlock();
}
```

## Atomic Classes
```java
AtomicInteger count = new AtomicInteger();
count.incrementAndGet();
```

## ConcurrentHashMap
Thread-safe map without locking entire map.

---

# 30. Collections Framework

## Collection Hierarchy Overview
```
Collection
 ├── List
 ├── Set
 ├── Queue
Map
```

## List
- Ordered
- Allows duplicates

### ArrayList
```java
List<String> list = new ArrayList<>();
list.add("Java");
```

### LinkedList
- Doubly linked list
- Faster insertion/deletion

### Vector
- Synchronized legacy class

### Stack
- LIFO structure

## Set
- No duplicates

### HashSet
```java
Set<Integer> set = new HashSet<>();
```

### LinkedHashSet
- Maintains insertion order

### TreeSet
- Sorted elements

## Queue
- FIFO order

### PriorityQueue
### ArrayDeque
### LinkedList

## Map
- Key-value pairs
- Keys are unique

### HashMap
```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 90);
```

### LinkedHashMap
### TreeMap
### Hashtable
### ConcurrentHashMap

## Comparable vs Comparator

### Comparable
```java
class Student implements Comparable<Student> {
    int age;

    public int compareTo(Student s) {
        return this.age - s.age;
    }
}
```

### Comparator
```java
Comparator<Student> byAge = (s1, s2) -> s1.age - s2.age;
```

## Collections Utility Class
```java
Collections.sort(list);
Collections.reverse(list);
Collections.max(list);
Collections.min(list);
```

---

# 31. Generics

## What are Generics?
Type-safe programming.

## Generic Class
```java
class Box<T> {
    T item;

    void set(T item) {
        this.item = item;
    }

    T get() {
        return item;
    }
}
```

## Generic Method
```java
public <T> void print(T value) {
    System.out.println(value);
}
```

## Bounded Generics
```java
class NumberBox<T extends Number> {}
```

## Wildcards
- `?`
- `? extends T`
- `? super T`

### PECS Principle
Producer Extends, Consumer Super.

---

# 32. Lambda Expressions

## Syntax
```java
(parameters) -> expression
```

## Example
```java
Runnable r = () -> System.out.println("Running");
```

## Benefits
- Concise code
- Functional programming support
- Works with functional interfaces

---

# 33. Functional Interfaces

## Definition
An interface with exactly one abstract method.

## Examples
- `Runnable`
- `Callable`
- `Comparator`
- `Predicate`
- `Function`
- `Consumer`
- `Supplier`

## Important Functional Interfaces

### Predicate
```java
Predicate<Integer> isEven = n -> n % 2 == 0;
```

### Function
```java
Function<Integer, Integer> square = n -> n * n;
```

### Consumer
```java
Consumer<String> print = s -> System.out.println(s);
```

### Supplier
```java
Supplier<String> greet = () -> "Hello";
```

---

# 34. Method References

## Types
1. Static method reference
2. Instance method reference
3. Constructor reference

## Examples
```java
System.out::println
String::toLowerCase
ClassName::new
```

---

# 35. Stream API

## What is a Stream?
A sequence of elements supporting sequential and parallel operations.

## Creating Streams
```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);
Stream<Integer> stream = numbers.stream();
```

## Intermediate Operations
- `filter()`
- `map()`
- `sorted()`
- `distinct()`
- `limit()`
- `skip()`

## Terminal Operations
- `collect()`
- `forEach()`
- `reduce()`
- `count()`
- `sum()`
- `anyMatch()`
- `allMatch()`
- `noneMatch()`

## Examples
```java
List<Integer> even = numbers.stream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());
```

```java
int sum = numbers.stream()
    .mapToInt(Integer::intValue)
    .sum();
```

## Parallel Streams
```java
numbers.parallelStream()
       .forEach(System.out::println);
```

Use carefully for shared mutable state.

---

# 36. Optional Class

## Purpose
Avoid `NullPointerException`.

## Example
```java
Optional<String> name = Optional.of("Java");

if (name.isPresent()) {
    System.out.println(name.get());
}
```

## Useful Methods
- `isPresent()`
- `isEmpty()`
- `orElse()`
- `orElseGet()`
- `map()`
- `filter()`

---

# 37. Date and Time API

## Important Classes
- `LocalDate`
- `LocalTime`
- `LocalDateTime`
- `ZonedDateTime`
- `Instant`
- `Duration`
- `Period`

## Examples
```java
LocalDate date = LocalDate.now();
LocalTime time = LocalTime.now();
LocalDateTime dateTime = LocalDateTime.now();
```

## Formatting
```java
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy");
String formatted = date.format(formatter);
```

---

# 38. Input/Output in Java

## Java IO Streams

### Byte Streams
- `InputStream`
- `OutputStream`

### Character Streams
- `Reader`
- `Writer`

## File Reading Example
```java
try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
    String line;
    while ((line = br.readLine()) != null) {
        System.out.println(line);
    }
}
```

## File Writing Example
```java
try (BufferedWriter bw = new BufferedWriter(new FileWriter("file.txt"))) {
    bw.write("Hello Java");
}
```

## File Class
```java
File file = new File("test.txt");
System.out.println(file.exists());
```

---

# 39. NIO Package

## Key Features
- Non-blocking IO
- Buffers and channels
- Path and Files API

## Path Example
```java
Path path = Path.of("test.txt");
```

## Read All Lines
```java
List<String> lines = Files.readAllLines(Path.of("test.txt"));
```

## Write to File
```java
Files.writeString(Path.of("test.txt"), "Hello NIO");
```

---

# 40. Serialization

## What is Serialization?
Converting object state into byte stream.

## Requirements
Class must implement `Serializable`.

```java
class Student implements Serializable {
    int id;
    String name;
}
```

## ObjectOutputStream
```java
FileOutputStream fos = new FileOutputStream("student.ser");
ObjectOutputStream oos = new ObjectOutputStream(fos);
oos.writeObject(student);
```

## ObjectInputStream
```java
FileInputStream fis = new FileInputStream("student.ser");
ObjectInputStream ois = new ObjectInputStream(fis);
Student s = (Student) ois.readObject();
```

## transient Keyword
Prevents field serialization.

```java
transient String password;
```

---

# 41. JDBC

## What is JDBC?
Java Database Connectivity API.

## Steps
1. Load driver
2. Establish connection
3. Create statement
4. Execute query
5. Process result
6. Close connection

## Example
```java
String url = "jdbc:mysql://localhost:3306/db";
String user = "root";
String pass = "root";

Connection con = DriverManager.getConnection(url, user, pass);
Statement stmt = con.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM users");

while (rs.next()) {
    System.out.println(rs.getString("name"));
}
```

## PreparedStatement
Prevents SQL injection and improves performance.

```java
PreparedStatement ps = con.prepareStatement("INSERT INTO users VALUES (?, ?)");
ps.setInt(1, 1);
ps.setString(2, "Java");
ps.executeUpdate();
```

---

# 42. Java Annotations

## Common Annotations
- `@Override`
- `@Deprecated`
- `@SuppressWarnings`
- `@FunctionalInterface`

## Custom Annotation
```java
@interface MyAnnotation {
    String value();
}
```

---

# 43. Reflection API

## What is Reflection?
Inspecting and modifying class behavior at runtime.

## Example
```java
Class<?> cls = Class.forName("java.lang.String");
Method[] methods = cls.getDeclaredMethods();
```

## Uses
- Testing frameworks
- Dependency injection
- Serialization

---

# 44. Java 8 Important Features

## Major Additions
1. Lambda expressions
2. Functional interfaces
3. Stream API
4. Default methods
5. Optional class
6. Date and Time API
7. Method references

---

# 45. Java 9 to Java 21 Important Features

## Java 9
- Module system
- JShell
- Collection factory methods

```java
List<String> list = List.of("A", "B", "C");
```

## Java 10
- `var` keyword

```java
var x = 10;
```

## Java 11 LTS
- `String` methods: `isBlank()`, `lines()`, `strip()`
- Local-variable syntax for lambda

## Java 14
- Switch expressions
- Records preview

## Java 15
- Text blocks

```java
String text = """
    Hello
    Java
    """;
```

## Java 16
- Records finalized
- Pattern matching for instanceof

## Java 17 LTS
- Sealed classes
- Enhanced pattern matching

## Java 21 LTS
- Virtual threads
- Sequenced collections
- Pattern matching for switch finalized
- Record patterns

---

# 46. Records

## What is a Record?
Concise immutable data carrier.

```java
record Student(int id, String name) {}
```

## Equivalent Features
- Constructor
- Accessors
- `equals()`
- `hashCode()`
- `toString()`

---

# 47. Sealed Classes

## Purpose
Control which classes can extend a class.

```java
sealed class Shape permits Circle, Square {}

final class Circle extends Shape {}
final class Square extends Shape {}
```

---

# 48. Immutable Class Example

```java
public final class Employee {
    private final int id;
    private final String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

## Rules
- Class final
- Fields final and private
- No setters
- Return defensive copies for mutable objects

---

# 49. Common Important Concepts

## Composition vs Inheritance
- Inheritance: is-a relationship
- Composition: has-a relationship

## Aggregation
Weak association; object can exist independently.

## Association
Relationship between objects.

## Marker Interface
Interface with no methods.
Examples:
- `Serializable`
- `Cloneable`
- `Remote`

## Object Cloning
```java
protected Object clone() throws CloneNotSupportedException {
    return super.clone();
}
```

## Shallow Copy vs Deep Copy
- Shallow copy: copies object references
- Deep copy: copies actual objects

---

# 50. Memory Management and Garbage Collection

## Heap vs Stack
| Heap | Stack |
|------|-------|
| Stores objects | Stores method calls/local variables |
| Shared | Thread-specific |
| GC managed | Automatically cleaned |

## Garbage Collection
Automatic memory management.

## Ways to make object eligible for GC
- Nullify reference
- Reassign reference
- Object goes out of scope

## `System.gc()`
Requests garbage collection, not guaranteed.

---

# 51. Design Patterns in Java

## Creational Patterns
- Singleton
- Factory
- Builder
- Prototype

## Structural Patterns
- Adapter
- Decorator
- Proxy
- Composite

## Behavioral Patterns
- Observer
- Strategy
- Template Method
- Command

## Singleton Example
```java
class Singleton {
    private static Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

## Thread-Safe Singleton
```java
class Singleton {
    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

---

# 52. Important Interview Questions

## Q1. Why is Java platform independent?
Because Java source code is compiled into bytecode, and JVM executes it. JVM is platform-specific.

## Q2. Difference between `==` and `.equals()`?
- `==` compares references for objects
- `.equals()` compares content if overridden

## Q3. Why is String immutable?
For security, synchronization, caching, and hash code consistency.

## Q4. Difference between ArrayList and LinkedList?
| ArrayList | LinkedList |
|-----------|------------|
| Fast random access | Faster insertion/deletion |
| Dynamic array | Doubly linked list |

## Q5. Difference between HashMap and Hashtable?
| HashMap | Hashtable |
|---------|-----------|
| Not synchronized | Synchronized |
| Allows one null key | No null key/value |
| Faster | Slower |

## Q6. Checked vs Unchecked Exception?
- Checked: compile-time
- Unchecked: runtime

## Q7. Can we override static method?
No, static methods belong to class, not object.

## Q8. Can we overload main method?
Yes.

## Q9. Can we override private method?
No.

## Q10. What is marker interface?
An interface with no methods.

---

# 53. Important One-Liners

- Java is platform independent.
- JVM is platform dependent.
- `String` is immutable.
- `StringBuilder` is faster than `StringBuffer`.
- `HashMap` allows one null key.
- `HashSet` does not allow duplicates.
- `TreeMap` stores keys in sorted order.
- `final`, `finally`, and `finalize` are different.
- `throw` is used to throw exception manually.
- `throws` declares exceptions.
- `static` methods cannot be overridden.
- `abstract` class cannot be instantiated.
- `interface` supports multiple implementation.
- `super()` must be first statement in constructor.
- Constructor cannot be inherited.
- Java does not support multiple inheritance through classes.
- `Object` is root class of all classes.
- Garbage collector removes unused objects.
- `Optional` helps avoid null pointer exceptions.
- Streams do not store data.

---

# 54. Quick Revision Checklist

## Basic Java
- [ ] JVM/JRE/JDK
- [ ] Data types
- [ ] Operators
- [ ] Control statements
- [ ] Loops
- [ ] Arrays

## OOP
- [ ] Class and object
- [ ] Constructor
- [ ] this/super
- [ ] static/final
- [ ] Inheritance
- [ ] Polymorphism
- [ ] Abstraction
- [ ] Encapsulation
- [ ] Interfaces
- [ ] Abstract classes

## Core APIs
- [ ] String
- [ ] StringBuilder
- [ ] Exception handling
- [ ] Collections
- [ ] Generics
- [ ] Multithreading
- [ ] Java 8 features

## Advanced Topics
- [ ] Stream API
- [ ] Optional
- [ ] Date/Time API
- [ ] IO/NIO
- [ ] JDBC
- [ ] Serialization
- [ ] Reflection
- [ ] Concurrency utilities

---

# 55. Final Short Notes

## String
Immutable, stored in string pool.

## StringBuilder
Mutable and not thread-safe.

## StringBuffer
Mutable and thread-safe.

## ArrayList
Dynamic array, fast access.

## LinkedList
Doubly linked list, fast modification.

## HashSet
Unordered, no duplicates.

## TreeSet
Sorted set.

## HashMap
Key-value pairs, allows one null key.

## TreeMap
Sorted key-value map.

## Thread
Lightweight process.

## synchronized
Prevents race condition.

## Stream
Functional-style operations.

## Optional
Null-safe container.

## Record
Immutable data carrier.

## Sealed class
Restricted inheritance.


# Complete Python Revision Document
# 2. Python Overview

## What is Python?
Python is a **high-level, interpreted, dynamically typed, object-oriented, and general-purpose** programming language.

## Key Features
- Easy to read and write
- Interpreted language
- Dynamically typed
- Supports multiple paradigms:
  - Procedural
  - Object-oriented
  - Functional
- Large standard library
- Platform independent
- Extensive third-party packages

## Common Uses
- Web development
- Data science
- Machine learning
- Automation/scripting
- API development
- Testing
- DevOps automation

---

# 2. Python Installation and Execution

## Check Version
```bash
python --version
```

## Run Python File
```bash
python script.py
```

## Interactive Mode
```bash
python
```

## Python File Extension
- `.py`

---

# 3. Basic Syntax

## First Program
```python
print("Hello, Python!")
```

## Indentation
Python uses indentation instead of braces.

```python
if 5 > 2:
    print("Five is greater than two")
```

## Comments
```python
# Single-line comment

"""
Multi-line
comment/docstring
"""
```

---

# 4. Variables and Data Types

## Variables
No declaration needed.

```python
name = "Python"
age = 30
price = 99.99
is_active = True
```

## Dynamic Typing
```python
x = 10
x = "Hello"
```

## Multiple Assignment
```python
a, b, c = 1, 2, 3
```

## Same Value to Multiple Variables
```python
x = y = z = 0
```

## Variable Naming Rules
- Must start with letter or underscore
- Cannot start with number
- Case-sensitive
- No keywords allowed

---

# 5. Data Types in Python

## Core Types

| Type | Example |
|------|---------|
| int | `x = 10` |
| float | `x = 10.5` |
| str | `x = "hello"` |
| bool | `x = True` |
| list | `[1, 2, 3]` |
| tuple | `(1, 2, 3)` |
| set | `{1, 2, 3}` |
| dict | `{"a": 1}` |
| NoneType | `None` |

## Type Checking
```python
type(x)
isinstance(x, int)
```

## Type Conversion
```python
int("10")
float(5)
str(100)
list("abc")
tuple([1, 2])
set([1, 2, 2])
```

---

# 6. Numbers

## Types
- `int`
- `float`
- `complex`

```python
x = 10
y = 10.5
z = 3 + 4j
```

## Common Operations
```python
a + b
a - b
a * b
a / b     # float division
a // b    # floor division
a % b     # modulus
a ** b    # power
```

## Useful Functions
```python
abs(-5)
round(3.14159, 2)
max(1, 2, 3)
min(1, 2, 3)
```

---

# 7. Boolean and Logical Operators

## Boolean Values
```python
True
False
```

## Truthy and Falsy
Falsy values:
- `False`
- `None`
- `0`
- `0.0`
- `""`
- `[]`
- `{}`
- `()`

Everything else is truthy.

## Logical Operators
```python
and
or
not
```

Example:
```python
if age >= 18 and has_id:
    print("Allowed")
```

---

# 8. Operators

## Arithmetic
```python
+, -, *, /, //, %, **
```

## Comparison
```python
==, !=, >, <, >=, <=
```

## Assignment
```python
=, +=, -=, *=, /=, //=, %=, **=
```

## Membership
```python
in
not in
```

## Identity
```python
is
is not
```

## Important Difference
```python
a = [1, 2]
b = [1, 2]

print(a == b)  # True, same value
print(a is b)  # False, different objects
```

---

# 9. Strings

## Creating Strings
```python
s1 = "Hello"
s2 = 'World'
s3 = """Multi-line
string"""
```

## String Indexing
```python
s = "Python"
s[0]    # P
s[-1]   # n
```

## Slicing
```python
s[0:3]   # Pyt
s[:3]    # Pyt
s[2:]    # thon
s[::-1]  # reverse string
```

## Common Methods
```python
len(s)
s.upper()
s.lower()
s.strip()
s.replace("a", "b")
s.split(",")
",".join(list)
s.startswith("Py")
s.endswith("on")
s.find("th")
s.count("o")
s.capitalize()
s.title()
```

## String Formatting

### f-strings
```python
name = "Ravi"
print(f"Hello {name}")
```

### format method
```python
print("Hello {}".format(name))
```

### % formatting
```python
print("Hello %s" % name)
```

## String Immutability
Strings cannot be changed after creation.

```python
s[0] = "J"  # Error
```

---

# 10. Lists

## Creating Lists
```python
nums = [1, 2, 3, 4]
mixed = [1, "a", True]
```

## List Properties
- Ordered
- Mutable
- Allows duplicates

## Access Elements
```python
nums[0]
nums[-1]
nums[1:3]
```

## Common List Methods
```python
nums.append(5)
nums.insert(1, 10)
nums.extend([6, 7])
nums.remove(3)
nums.pop()
nums.pop(0)
nums.sort()
nums.reverse()
nums.index(4)
nums.count(2)
nums.clear()
```

## Copying Lists
```python
a = [1, 2, 3]
b = a.copy()
c = list(a)
d = a[:]
```

## Shallow Copy vs Deep Copy
```python
import copy

shallow = copy.copy(obj)
deep = copy.deepcopy(obj)
```

---

# 11. Tuples

## Creating Tuple
```python
t = (1, 2, 3)
single = (1,)
```

## Properties
- Ordered
- Immutable
- Allows duplicates

## Tuple Packing/Unpacking
```python
point = (10, 20)
x, y = point
```

## Use Cases
- Returning multiple values
- Dictionary keys
- Immutable data

---

# 12. Sets

## Creating Set
```python
s = {1, 2, 3}
```

## Properties
- Unordered
- Mutable
- No duplicates

## Common Methods
```python
s.add(4)
s.remove(3)
s.discard(3)
s.pop()
s.clear()
```

## Set Operations
```python
a = {1, 2, 3}
b = {3, 4, 5}

a.union(b)
a.intersection(b)
a.difference(b)
a.symmetric_difference(b)
```

Operators:
```python
a | b
a & b
a - b
a ^ b
```

---

# 13. Dictionaries

## Creating Dictionary
```python
user = {
    "name": "Amit",
    "age": 25
}
```

## Accessing Values
```python
user["name"]
user.get("age")
```

## Adding/Updating
```python
user["city"] = "Delhi"
user["age"] = 26
```

## Common Methods
```python
user.keys()
user.values()
user.items()
user.pop("age")
user.popitem()
user.update({"age": 30})
user.clear()
```

## Dictionary Comprehension
```python
squares = {x: x*x for x in range(5)}
```

---

# 14. Conditional Statements

## if
```python
if x > 10:
    print("Greater")
```

## if-else
```python
if x % 2 == 0:
    print("Even")
else:
    print("Odd")
```

## if-elif-else
```python
if marks >= 90:
    grade = "A"
elif marks >= 75:
    grade = "B"
else:
    grade = "C"
```

## Ternary Expression
```python
status = "Adult" if age >= 18 else "Minor"
```

---

# 15. Loops

## for Loop
```python
for i in range(5):
    print(i)
```

## Iterating Collections
```python
for item in [1, 2, 3]:
    print(item)

for key, value in user.items():
    print(key, value)
```

## while Loop
```python
i = 0
while i < 5:
    print(i)
    i += 1
```

## break, continue, pass
```python
break     # exit loop
continue  # skip current iteration
pass      # do nothing
```

## enumerate
```python
for index, value in enumerate(["a", "b"]):
    print(index, value)
```

## zip
```python
names = ["A", "B"]
ages = [20, 30]

for name, age in zip(names, ages):
    print(name, age)
```

---

# 16. Functions

## Defining Function
```python
def greet():
    print("Hello")
```

## Parameters and Return
```python
def add(a, b):
    return a + b
```

## Default Arguments
```python
def greet(name="Guest"):
    print(f"Hello {name}")
```

## Keyword Arguments
```python
def info(name, age):
    print(name, age)

info(age=25, name="Ravi")
```

## Variable-Length Arguments
```python
def add_all(*args):
    return sum(args)

def user_info(**kwargs):
    print(kwargs)
```

## Argument Order
1. Normal parameters
2. `*args`
3. Keyword parameters
4. `**kwargs`

## Return Multiple Values
```python
def min_max(nums):
    return min(nums), max(nums)
```

---

# 17. Lambda Functions

## Syntax
```python
lambda arguments: expression
```

## Example
```python
square = lambda x: x * x
```

## Use with map/filter/sorted
```python
nums = [1, 2, 3, 4]

list(map(lambda x: x * 2, nums))
list(filter(lambda x: x % 2 == 0, nums))
```

---

# 18. Scope and Namespaces

## LEGB Rule
1. Local
2. Enclosing
3. Global
4. Built-in

## global Keyword
```python
x = 10

def change():
    global x
    x = 20
```

## nonlocal Keyword
```python
def outer():
    x = 10
    def inner():
        nonlocal x
        x = 20
```

---

# 19. Comprehensions

## List Comprehension
```python
squares = [x*x for x in range(5)]
```

## With Condition
```python
evens = [x for x in range(10) if x % 2 == 0]
```

## Nested Comprehension
```python
matrix = [[1, 2], [3, 4]]
flat = [x for row in matrix for x in row]
```

## Dictionary Comprehension
```python
square_dict = {x: x*x for x in range(5)}
```

## Set Comprehension
```python
unique = {x % 3 for x in range(10)}
```

---

# 20. Object-Oriented Programming

## Class and Object
```python
class Student:
    def __init__(self, name):
        self.name = name

    def greet(self):
        print(f"Hello, {self.name}")

s = Student("Amit")
s.greet()
```

## Constructor
```python
def __init__(self):
    pass
```

## self
Refers to current instance.

## Instance Variables
Specific to each object.

## Class Variables
Shared by all instances.

```python
class Employee:
    company = "ABC"

    def __init__(self, name):
        self.name = name
```

---

# 21. Inheritance

## Single Inheritance
```python
class Animal:
    def eat(self):
        print("Eating")

class Dog(Animal):
    def bark(self):
        print("Barking")
```

## Multilevel Inheritance
```python
class A:
    pass

class B(A):
    pass

class C(B):
    pass
```

## Multiple Inheritance
```python
class A:
    pass

class B:
    pass

class C(A, B):
    pass
```

## super()
```python
class Parent:
    def __init__(self):
        print("Parent init")

class Child(Parent):
    def __init__(self):
        super().__init__()
```

## Method Resolution Order
```python
ClassName.__mro__
```

---

# 22. Polymorphism

## Method Overriding
```python
class Animal:
    def sound(self):
        print("Some sound")

class Dog(Animal):
    def sound(self):
        print("Bark")
```

## Duck Typing
If it walks like a duck and quacks like a duck, it is a duck.

---

# 23. Encapsulation

## Access Modifiers in Python
- Public: `name`
- Protected: `_name`
- Private: `__name`

## Example
```python
class BankAccount:
    def __init__(self):
        self.__balance = 0

    def deposit(self, amount):
        self.__balance += amount
```

---

# 24. Abstraction

## Abstract Class
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def area(self):
        return 3.14 * 2 * 2
```

---

# 25. Special Methods / Dunder Methods

## Common Dunder Methods
```python
__init__
__str__
__repr__
__len__
__eq__
__lt__
__add__
```

## Example
```python
class Book:
    def __init__(self, title):
        self.title = title

    def __str__(self):
        return self.title

    def __len__(self):
        return len(self.title)
```

---

# 26. Class Methods, Static Methods, Property

## Class Method
```python
class Employee:
    count = 0

    @classmethod
    def increase(cls):
        cls.count += 1
```

## Static Method
```python
class MathUtils:
    @staticmethod
    def add(a, b):
        return a + b
```

## Property Decorator
```python
class Person:
    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Invalid age")
        self._age = value
```

---

# 27. Dataclasses

## Purpose
Reduce boilerplate for classes that mostly store data.

```python
from dataclasses import dataclass

@dataclass
class Student:
    name: str
    age: int
```

## Benefits
Auto-generates:
- `__init__`
- `__repr__`
- `__eq__`

---

# 28. Exception Handling

## Basic Syntax
```python
try:
    x = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
finally:
    print("Always runs")
```

## Multiple Exceptions
```python
try:
    value = int("abc")
except ValueError:
    print("Invalid value")
except Exception as e:
    print(e)
```

## else Block
```python
try:
    x = 10
except:
    print("Error")
else:
    print("No error")
```

## Raising Exceptions
```python
raise ValueError("Invalid input")
```

## Custom Exception
```python
class InvalidAgeError(Exception):
    pass

def check_age(age):
    if age < 18:
        raise InvalidAgeError("Not eligible")
```

## Exception Hierarchy
- Base class: `BaseException`
- Common: `Exception`
- Examples:
  - `ValueError`
  - `TypeError`
  - `KeyError`
  - `IndexError`
  - `AttributeError`
  - `FileNotFoundError`

---

# 29. File Handling

## Open File
```python
file = open("test.txt", "r")
content = file.read()
file.close()
```

## Better Way
```python
with open("test.txt", "r") as file:
    content = file.read()
```

## Modes
- `r` read
- `w` write
- `a` append
- `r+` read/write
- `b` binary

## Reading Methods
```python
read()
readline()
readlines()
```

## Writing
```python
with open("test.txt", "w") as file:
    file.write("Hello Python")
```

---

# 30. Modules and Packages

## Importing Modules
```python
import math
from math import sqrt
import numpy as np
from datetime import datetime
```

## Creating Module
File: `utils.py`
```python
def greet():
    return "Hello"
```

Use:
```python
import utils
utils.greet()
```

## Package Structure
```
project/
    package/
        __init__.py
        module.py
```

## `if __name__ == "__main__":`
Runs code only when script is executed directly.

```python
if __name__ == "__main__":
    print("Direct execution")
```

---

# 31. Iterators

## Iterator Protocol
Methods:
- `__iter__`
- `__next__`

## Example
```python
nums = [1, 2, 3]
it = iter(nums)

next(it)
```

## Custom Iterator
```python
class Counter:
    def __init__(self, limit):
        self.limit = limit
        self.current = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.current < self.limit:
            self.current += 1
            return self.current
        raise StopIteration
```

---

# 32. Generators

## What is a Generator?
A function that yields values one at a time.

## Example
```python
def count_up(n):
    i = 0
    while i < n:
        yield i
        i += 1

for num in count_up(5):
    print(num)
```

## Generator Expression
```python
squares = (x*x for x in range(5))
```

## Benefits
- Memory efficient
- Lazy evaluation

---

# 33. Decorators

## What is a Decorator?
A function that modifies another function.

## Example
```python
def my_decorator(func):
    def wrapper():
        print("Before")
        func()
        print("After")
    return wrapper

@my_decorator
def say_hello():
    print("Hello")
```

## Decorator with Arguments
```python
def repeat(times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(times):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat(3)
def greet():
    print("Hi")
```

## functools.wraps
Preserves metadata.

```python
from functools import wraps
```

---

# 34. Context Managers

## Purpose
Manage resources using `with`.

## Custom Context Manager
```python
class MyContext:
    def __enter__(self):
        print("Enter")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("Exit")
```

## Using contextlib
```python
from contextlib import contextmanager

@contextmanager
def managed():
    print("Start")
    yield
    print("End")
```

---

# 35. Functional Programming Tools

## map
```python
list(map(str, [1, 2, 3]))
```

## filter
```python
list(filter(lambda x: x > 2, [1, 2, 3]))
```

## reduce
```python
from functools import reduce
reduce(lambda a, b: a + b, [1, 2, 3])
```

## sorted with key
```python
sorted(users, key=lambda user: user["age"])
```

---

# 36. Important Standard Libraries

## os
```python
import os
os.getcwd()
os.listdir()
os.makedirs("folder", exist_ok=True)
```

## pathlib
```python
from pathlib import Path
path = Path("test.txt")
path.exists()
path.read_text()
```

## sys
```python
import sys
sys.argv
sys.version
```

## datetime
```python
from datetime import datetime, date, timedelta

now = datetime.now()
today = date.today()
future = today + timedelta(days=5)
```

## json
```python
import json

data = {"name": "Amit", "age": 25}
json_string = json.dumps(data)
parsed = json.loads(json_string)
```

## math
```python
import math
math.sqrt(16)
math.pi
```

## random
```python
import random
random.randint(1, 10)
random.choice([1, 2, 3])
```

## collections
Useful containers:
- `Counter`
- `defaultdict`
- `namedtuple`
- `deque`
- `OrderedDict`

### Counter
```python
from collections import Counter
Counter(["a", "b", "a"])
```

### defaultdict
```python
from collections import defaultdict
d = defaultdict(int)
```

### namedtuple
```python
from collections import namedtuple
Point = namedtuple("Point", ["x", "y"])
p = Point(1, 2)
```

### deque
```python
from collections import deque
q = deque()
q.append(1)
q.appendleft(0)
```

## itertools
Useful iterators:
- `chain`
- `cycle`
- `count`
- `combinations`
- `permutations`
- `groupby`

## functools
- `lru_cache`
- `reduce`
- `partial`
- `wraps`

### lru_cache
```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)
```

---

# 37. Regular Expressions

## Import
```python
import re
```

## Common Functions
```python
re.search()
re.match()
re.findall()
re.finditer()
re.sub()
```

## Example
```python
text = "Contact: support@example.com"
emails = re.findall(r"[\w\.-]+@[\w\.-]+", text)
```

---

# 38. Type Hinting

## Basic Type Hints
```python
name: str = "Python"
age: int = 30
price: float = 99.99
active: bool = True
```

## Function Hints
```python
def add(a: int, b: int) -> int:
    return a + b
```

## Collection Hints
```python
from typing import List, Dict, Tuple, Set, Optional

def process(items: List[int]) -> Optional[int]:
    return None
```

## Modern Python 3.9+
```python
def get_items() -> list[int]:
    return [1, 2, 3]

def get_user() -> dict[str, int]:
    return {"age": 25}
```

---

# 39. Pattern Matching

## Python 3.10+
```python
status = 404

match status:
    case 200:
        print("OK")
    case 404:
        print("Not Found")
    case _:
        print("Other")
```

---

# 40. Virtual Environments

## Why Use Virtual Environments?
Isolate project dependencies.

## Create
```bash
python -m venv venv
```

## Activate
### Windows
```bash
venv\Scripts\activate
```

### macOS/Linux
```bash
source venv/bin/activate
```

## Deactivate
```bash
deactivate
```

---

# 41. pip and Package Management

## Install Package
```bash
pip install requests
```

## Install Specific Version
```bash
pip install requests==2.31.0
```

## Upgrade
```bash
pip install --upgrade requests
```

## List Packages
```bash
pip list
```

## Freeze Requirements
```bash
pip freeze > requirements.txt
```

## Install from Requirements
```bash
pip install -r requirements.txt
```

---

# 42. Concurrency in Python

## Threading
Good for I/O-bound tasks.

```python
import threading

def task():
    print("Running")

t = threading.Thread(target=task)
t.start()
t.join()
```

## Multiprocessing
Good for CPU-bound tasks.

```python
from multiprocessing import Process

def worker():
    print("Process running")

p = Process(target=worker)
p.start()
p.join()
```

## GIL
The Global Interpreter Lock allows only one thread to execute Python bytecode at a time.

- Threading is useful for I/O-bound tasks.
- Multiprocessing is better for CPU-bound tasks.

## asyncio
For asynchronous programming.

```python
import asyncio

async def hello():
    print("Hello")
    await asyncio.sleep(1)
    print("World")

asyncio.run(hello())
```

---

# 43. Testing in Python

## unittest Example
```python
import unittest

def add(a, b):
    return a + b

class TestAdd(unittest.TestCase):
    def test_add(self):
        self.assertEqual(add(2, 3), 5)

if __name__ == "__main__":
    unittest.main()
```

## pytest Example
```python
def test_add():
    assert add(2, 3) == 5
```

Run:
```bash
pytest
```

---

# 44. Object-Oriented Important Concepts

## Composition
Has-a relationship.

```python
class Engine:
    def start(self):
        return "Engine started"

class Car:
    def __init__(self):
        self.engine = Engine()
```

## Association
Relationship between objects.

## Aggregation
Weak relationship, objects can exist independently.

## Method Overloading
Not supported directly; use default arguments or `*args`.

## Operator Overloading
Use dunder methods like `__add__`, `__eq__`.

---

# 45. Important Built-in Functions

```python
print()
len()
type()
id()
isinstance()
range()
enumerate()
zip()
map()
filter()
sorted()
sum()
min()
max()
abs()
round()
input()
open()
```

---

# 46. Important Python Keywords

```python
False, None, True
and, or, not
if, elif, else
for, while, break, continue
def, return, lambda
class, pass
import, from, as
try, except, finally, raise
global, nonlocal
with, yield
assert, del
in, is
```

---

# 47. Common Python Pitfalls

## Mutable Default Arguments
Avoid this:
```python
def add_item(item, items=[]):
    items.append(item)
    return items
```

Use this:
```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

## == vs is
- `==` compares value
- `is` compares identity

## Modifying List While Iterating
Can cause unexpected behavior.

## Integer Caching
Small integers are cached, but do not rely on it.

---

# 48. Best Practices

## PEP 8 Style
- Use 4 spaces for indentation
- Use snake_case for functions/variables
- Use PascalCase for classes
- Use UPPER_CASE for constants

## Clean Code
- Keep functions small
- Use meaningful names
- Avoid global variables
- Use type hints where useful
- Write docstrings
- Handle exceptions properly
- Use virtual environments
- Prefer list/dict comprehensions when readable

## Docstring Example
```python
def add(a, b):
    """
    Returns the sum of two numbers.
    """
    return a + b
```

---

# 49. Python Project Structure Example

```
project/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   └── utils.py
│
├── tests/
│   └── test_main.py
│
├── requirements.txt
├── README.md
└── venv/
```

---

# 50. Important Interview Questions

## Q1. Is Python compiled or interpreted?
Python source code is compiled into bytecode and then executed by the Python interpreter.

## Q2. What are mutable and immutable types?
### Mutable
- list
- dict
- set

### Immutable
- int
- float
- str
- tuple
- bool

## Q3. Difference between list and tuple?
| List | Tuple |
|------|-------|
| Mutable | Immutable |
| Slower | Faster |
| Uses more memory | Uses less memory |

## Q4. Difference between set and list?
- List allows duplicates
- Set does not allow duplicates

## Q5. What is PEP 8?
Python style guide.

## Q6. What is GIL?
Global Interpreter Lock that restricts multiple native threads from executing Python bytecode simultaneously.

## Q7. What is the difference between `append()` and `extend()`?
- `append()` adds one element
- `extend()` adds multiple elements

## Q8. What is the difference between `remove()`, `pop()`, and `del`?
- `remove(value)` removes by value
- `pop(index)` removes by index and returns value
- `del` removes variable/index/object

## Q9. What is the difference between shallow copy and deep copy?
- Shallow copy copies references
- Deep copy copies objects recursively

## Q10. What are decorators?
Functions that modify behavior of other functions.

## Q11. What are generators?
Functions that use `yield` to produce values lazily.

## Q12. What is the difference between `range()` and `xrange()`?
- `xrange()` was in Python 2
- Python 3 uses `range()`

## Q13. What is the use of `__init__`?
Constructor method used to initialize object state.

## Q14. What is the difference between class method and static method?
- Class method receives class as first argument
- Static method does not receive class or instance automatically

## Q15. What is the difference between `input()` and `raw_input()`?
- `raw_input()` was Python 2
- Python 3 uses `input()`

---

# 51. Quick Comparison Tables

## List vs Tuple vs Set vs Dictionary

| Feature | List | Tuple | Set | Dictionary |
|---------|------|-------|-----|------------|
| Ordered | Yes | Yes | No | Yes |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Yes | Yes | No | Keys unique |
| Syntax | `[]` | `()` | `{}` | `{key: value}` |

## `==` vs `is`

| Operator | Checks |
|----------|--------|
| `==` | Value equality |
| `is` | Identity/reference equality |

## `sort()` vs `sorted()`

| Method | Returns |
|--------|---------|
| `list.sort()` | Sorts list in place |
| `sorted()` | Returns new sorted list |

## `str` vs `repr`

| Method | Purpose |
|--------|---------|
| `__str__` | Readable output |
| `__repr__` | Developer/debug output |

---

# 52. Mini Cheat Sheet

## Variables
```python
x = 10
name = "Python"
```

## Conditions
```python
if x > 0:
    print("Positive")
elif x == 0:
    print("Zero")
else:
    print("Negative")
```

## Loops
```python
for i in range(5):
    print(i)
```

## Function
```python
def add(a, b):
    return a + b
```

## Class
```python
class Person:
    def __init__(self, name):
        self.name = name
```

## Exception
```python
try:
    x = 1 / 0
except ZeroDivisionError:
    print("Error")
```

## File
```python
with open("file.txt", "r") as f:
    data = f.read()
```

## List Comprehension
```python
[x * x for x in range(5)]
```

---

# 53. Final One-Liners

- Python is dynamically typed.
- Python is interpreted.
- Indentation is mandatory.
- Lists are mutable.
- Tuples are immutable.
- Sets do not allow duplicates.
- Dictionaries store key-value pairs.
- Strings are immutable.
- `None` represents absence of value.
- `self` refers to current instance.
- `__init__` is constructor.
- `lambda` creates anonymous functions.
- Generators use `yield`.
- Decorators modify function behavior.
- Context managers use `with`.
- GIL limits CPU-bound threading.
- `virtualenv` isolates dependencies.
- `pip` installs packages.
- `pytest` and `unittest` are used for testing.
- Type hints improve code clarity.

---

# 54. Complete Revision Checklist

## Basics
- [ ] Variables
- [ ] Data types
- [ ] Operators
- [ ] Strings
- [ ] Lists
- [ ] Tuples
- [ ] Sets
- [ ] Dictionaries
- [ ] Conditions
- [ ] Loops
- [ ] Functions

## Intermediate
- [ ] Comprehensions
- [ ] Exception handling
- [ ] File handling
- [ ] Modules and packages
- [ ] Iterators
- [ ] Generators
- [ ] Decorators
- [ ] Context managers

## OOP
- [ ] Classes and objects
- [ ] Inheritance
- [ ] Polymorphism
- [ ] Encapsulation
- [ ] Abstraction
- [ ] Dunder methods
- [ ] Class/static/instance methods

## Advanced
- [ ] Type hints
- [ ] Dataclasses
- [ ] Pattern matching
- [ ] Concurrency
- [ ] asyncio
- [ ] Testing
- [ ] Virtual environments
- [ ] Standard libraries
