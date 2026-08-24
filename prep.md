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


# Complete DBMS Revision Document
# 3. DBMS Introduction

## What is a Database?
A **database** is an organized collection of structured data that can be easily accessed, managed, and updated.

## What is DBMS?
A **Database Management System (DBMS)** is software used to create, manage, and control databases.

Examples:
- MySQL
- PostgreSQL
- Oracle
- SQL Server
- MongoDB
- SQLite

---

# 2. File System vs DBMS

## Problems with File System
- Data redundancy
- Data inconsistency
- Poor security
- Difficulty in accessing data
- Data isolation
- Integrity problems
- Atomicity issues
- Concurrent access problems

## Advantages of DBMS
- Data independence
- Reduced redundancy
- Improved security
- Data integrity
- Concurrent access
- Backup and recovery
- Structured data management

## Disadvantages of DBMS
- High cost
- Complexity
- Large size
- Performance overhead
- Dependence on DBMS vendor

---

# 3. DBMS Users

## Types of Users
1. **End Users**
   - Use applications to access data
2. **Application Programmers**
   - Write programs to interact with database
3. **Database Administrator (DBA)**
   - Manages database system
4. **System Analysts/Designers**
   - Design database structure

## Responsibilities of DBA
- Schema design
- Performance tuning
- Security management
- Backup and recovery
- User management
- Monitoring and maintenance

---

# 4. Database Architecture

## Centralized Architecture
All data is stored and processed in one central system.

## Client-Server Architecture
- Client: Requests data
- Server: Provides data and services

## Two-Tier Architecture
Client directly communicates with database server.

## Three-Tier Architecture
1. **Presentation Layer**
   - User interface
2. **Application Layer**
   - Business logic
3. **Database Layer**
   - Data storage

## Advantages of 3-Tier Architecture
- Better security
- Scalability
- Maintainability
- Data independence

---

# 5. Data Independence

## Physical Data Independence
Changes in physical storage do not affect logical schema.

Example:
- Changing indexing strategy
- Changing file organization

## Logical Data Independence
Changes in logical schema do not affect external views or applications.

Example:
- Adding new attributes
- Splitting tables

---

# 6. Data Models

## What is a Data Model?
A data model defines how data is structured, stored, and manipulated.

## Types of Data Models
1. **Hierarchical Model**
   - Tree-like structure
2. **Network Model**
   - Graph-like structure
3. **Relational Model**
   - Tables with rows and columns
4. **Entity-Relationship Model**
   - Conceptual model using entities and relationships
5. **Object-Oriented Model**
   - Data stored as objects
6. **Document Model**
   - JSON-like documents
7. **Key-Value Model**
   - Simple key-value pairs
8. **Graph Model**
   - Nodes and edges

---

# 7. Relational Model

## Core Concepts
- **Relation**: Table
- **Tuple**: Row
- **Attribute**: Column
- **Domain**: Set of allowed values
- **Schema**: Structure of table
- **Instance**: Current data in table

## Relation Properties
- Each table has a unique name
- Each cell contains atomic value
- Each row is unique
- Row order is not important
- Column order is not important

## Degree
Number of attributes in a table.

## Cardinality
Number of tuples in a table.

---

# 8. Keys in DBMS

## Primary Key
Uniquely identifies each row.

- Cannot be NULL
- Must be unique

## Candidate Key
Any attribute or set of attributes that can uniquely identify a row.

## Alternate Key
Candidate keys that are not chosen as primary key.

## Composite Key
Primary key made of multiple attributes.

## Foreign Key
References primary key of another table.

Used for:
- Referential integrity
- Relationship between tables

## Super Key
Set of attributes that uniquely identifies a tuple.

## Surrogate Key
System-generated unique key, often auto-increment.

---

# 9. Integrity Constraints

## Domain Constraint
Ensures values are valid for the data type.

## Entity Integrity
Primary key cannot be NULL.

## Referential Integrity
Foreign key must match an existing primary key or be NULL.

## Semantic Integrity
Business rules enforced by application or constraints.

---

# 10. ER Model

## What is ER Model?
Entity-Relationship model is a conceptual data model used in database design.

## Entity
A real-world object.

Example:
- Student
- Course
- Employee

## Entity Types
1. **Strong Entity**
   - Has its own primary key
2. **Weak Entity**
   - Depends on another entity
   - Identified using foreign key

## Attributes
Properties of an entity.

### Types of Attributes
- Simple
- Composite
- Single-valued
- Multi-valued
- Derived
- Key attribute

Example:
- Student: `RollNo`, `Name`, `DOB`, `Phone`

## Relationship
Association between entities.

Example:
- Student **enrolls in** Course

## Relationship Types
1. **One-to-One**
2. **One-to-Many**
3. **Many-to-Many**

## Mapping Cardinality
- 1:1
- 1:N
- N:1
- M:N

## Participation
1. **Total Participation**
   - Every entity must participate
2. **Partial Participation**
   - Some entities participate

## Extended ER Concepts
- Generalization
- Specialization
- Aggregation
- Inheritance

---

# 11. ER to Relational Mapping

## Strong Entity to Table
Each strong entity becomes a table.

## Weak Entity to Table
Weak entity becomes a table with foreign key of owner entity.

## One-to-Many Relationship
Place foreign key on the “many” side.

## Many-to-Many Relationship
Create a separate relation/table with foreign keys of both entities.

## Multi-valued Attribute
Create separate table.

## Derived Attribute
Usually not stored; calculated when needed.

---

# 12. Relational Algebra

## Basic Operations
1. **Select (σ)**
   - Selects rows based on condition
2. **Project (π)**
   - Selects columns
3. **Union (∪)**
4. **Intersection (∩)**
5. **Set Difference (−)**
6. **Cartesian Product (×)**
7. **Rename (ρ)**

## Join Operations
### Cross Join
Cartesian product of two tables.

### Inner Join
Returns matching rows.

### Natural Join
Joins based on common attributes.

### Left Outer Join
Returns all rows from left table and matched rows from right table.

### Right Outer Join
Returns all rows from right table and matched rows from left table.

### Full Outer Join
Returns all rows when there is match in either table.

## Division
Used for queries like “find all students who have taken all courses”.

---

# 13. SQL Overview

## What is SQL?
SQL stands for **Structured Query Language**.

It is used to communicate with relational databases.

## SQL Commands Categories

| Category | Commands |
|----------|----------|
| DDL | CREATE, ALTER, DROP, TRUNCATE |
| DML | INSERT, UPDATE, DELETE |
| DQL | SELECT |
| DCL | GRANT, REVOKE |
| TCL | COMMIT, ROLLBACK, SAVEPOINT |

---

# 14. DDL Commands

## CREATE TABLE
```sql
CREATE TABLE Student (
    roll_no INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    age INT,
    dept_id INT
);
```

## ALTER TABLE
```sql
ALTER TABLE Student
ADD email VARCHAR(100);

ALTER TABLE Student
MODIFY COLUMN name VARCHAR(100);

ALTER TABLE Student
DROP COLUMN email;
```

## DROP TABLE
```sql
DROP TABLE Student;
```

## TRUNCATE TABLE
```sql
TRUNCATE TABLE Student;
```

---

# 15. DML Commands

## INSERT
```sql
INSERT INTO Student (roll_no, name, age, dept_id)
VALUES (1, 'Amit', 21, 101);
```

## UPDATE
```sql
UPDATE Student
SET age = 22
WHERE roll_no = 1;
```

## DELETE
```sql
DELETE FROM Student
WHERE roll_no = 1;
```

---

# 16. DELETE vs TRUNCATE vs DROP

| Command | Effect |
|---------|--------|
| DELETE | Deletes rows, can use WHERE, can be rolled back |
| TRUNCATE | Removes all rows, faster, usually cannot use WHERE |
| DROP | Removes table structure and data |

---

# 17. SQL Constraints

## Common Constraints
- `PRIMARY KEY`
- `FOREIGN KEY`
- `UNIQUE`
- `NOT NULL`
- `CHECK`
- `DEFAULT`

## Example
```sql
CREATE TABLE Employee (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    salary DECIMAL(10,2) CHECK (salary > 0),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
);
```

---

# 18. SELECT Query

## Basic Query
```sql
SELECT * FROM Student;
```

## Selected Columns
```sql
SELECT name, age FROM Student;
```

## WHERE Clause
```sql
SELECT * FROM Student
WHERE age > 20;
```

## Operators
```sql
=, <>, !=, >, <, >=, <=
AND, OR, NOT
IN, BETWEEN, LIKE, IS NULL
```

## LIKE Examples
```sql
WHERE name LIKE 'A%';
WHERE name LIKE '%a';
WHERE name LIKE '_a%';
```

## Sorting
```sql
SELECT * FROM Student
ORDER BY age DESC;
```

## Distinct
```sql
SELECT DISTINCT dept_id FROM Student;
```

---

# 19. Aggregate Functions

```sql
COUNT()
SUM()
AVG()
MIN()
MAX()
```

Example:
```sql
SELECT COUNT(*) FROM Student;
SELECT AVG(age) FROM Student;
```

---

# 20. GROUP BY and HAVING

## GROUP BY
```sql
SELECT dept_id, COUNT(*)
FROM Student
GROUP BY dept_id;
```

## HAVING
Used to filter groups.

```sql
SELECT dept_id, COUNT(*)
FROM Student
GROUP BY dept_id
HAVING COUNT(*) > 5;
```

## WHERE vs HAVING

| WHERE | HAVING |
|-------|--------|
| Filters rows | Filters groups |
| Used before grouping | Used after grouping |

---

# 21. Joins in SQL

## Inner Join
```sql
SELECT Student.name, Department.dept_name
FROM Student
INNER JOIN Department ON Student.dept_id = Department.dept_id;
```

## Left Join
```sql
SELECT *
FROM Student
LEFT JOIN Department ON Student.dept_id = Department.dept_id;
```

## Right Join
```sql
SELECT *
FROM Student
RIGHT JOIN Department ON Student.dept_id = Department.dept_id;
```

## Full Outer Join
```sql
SELECT *
FROM Student
FULL OUTER JOIN Department ON Student.dept_id = Department.dept_id;
```

## Cross Join
```sql
SELECT *
FROM Student
CROSS JOIN Department;
```

## Self Join
```sql
SELECT e1.name, e2.manager_name
FROM Employee e1
JOIN Employee e2 ON e1.manager_id = e2.emp_id;
```

---

# 22. Subqueries

## Simple Subquery
```sql
SELECT name
FROM Student
WHERE dept_id = (
    SELECT dept_id
    FROM Department
    WHERE dept_name = 'CSE'
);
```

## Correlated Subquery
Depends on outer query.

```sql
SELECT name
FROM Student s
WHERE age > (
    SELECT AVG(age)
    FROM Student
    WHERE dept_id = s.dept_id
);
```

## EXISTS
```sql
SELECT name
FROM Student s
WHERE EXISTS (
    SELECT 1
    FROM Enrollment e
    WHERE e.roll_no = s.roll_no
);
```

---

# 23. Set Operations

```sql
SELECT city FROM Student
UNION
SELECT city FROM Employee;
```

## Set Operators
- `UNION`
- `UNION ALL`
- `INTERSECT`
- `EXCEPT` / `MINUS`

---

# 24. Views

## What is a View?
A virtual table based on a query.

## Create View
```sql
CREATE VIEW StudentView AS
SELECT roll_no, name
FROM Student;
```

## Use View
```sql
SELECT * FROM StudentView;
```

## Advantages
- Security
- Simplicity
- Logical abstraction

---

# 25. Indexes

## What is an Index?
A database object used to speed up data retrieval.

## Create Index
```sql
CREATE INDEX idx_student_name
ON Student(name);
```

## Drop Index
```sql
DROP INDEX idx_student_name;
```

## Advantages
- Faster searching
- Improved query performance

## Disadvantages
- Extra storage
- Slower insert/update/delete

---

# 26. Types of Indexes

## Primary Index
Created automatically on primary key in many databases.

## Secondary Index
Created on non-primary key columns.

## Clustered Index
Determines physical order of rows.

## Non-Clustered Index
Stores index separately from data.

## Dense Index
Index entry for every search key value.

## Sparse Index
Index entry for only some values.

## Composite Index
Index on multiple columns.

---

# 27. Transactions

## What is a Transaction?
A logical unit of work consisting of one or more database operations.

## Example
Transfer money from one account to another.

```sql
BEGIN TRANSACTION;

UPDATE Account SET balance = balance - 100 WHERE acc_id = 1;
UPDATE Account SET balance = balance + 100 WHERE acc_id = 2;

COMMIT;
```

---

# 28. ACID Properties

## Atomicity
All operations complete successfully or none.

## Consistency
Database moves from one valid state to another.

## Isolation
Transactions do not interfere with each other.

## Durability
Committed changes are permanent.

---

# 29. Transaction States

1. Active
2. Partially committed
3. Committed
4. Failed
5. Aborted
6. Terminated

---

# 30. Concurrency Control

## Why Needed?
Multiple users may access database simultaneously.

## Problems Without Concurrency Control
- Dirty read
- Lost update
- Non-repeatable read
- Phantom read

---

# 31. Schedule and Serializability

## Schedule
Sequence of operations from one or more transactions.

## Types of Schedules
1. Serial schedule
2. Concurrent schedule

## Conflict Serializability
A schedule is conflict serializable if it can be transformed into a serial schedule by swapping non-conflicting operations.

## View Serializability
Based on read/write behavior of transactions.

## Precedence Graph
Used to detect cycles.
- If no cycle: serializable
- If cycle exists: not conflict serializable

---

# 32. Concurrency Control Techniques

## Lock-Based Protocol
Uses locks on data items.

### Lock Types
- Shared lock: read
- Exclusive lock: write

## Two-Phase Locking (2PL)
1. Growing phase: acquire locks
2. Shrinking phase: release locks

## Strict Two-Phase Locking
Holds all exclusive locks until commit.

## Timestamp Ordering
Each transaction gets a timestamp.

## Deadlock
Two or more transactions wait indefinitely for each other.

## Deadlock Handling
- Detection
- Prevention
- Timeout
- Rollback

---

# 33. Isolation Levels in SQL

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|----------------|------------|---------------------|--------------|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | Not possible | Possible | Possible |
| REPEATABLE READ | Not possible | Not possible | Possible |
| SERIALIZABLE | Not possible | Not possible | Not possible |

---

# 34. Normalization

## What is Normalization?
Process of organizing data to reduce redundancy and improve integrity.

## Why Normalization?
- Remove data redundancy
- Avoid insertion, update, deletion anomalies
- Improve data integrity

---

# 35. Functional Dependency

## Definition
If `A -> B`, then value of A determines value of B.

Example:
```text
RollNo -> Name
DeptID -> DeptName
```

## Armstrong's Axioms
1. Reflexivity
2. Augmentation
3. Transitivity

## Closure
Set of attributes determined by a given set of attributes.

Example:
If `A -> B` and `B -> C`, then `A -> C`.

---

# 36. Normal Forms

## 1NF
- Attributes contain atomic values
- No repeating groups
- Each column contains single value

## 2NF
- Must be in 1NF
- No partial dependency

## 3NF
- Must be in 2NF
- No transitive dependency

## BCNF
- For every dependency `X -> Y`, X must be a super key

## 4NF
- Must be in BCNF
- No multi-valued dependency

## 5NF
- Deals with join dependency
- Also called Project-Join Normal Form

---

# 37. Decomposition

## Lossless Join Decomposition
No spurious tuples after joining decomposed tables.

## Dependency Preservation
Functional dependencies should be preserved.

## Ideal Decomposition
- Lossless join
- Dependency preserving
- Reduces redundancy

---

# 38. Denormalization

## What is Denormalization?
Adding redundancy intentionally to improve performance.

## When Used?
- Read-heavy systems
- Data warehousing
- Complex joins are expensive

## Risks
- Data inconsistency
- Update anomalies

---

# 39. Query Processing

## Steps
1. Parsing
2. Binding
3. Optimization
4. Execution

## Query Optimizer
Chooses best execution plan.

## Types of Optimization
- Rule-based
- Cost-based

---

# 40. Join Algorithms

## Nested Loop Join
Simple but slow for large tables.

## Hash Join
Good for equality joins.

## Sort-Merge Join
Sort both inputs and merge.

---

# 41. Database Security

## Security Measures
- Authentication
- Authorization
- Encryption
- Auditing
- Backup and recovery
- Access control

## SQL Commands
```sql
GRANT SELECT, INSERT ON Student TO user1;
REVOKE INSERT ON Student FROM user1;
```

## Roles
```sql
CREATE ROLE manager;
GRANT SELECT ON Employee TO manager;
GRANT manager TO user1;
```

---

# 42. Backup and Recovery

## Why Backup?
To protect against data loss.

## Types of Backup
1. Full backup
2. Incremental backup
3. Differential backup

## Recovery Techniques
- Log-based recovery
- Checkpoint recovery
- Shadow paging

---

# 43. Stored Procedures

## What is a Stored Procedure?
A set of SQL statements stored in the database.

## Example
```sql
CREATE PROCEDURE GetStudents()
BEGIN
    SELECT * FROM Student;
END;
```

## Advantages
- Reusability
- Security
- Performance
- Reduced network traffic

---

# 44. Functions

## User-Defined Function
Returns a value.

Example:
```sql
CREATE FUNCTION get_total(a INT, b INT)
RETURNS INT
BEGIN
    RETURN a + b;
END;
```

---

# 45. Triggers

## What is a Trigger?
A database object automatically executed when an event occurs.

## Example
```sql
CREATE TRIGGER before_insert_student
BEFORE INSERT ON Student
FOR EACH ROW
BEGIN
    SET NEW.created_at = NOW();
END;
```

## Types
- BEFORE INSERT
- AFTER INSERT
- BEFORE UPDATE
- AFTER UPDATE
- BEFORE DELETE
- AFTER DELETE

---

# 46. Cursors

## What is a Cursor?
Used to process rows one at a time.

## Cursor Steps
1. Declare
2. Open
3. Fetch
4. Close

---

# 47. NoSQL Databases

## What is NoSQL?
NoSQL databases are non-relational or semi-relational databases.

## Types
1. Key-Value
2. Document
3. Column-family
4. Graph

## Examples
- MongoDB
- Redis
- Cassandra
- Neo4j

## When to Use NoSQL?
- Flexible schema
- Large-scale distributed systems
- High write throughput
- Semi-structured data

---

# 48. CAP Theorem

In distributed systems, you can have at most two of:

1. **Consistency**
2. **Availability**
3. **Partition Tolerance**

---

# 49. OLTP vs OLAP

| Feature | OLTP | OLAP |
|---------|------|------|
| Purpose | Transactions | Analysis |
| Data | Current | Historical |
| Schema | Normalized | Denormalized |
| Operations | Insert/Update/Delete | Read-heavy |
| Users | Operational users | Analysts |

---

# 50. Data Warehousing

## What is Data Warehouse?
A large repository of historical data for analysis.

## Components
- ETL
- Data warehouse
- Data marts
- OLAP tools

## ETL
Extract, Transform, Load.

## Star Schema
- Fact table in center
- Dimension tables around it

## Snowflake Schema
- Normalized dimension tables

---

# 51. Database Design Process

## Steps
1. Requirement analysis
2. Conceptual design
3. Logical design
4. Physical design
5. Implementation
6. Testing
7. Maintenance

---

# 52. Important SQL Examples

## Find Second Highest Salary
```sql
SELECT MAX(salary)
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

## Find Duplicate Records
```sql
SELECT name, COUNT(*)
FROM Employee
GROUP BY name
HAVING COUNT(*) > 1;
```

## Find Employees Without Department
```sql
SELECT *
FROM Employee e
LEFT JOIN Department d ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;
```

## Find Top 5 Salaries
```sql
SELECT *
FROM Employee
ORDER BY salary DESC
LIMIT 5;
```

---

# 53. Important Interview Questions

## Q1. What is DBMS?
Software that manages databases.

## Q2. What is RDBMS?
Relational Database Management System stores data in tables.

## Q3. Difference between DBMS and RDBMS?
- DBMS may not support relationships
- RDBMS supports relational model and keys

## Q4. What is normalization?
Process to reduce redundancy and improve integrity.

## Q5. What is denormalization?
Adding redundancy for performance.

## Q6. What is primary key?
Unique identifier for rows.

## Q7. What is foreign key?
Key that references primary key of another table.

## Q8. What is ACID?
Atomicity, Consistency, Isolation, Durability.

## Q9. What is join?
Combines rows from multiple tables.

## Q10. What is index?
Improves query performance.

## Q11. What is deadlock?
Transactions waiting forever for each other's resources.

## Q12. What is a view?
Virtual table based on query.

## Q13. What is a trigger?
Automatically executed code on database events.

## Q14. What is SQL injection?
Security vulnerability where malicious SQL is executed.

## Q15. How to prevent SQL injection?
Use parameterized queries/prepared statements.

---

# 54. Quick One-Liners

- DBMS manages databases.
- RDBMS stores data in tables.
- Primary key uniquely identifies rows.
- Foreign key creates relationships.
- Normalization reduces redundancy.
- ACID ensures transaction reliability.
- Index improves search speed.
- View is a virtual table.
- Trigger executes automatically.
- Stored procedure is reusable SQL code.
- Transaction is a logical unit of work.
- Concurrency control handles simultaneous access.
- Backup protects against data loss.
- NoSQL is non-relational.
- OLTP is transactional.
- OLAP is analytical.

---

# 55. Final Revision Checklist

## Basic Concepts
- [ ] DBMS introduction
- [ ] File system vs DBMS
- [ ] Data models
- [ ] Database users
- [ ] DBMS architecture
- [ ] Data independence

## ER and Relational Model
- [ ] Entities
- [ ] Attributes
- [ ] Relationships
- [ ] Weak entity
- [ ] ER to relational mapping
- [ ] Keys
- [ ] Integrity constraints

## SQL
- [ ] DDL
- [ ] DML
- [ ] DCL
- [ ] TCL
- [ ] SELECT
- [ ] WHERE
- [ ] GROUP BY
- [ ] HAVING
- [ ] Joins
- [ ] Subqueries
- [ ] Views
- [ ] Indexes

## Normalization
- [ ] Functional dependency
- [ ] 1NF
- [ ] 2NF
- [ ] 3NF
- [ ] BCNF
- [ ] 4NF
- [ ] 5NF
- [ ] Lossless decomposition

## Transactions
- [ ] ACID
- [ ] Schedules
- [ ] Serializability
- [ ] Locking
- [ ] 2PL
- [ ] Deadlock
- [ ] Isolation levels

## Advanced Topics
- [ ] Indexing
- [ ] Query optimization
- [ ] Stored procedures
- [ ] Triggers
- [ ] Functions
- [ ] Security
- [ ] Backup and recovery
- [ ] NoSQL
- [ ] Data warehouse

---

# Complete DSA Revision Document
# 1. What is DSA?

## Data Structure
A **data structure** is a way of organizing and storing data so that it can be accessed and modified efficiently.

## Algorithm
An **algorithm** is a step-by-step procedure to solve a problem.

## Why DSA is Important?
- Improves problem-solving skills
- Reduces time and space complexity
- Essential for coding interviews
- Helps write efficient programs

---

# 2. Complexity Analysis

## Time Complexity
Measures how the running time grows with input size.

## Space Complexity
Measures how much extra memory is used.

## Asymptotic Notations

| Notation | Meaning |
|----------|---------|
| Big-O `O` | Upper bound / worst case |
| Omega `Ω` | Lower bound / best case |
| Theta `Θ` | Tight bound / average exact growth |

---

# 3. Common Time Complexities

| Complexity | Name | Example |
|------------|------|---------|
| `O(1)` | Constant | Array access |
| `O(log n)` | Logarithmic | Binary search |
| `O(n)` | Linear | Linear search |
| `O(n log n)` | Linearithmic | Merge sort |
| `O(n²)` | Quadratic | Bubble sort |
| `O(2ⁿ)` | Exponential | Subsets recursion |
| `O(n!)` | Factorial | Permutations |

---

# 4. Rules for Calculating Complexity

1. Ignore constants  
   `O(2n) = O(n)`

2. Ignore lower-order terms  
   `O(n² + n) = O(n²)`

3. Nested loops often multiply  
   ```text
   for i in n:
       for j in n:
           work
   ```
   Complexity: `O(n²)`

4. Sequential loops add  
   ```text
   O(n) + O(n) = O(n)
   ```

5. Binary search divides input  
   Complexity: `O(log n)`

---

# 5. Space Complexity Basics

## Extra Space
Temporary memory used apart from input.

## Examples
- Iterative sum: `O(1)`
- Recursion depth `n`: `O(n)` stack space
- Hash map of `n` elements: `O(n)`
- Merge sort: `O(n)` auxiliary space
- Quick sort: `O(log n)` average stack space

---

# 6. Recursion

## What is Recursion?
A function calling itself to solve smaller subproblems.

## Key Components
1. Base case
2. Recursive case
3. Progress toward base case

## Example
```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

## Important Points
- Always define base case
- Avoid infinite recursion
- Recursion uses call stack
- Many recursive solutions can be optimized using memoization

---

# 7. Arrays

## What is an Array?
A contiguous block of memory storing elements of the same type.

## Basic Complexities

| Operation | Complexity |
|-----------|------------|
| Access by index | `O(1)` |
| Search | `O(n)` |
| Insert at end | `O(1)` amortized |
| Insert at position | `O(n)` |
| Delete at position | `O(n)` |

---

# 8. Important Array Patterns

## 1. Prefix Sum
Useful for range sum queries.

```python
prefix = [0] * n
prefix[0] = arr[0]

for i in range(1, n):
    prefix[i] = prefix[i - 1] + arr[i]
```

Range sum from `l` to `r`:
```python
prefix[r] - prefix[l - 1]
```

## 2. Two Pointers
Used for sorted arrays, pair sum, triplets, etc.

```python
left = 0
right = n - 1

while left < right:
    total = arr[left] + arr[right]
    if total == target:
        break
    elif total < target:
        left += 1
    else:
        right -= 1
```

## 3. Sliding Window
Used for subarray/substring problems.

```python
window_sum = 0
left = 0

for right in range(n):
    window_sum += arr[right]

    while window_sum > target:
        window_sum -= arr[left]
        left += 1
```

## 4. Kadane’s Algorithm
Maximum subarray sum.

```python
max_sum = arr[0]
current = arr[0]

for i in range(1, n):
    current = max(arr[i], current + arr[i])
    max_sum = max(max_sum, current)
```

## 5. Dutch National Flag Algorithm
Sort array of 0s, 1s, and 2s.

```python
low = 0
mid = 0
high = n - 1

while mid <= high:
    if arr[mid] == 0:
        arr[low], arr[mid] = arr[mid], arr[low]
        low += 1
        mid += 1
    elif arr[mid] == 1:
        mid += 1
    else:
        arr[mid], arr[high] = arr[high], arr[mid]
        high -= 1
```

---

# 9. Important Array Problems

## Missing Number
If array contains numbers from 1 to n with one missing:
```python
total = n * (n + 1) // 2
missing = total - sum(arr)
```

## Majority Element
Element appearing more than `n/2` times.

### Boyer-Moore Voting Algorithm
```python
candidate = None
count = 0

for num in arr:
    if count == 0:
        candidate = num
    count += 1 if num == candidate else -1
```

## Trapping Rain Water
Use two pointers or prefix max arrays.

Idea:
```text
water[i] = min(left_max[i], right_max[i]) - height[i]
```

---

# 10. Strings

## Important String Concepts
- Strings are often immutable
- Use string builders for frequent modifications
- Many string problems use hashing, sliding window, or two pointers

---

# 11. Common String Problems

## Check Palindrome
```python
s == s[::-1]
```

Or two pointers:
```python
left, right = 0, len(s) - 1

while left < right:
    if s[left] != s[right]:
        return False
    left += 1
    right -= 1
```

## Anagram Check
```python
sorted(s1) == sorted(s2)
```

Or frequency count.

## Longest Substring Without Repeating Characters
Use sliding window with hash set/map.

```python
left = 0
seen = set()
ans = 0

for right in range(len(s)):
    while s[right] in seen:
        seen.remove(s[left])
        left += 1
    seen.add(s[right])
    ans = max(ans, right - left + 1)
```

---

# 12. String Matching Algorithms

## Naive Pattern Search
- Complexity: `O(n * m)`

## KMP Algorithm
- Complexity: `O(n + m)`
- Uses LPS / prefix function

## Rabin-Karp
- Rolling hash
- Average `O(n + m)`

## Z Algorithm
- Finds pattern occurrences in linear time

---

# 13. Searching

## Linear Search
```python
for i in range(n):
    if arr[i] == target:
        return i
return -1
```

Complexity: `O(n)`

---

# 14. Binary Search

## Condition
Array must be sorted.

## Standard Binary Search
```python
left, right = 0, n - 1

while left <= right:
    mid = (left + right) // 2

    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        left = mid + 1
    else:
        right = mid - 1

return -1
```

Complexity: `O(log n)`

---

# 15. Binary Search Variations

## Lower Bound
First index where `arr[i] >= target`.

```python
left, right = 0, n

while left < right:
    mid = (left + right) // 2

    if arr[mid] < target:
        left = mid + 1
    else:
        right = mid

return left
```

## Upper Bound
First index where `arr[i] > target`.

```python
left, right = 0, n

while left < right:
    mid = (left + right) // 2

    if arr[mid] <= target:
        left = mid + 1
    else:
        right = mid

return left
```

---

# 16. Binary Search on Answer

Used when answer lies in a range and we need minimum/maximum valid value.

Examples:
- Allocate minimum pages
- Split array largest sum
- Aggressive cows
- Square root

Template:
```python
left, right = low, high
ans = high

while left <= right:
    mid = (left + right) // 2

    if is_valid(mid):
        ans = mid
        right = mid - 1
    else:
        left = mid + 1
```

---

# 17. Sorting Algorithms

## Sorting Complexity Table

| Algorithm | Best | Average | Worst | Space | Stable? |
|-----------|------|---------|-------|-------|---------|
| Bubble Sort | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Yes |
| Selection Sort | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` | No |
| Insertion Sort | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Yes |
| Merge Sort | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` | Yes |
| Quick Sort | `O(n log n)` | `O(n log n)` | `O(n²)` | `O(log n)` | No |
| Heap Sort | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(1)` | No |
| Counting Sort | `O(n + k)` | `O(n + k)` | `O(n + k)` | `O(k)` | Yes |
| Radix Sort | `O(d * (n + k))` | Same | Same | `O(n + k)` | Yes |

---

# 18. Important Sorting Concepts

## Stability
If two elements have equal values, their original order is preserved.

Stable:
- Merge sort
- Insertion sort
- Bubble sort
- Counting sort

Not stable:
- Quick sort
- Heap sort
- Selection sort

## In-place Sorting
Uses constant extra space.

Examples:
- Quick sort
- Heap sort
- Selection sort
- Insertion sort

---

# 19. Linked List

## What is a Linked List?
A linear data structure where elements are stored in nodes.

Each node contains:
- Data
- Pointer/reference to next node

---

# 20. Types of Linked List

1. Singly Linked List
2. Doubly Linked List
3. Circular Linked List

---

# 21. Linked List Complexities

| Operation | Singly LL | Doubly LL |
|-----------|-----------|-----------|
| Access | `O(n)` | `O(n)` |
| Insert at head | `O(1)` | `O(1)` |
| Insert at tail | `O(n)` without tail pointer | `O(1)` with tail pointer |
| Delete node | `O(n)` | `O(1)` if node known |
| Search | `O(n)` | `O(n)` |

---

# 22. Important Linked List Problems

## Reverse Linked List
```python
prev = None
curr = head

while curr:
    next_node = curr.next
    curr.next = prev
    prev = curr
    curr = next_node

head = prev
```

## Detect Cycle
Floyd’s Cycle Detection:
```python
slow = head
fast = head

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next

    if slow == fast:
        return True

return False
```

## Find Middle Node
```python
slow = head
fast = head

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next

return slow
```

## Merge Two Sorted Lists
Use dummy node and compare heads.

## Remove Nth Node From End
Use two pointers with gap `n`.

## Intersection of Two Linked Lists
Move pointers until they meet after switching heads.

## Clone Linked List with Random Pointer
Use hash map or interleaving method.

---

# 23. Stack

## What is Stack?
LIFO data structure.

Operations:
- `push`
- `pop`
- `peek/top`
- `isEmpty`

All usually `O(1)`.

---

# 24. Stack Applications

- Function call stack
- Expression evaluation
- Parenthesis balancing
- Undo/redo operations
- Backtracking
- Monotonic stack problems

---

# 25. Important Stack Problems

## Balanced Parentheses
```python
stack = []

for ch in s:
    if ch in "([{":
        stack.append(ch)
    else:
        if not stack:
            return False

        top = stack.pop()

        if ch == ')' and top != '(':
            return False
        if ch == ']' and top != '[':
            return False
        if ch == '}' and top != '{':
            return False

return not stack
```

## Min Stack
Support `push`, `pop`, `top`, and `getMin` in `O(1)`.

## Next Greater Element
Use monotonic decreasing stack.

## Largest Rectangle in Histogram
Use stack to track indices.

---

# 26. Queue

## What is Queue?
FIFO data structure.

Operations:
- `enqueue`
- `dequeue`
- `front`
- `rear`

---

# 27. Types of Queue

1. Simple Queue
2. Circular Queue
3. Double-Ended Queue (Deque)
4. Priority Queue

---

# 28. Queue Applications

- BFS traversal
- Task scheduling
- Printer queue
- Circular buffer
- Sliding window maximum using deque

---

# 29. Sliding Window Maximum

Use deque to maintain decreasing order.

```python
from collections import deque

dq = deque()
result = []

for i in range(n):
    while dq and dq[0] <= i - k:
        dq.popleft()

    while dq and arr[dq[-1]] <= arr[i]:
        dq.pop()

    dq.append(i)

    if i >= k - 1:
        result.append(arr[dq[0]])
```

---

# 30. Hashing

## What is Hashing?
Mapping keys to values using a hash function.

## Common Structures
- Hash Map / Dictionary
- Hash Set

---

# 31. Hash Table Complexities

| Operation | Average | Worst |
|-----------|---------|-------|
| Insert | `O(1)` | `O(n)` |
| Search | `O(1)` | `O(n)` |
| Delete | `O(1)` | `O(n)` |

---

# 32. Collision Handling

1. Chaining
2. Open Addressing
   - Linear probing
   - Quadratic probing
   - Double hashing

---

# 33. Hashing Applications

- Frequency counting
- Duplicate detection
- Two-sum problem
- Subarray sum equals K
- Anagram grouping
- LRU cache support

---

# 34. Two Sum Problem

```python
seen = {}

for i, num in enumerate(nums):
    need = target - num
    if need in seen:
        return [seen[need], i]
    seen[num] = i
```

---

# 35. Trees

## What is a Tree?
A hierarchical non-linear data structure.

## Basic Terms
- Root
- Node
- Edge
- Parent
- Child
- Leaf
- Height
- Depth
- Subtree

---

# 36. Binary Tree

Each node has at most two children:
- Left child
- Right child

---

# 37. Tree Traversals

## Depth First Traversals

### Inorder
Left → Root → Right

### Preorder
Root → Left → Right

### Postorder
Left → Right → Root

## Breadth First Traversal
Level order traversal using queue.

---

# 38. Recursive Traversals

```python
def inorder(root):
    if root:
        inorder(root.left)
        print(root.val)
        inorder(root.right)

def preorder(root):
    if root:
        print(root.val)
        preorder(root.left)
        preorder(root.right)

def postorder(root):
    if root:
        postorder(root.left)
        postorder(root.right)
        print(root.val)
```

---

# 39. Level Order Traversal

```python
from collections import deque

queue = deque([root])

while queue:
    node = queue.popleft()
    print(node.val)

    if node.left:
        queue.append(node.left)
    if node.right:
        queue.append(node.right)
```

---

# 40. Important Tree Problems

## Height of Binary Tree
```python
def height(root):
    if not root:
        return 0
    return 1 + max(height(root.left), height(root.right))
```

## Diameter of Binary Tree
Longest path between any two nodes.

```python
def diameter(root):
    ans = 0

    def dfs(node):
        nonlocal ans
        if not node:
            return 0

        left = dfs(node.left)
        right = dfs(node.right)

        ans = max(ans, left + right)
        return 1 + max(left, right)

    dfs(root)
    return ans
```

## Check Balanced Tree
For every node:
```text
abs(height(left) - height(right)) <= 1
```

## Lowest Common Ancestor
```python
def lca(root, p, q):
    if not root or root == p or root == q:
        return root

    left = lca(root.left, p, q)
    right = lca(root.right, p, q)

    if left and right:
        return root

    return left if left else right
```

---

# 41. Binary Search Tree

## BST Property
For every node:
- Left subtree values < node value
- Right subtree values > node value

---

# 42. BST Operations

## Search
```python
def search(root, target):
    if not root or root.val == target:
        return root

    if target < root.val:
        return search(root.left, target)
    else:
        return search(root.right, target)
```

## Insert
```python
def insert(root, val):
    if not root:
        return Node(val)

    if val < root.val:
        root.left = insert(root.left, val)
    else:
        root.right = insert(root.right, val)

    return root
```

## Delete
Three cases:
1. Node has no child
2. Node has one child
3. Node has two children  
   Replace with inorder successor or predecessor.

---

# 43. Validate BST

```python
def validate(root, low=float('-inf'), high=float('inf')):
    if not root:
        return True

    if root.val <= low or root.val >= high:
        return False

    return (
        validate(root.left, low, root.val) and
        validate(root.right, root.val, high)
    )
```

---

# 44. Balanced Trees

## Why Needed?
Normal BST can become skewed and degrade to `O(n)`.

## Types
- AVL Tree
- Red-Black Tree

## AVL Property
Balance factor:
```text
balance = height(left) - height(right)
```
Must be in `{-1, 0, 1}`

---

# 45. Heaps / Priority Queue

## What is Heap?
A complete binary tree where:
- Min Heap: parent <= children
- Max Heap: parent >= children

---

# 46. Heap Complexities

| Operation | Complexity |
|-----------|------------|
| Insert | `O(log n)` |
| Delete min/max | `O(log n)` |
| Peek | `O(1)` |
| Heapify array | `O(n)` |

---

# 47. Heap Applications

- Priority queue
- Heap sort
- Top K elements
- K largest/smallest
- Merge K sorted lists
- Median of stream

---

# 48. Heap Sort

1. Build max heap
2. Swap root with last element
3. Reduce heap size
4. Heapify root

Complexity: `O(n log n)`

---

# 49. Top K Elements

Use heap.

For K largest:
- Use min heap of size K

For K smallest:
- Use max heap of size K

---

# 50. Median of Data Stream

Use two heaps:
- Max heap for lower half
- Min heap for upper half

Balance sizes.

---

# 51. Graphs

## What is Graph?
A graph is a collection of vertices and edges.

---

# 52. Graph Terminology

- Vertex / Node
- Edge
- Directed / Undirected
- Weighted / Unweighted
- Degree
- In-degree
- Out-degree
- Path
- Cycle
- Connected component

---

# 53. Graph Representation

## Adjacency Matrix
- Space: `O(V²)`
- Edge check: `O(1)`

## Adjacency List
- Space: `O(V + E)`
- Better for sparse graphs

---

# 54. Breadth First Search

Uses queue.

```python
from collections import deque

def bfs(graph, start):
    visited = set([start])
    queue = deque([start])

    while queue:
        node = queue.popleft()
        print(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

Complexity: `O(V + E)`

---

# 55. Depth First Search

Uses recursion or stack.

```python
def dfs(node, graph, visited):
    visited.add(node)
    print(node)

    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(neighbor, graph, visited)
```

Complexity: `O(V + E)`

---

# 56. Cycle Detection

## Undirected Graph
Use DFS with parent tracking.

If you find visited neighbor that is not parent, cycle exists.

## Directed Graph
Use DFS with recursion stack or Kahn’s algorithm.

---

# 57. Topological Sorting

Only for Directed Acyclic Graph (DAG).

## Kahn’s Algorithm
Use in-degree queue.

```python
from collections import deque

indegree = {node: 0 for node in graph}
for node in graph:
    for neighbor in graph[node]:
        indegree[neighbor] += 1

queue = deque([node for node in graph if indegree[node] == 0])
order = []

while queue:
    node = queue.popleft()
    order.append(node)

    for neighbor in graph[node]:
        indegree[neighbor] -= 1
        if indegree[neighbor] == 0:
            queue.append(neighbor)
```

---

# 58. Shortest Path Algorithms

## BFS for Unweighted Graph
Gives shortest path in terms of number of edges.

## Dijkstra
For non-negative weighted graphs.

Complexity with priority queue:
```text
O((V + E) log V)
```

## Bellman-Ford
Works with negative weights.

Complexity:
```text
O(V * E)
```

## Floyd-Warshall
All-pairs shortest path.

Complexity:
```text
O(V³)
```

---

# 59. Dijkstra Algorithm Template

```python
import heapq

def dijkstra(graph, start):
    dist = {node: float('inf') for node in graph}
    dist[start] = 0

    heap = [(0, start)]

    while heap:
        d, node = heapq.heappop(heap)

        if d > dist[node]:
            continue

        for neighbor, weight in graph[node]:
            new_dist = d + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))

    return dist
```

---

# 60. Minimum Spanning Tree

## Spanning Tree
Connects all vertices with minimum number of edges and no cycles.

## MST Algorithms
1. Kruskal’s Algorithm
2. Prim’s Algorithm

---

# 61. Kruskal’s Algorithm

- Sort edges by weight
- Use DSU to avoid cycles
- Pick smallest safe edge

Complexity:
```text
O(E log E)
```

---

# 62. Prim’s Algorithm

- Start from any node
- Grow MST by choosing smallest edge from visited set to unvisited set
- Use priority queue

Complexity:
```text
O(E log V)
```

---

# 63. Disjoint Set Union (DSU)

## Operations
- `find(x)`
- `union(x, y)`

## Optimizations
- Union by rank/size
- Path compression

## Template
```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        px = self.find(x)
        py = self.find(y)

        if px == py:
            return False

        if self.rank[px] < self.rank[py]:
            self.parent[px] = py
        elif self.rank[px] > self.rank[py]:
            self.parent[py] = px
        else:
            self.parent[py] = px
            self.rank[px] += 1

        return True
```

---

# 64. Bipartite Graph

A graph can be colored using two colors such that no adjacent nodes have same color.

Check using BFS/DFS coloring.

---

# 65. Strongly Connected Components

Used in directed graphs.

Algorithms:
- Kosaraju’s Algorithm
- Tarjan’s Algorithm

---

# 66. Bridges and Articulation Points

## Bridge
Edge whose removal increases number of connected components.

## Articulation Point
Vertex whose removal increases number of connected components.

Use DFS with discovery time and low-link values.

---

# 67. Dynamic Programming

## What is DP?
A technique to solve problems by breaking them into overlapping subproblems and storing results.

## Two Approaches
1. Memoization (Top-down)
2. Tabulation (Bottom-up)

---

# 68. Steps to Solve DP Problems

1. Identify if problem has optimal substructure
2. Identify overlapping subproblems
3. Define state
4. Define recurrence relation
5. Add memoization or create table
6. Optimize space if possible

---

# 69. Memoization vs Tabulation

| Memoization | Tabulation |
|-------------|------------|
| Top-down | Bottom-up |
| Uses recursion | Uses iteration |
| Easier for some problems | Often faster |
| Uses call stack | Uses table |

---

# 70. Classic DP Problems

## Fibonacci
```python
def fib(n, memo={}):
    if n <= 1:
        return n
    if n in memo:
        return memo[n]

    memo[n] = fib(n - 1, memo) + fib(n - 2, memo)
    return memo[n]
```

## Climbing Stairs
```python
dp[0] = 1
dp[1] = 1

for i in range(2, n + 1):
    dp[i] = dp[i - 1] + dp[i - 2]
```

## Coin Change
Minimum coins to make amount.

```python
dp = [float('inf')] * (amount + 1)
dp[0] = 0

for coin in coins:
    for x in range(coin, amount + 1):
        dp[x] = min(dp[x], dp[x - coin] + 1)
```

## Longest Increasing Subsequence
`dp[i]` = LIS ending at `i`

```python
dp = [1] * n

for i in range(n):
    for j in range(i):
        if arr[j] < arr[i]:
            dp[i] = max(dp[i], dp[j] + 1)
```

Can be optimized to `O(n log n)` using binary search.

## Longest Common Subsequence
```python
if s1[i - 1] == s2[j - 1]:
    dp[i][j] = 1 + dp[i - 1][j - 1]
else:
    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
```

## 0/1 Knapsack
```python
dp = [0] * (W + 1)

for weight, value in items:
    for w in range(W, weight - 1, -1):
        dp[w] = max(dp[w], dp[w - weight] + value)
```

## Edit Distance
Operations:
- Insert
- Delete
- Replace

```python
if s1[i - 1] == s2[j - 1]:
    dp[i][j] = dp[i - 1][j - 1]
else:
    dp[i][j] = 1 + min(
        dp[i - 1][j],      # delete
        dp[i][j - 1],      # insert
        dp[i - 1][j - 1]   # replace
    )
```

---

# 71. Greedy Algorithms

## What is Greedy?
Make the locally optimal choice at each step with the hope of finding global optimum.

## Greedy Works When
- Problem has greedy choice property
- Optimal substructure exists

---

# 72. Common Greedy Problems

## Activity Selection
Sort by end time.

## Fractional Knapsack
Sort by value/weight ratio.

## Job Sequencing with Deadlines
Sort by profit and assign latest available slot.

## Huffman Coding
Use min heap and combine two lowest frequencies.

## Minimum Platforms
Sort arrival and departure times.

## Interval Scheduling
Sort intervals and choose non-overlapping ones.

---

# 73. Greedy vs DP

| Greedy | DP |
|--------|----|
| Chooses best local option | Considers multiple subproblems |
| Faster | Usually slower |
| Works for limited problems | More general |

---

# 74. Backtracking

## What is Backtracking?
Build solution incrementally and remove choices that fail.

## Used For
- Subsets
- Permutations
- Combinations
- N-Queens
- Sudoku
- Maze solving

---

# 75. Subsets Template

```python
def subsets(nums):
    result = []

    def backtrack(start, path):
        result.append(path[:])

        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result
```

---

# 76. Permutations Template

```python
def permutations(nums):
    result = []

    def backtrack(path, used):
        if len(path) == len(nums):
            result.append(path[:])
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            used[i] = True
            path.append(nums[i])
            backtrack(path, used)
            path.pop()
            used[i] = False

    backtrack([], [False] * len(nums))
    return result
```

---

# 77. Bit Manipulation

## Basic Operators

| Operator | Meaning |
|----------|---------|
| `&` | AND |
| `|` | OR |
| `^` | XOR |
| `~` | NOT |
| `<<` | Left shift |
| `>>` | Right shift |

---

# 78. Important Bit Tricks

## Check Even/Odd
```python
n & 1
```

## Multiply by 2
```python
n << 1
```

## Divide by 2
```python
n >> 1
```

## Check Power of Two
```python
n > 0 and (n & (n - 1)) == 0
```

## Count Set Bits
```python
count = 0
while n:
    n &= n - 1
    count += 1
```

## XOR Properties
```text
a ^ a = 0
a ^ 0 = a
```

Useful for finding single non-repeating number.

---

# 79. Trie

## What is Trie?
Tree-like structure used for storing strings.

## Uses
- Autocomplete
- Spell checker
- Prefix search
- IP routing

## Complexity
- Insert/Search: `O(L)` where L is word length
- Space: depends on alphabet and shared prefixes

---

# 80. Segment Tree

## What is Segment Tree?
Used for range query and updates.

## Common Operations
- Range sum
- Range minimum/maximum
- Point update

## Complexity
- Build: `O(n)`
- Query: `O(log n)`
- Update: `O(log n)`

---

# 81. Fenwick Tree / Binary Indexed Tree

## Use
Efficient prefix sum queries and point updates.

## Complexity
- Update: `O(log n)`
- Prefix sum: `O(log n)`

---

# 82. LRU Cache

## Idea
Use:
- Hash map for `O(1)` lookup
- Doubly linked list for `O(1)` removal

## Operations
- `get(key)`
- `put(key, value)`

Most recently used items stay near head.  
Least recently used item is at tail.

---

# 83. Mathematical Algorithms

## GCD
```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a
```

## LCM
```python
lcm = (a * b) // gcd(a, b)
```

## Sieve of Eratosthenes
Find primes up to `n`.

```python
is_prime = [True] * (n + 1)
is_prime[0] = is_prime[1] = False

for i in range(2, int(n ** 0.5) + 1):
    if is_prime[i]:
        for j in range(i * i, n + 1, i):
            is_prime[j] = False
```

## Modular Exponentiation
```python
def power(base, exp, mod):
    result = 1

    while exp > 0:
        if exp % 2 == 1:
            result = (result * base) % mod

        base = (base * base) % mod
        exp //= 2

    return result
```

---

# 84. Master Theorem

Used to solve recurrences of form:
```text
T(n) = aT(n/b) + O(n^d)
```

Let:
```text
critical exponent = log_b(a)
```

## Cases
1. If `d < log_b(a)`  
   `T(n) = O(n^log_b(a))`

2. If `d = log_b(a)`  
   `T(n) = O(n^d log n)`

3. If `d > log_b(a)`  
   `T(n) = O(n^d)`

---

# 85. Common Problem Patterns

## Two Pointers
Use when:
- Sorted array
- Pair/triplet problems
- Palindrome check
- Move elements

Examples:
- Two Sum in sorted array
- 3Sum
- Container with most water

---

## Sliding Window
Use when:
- Subarray/substring
- Fixed or variable window
- Max/min/longest/shortest

Examples:
- Maximum sum subarray of size K
- Longest substring without repeating characters
- Minimum window substring

---

## Fast and Slow Pointers
Use when:
- Linked list cycle
- Middle node
- Happy number

---

## Merge Intervals
Use when:
- Overlapping intervals
- Scheduling
- Meeting rooms

---

## Binary Search on Answer
Use when:
- Minimum/maximum possible value
- Feasibility check exists

Examples:
- Split array largest sum
- Koko eating bananas
- Aggressive cows

---

## Monotonic Stack
Use when:
- Next greater/smaller element
- Histogram
- Temperature problem

---

## Prefix Sum
Use when:
- Range sum queries
- Subarray sum
- Difference array updates

---

## Topological Sort
Use when:
- Dependencies
- Course schedule
- Build order

---

## Union-Find
Use when:
- Connected components
- Cycle detection
- Kruskal MST
- Redundant connection

---

## Dynamic Programming Patterns

### 1D DP
- Fibonacci
- Climbing stairs
- House robber
- Decode ways

### 2D DP
- LCS
- Edit distance
- Grid paths
- Knapsack

### Interval DP
- Matrix chain multiplication
- Burst balloons

### Bitmask DP
- Assignment problems
- Traveling salesman

---

# 86. Common Data Structure Comparison

| Structure | Access | Search | Insert | Delete |
|-----------|--------|--------|--------|--------|
| Array | `O(1)` | `O(n)` | `O(n)` | `O(n)` |
| Linked List | `O(n)` | `O(n)` | `O(1)*` | `O(1)*` |
| Stack | `O(1)` top | `O(n)` | `O(1)` | `O(1)` |
| Queue | `O(1)` front | `O(n)` | `O(1)` | `O(1)` |
| Hash Map | N/A | `O(1)` avg | `O(1)` avg | `O(1)` avg |
| BST | `O(log n)` avg | `O(log n)` avg | `O(log n)` avg | `O(log n)` avg |
| Balanced BST | `O(log n)` | `O(log n)` | `O(log n)` | `O(log n)` |
| Heap | Peek `O(1)` | `O(n)` | `O(log n)` | `O(log n)` |

\* if pointer to position is known

---

# 87. Common Algorithm Complexity Summary

| Algorithm | Complexity |
|-----------|------------|
| Binary Search | `O(log n)` |
| BFS/DFS | `O(V + E)` |
| Dijkstra | `O((V + E) log V)` |
| Bellman-Ford | `O(VE)` |
| Floyd-Warshall | `O(V³)` |
| Kruskal | `O(E log E)` |
| Prim | `O(E log V)` |
| Topological Sort | `O(V + E)` |
| Heap Sort | `O(n log n)` |
| Merge Sort | `O(n log n)` |
| Quick Sort | `O(n log n)` average |
| Counting Sort | `O(n + k)` |
| KMP | `O(n + m)` |

---

# 88. Important Interview Questions by Topic

## Arrays
- Two Sum
- Best Time to Buy and Sell Stock
- Maximum Subarray
- Product of Array Except Self
- Merge Intervals
- Trapping Rain Water

## Strings
- Valid Anagram
- Longest Palindromic Substring
- Longest Substring Without Repeating Characters
- Group Anagrams
- Minimum Window Substring

## Linked List
- Reverse Linked List
- Detect Cycle
- Merge Two Sorted Lists
- Remove Nth Node From End
- Clone List with Random Pointer

## Stack/Queue
- Valid Parentheses
- Min Stack
- Implement Queue using Stacks
- Sliding Window Maximum
- Next Greater Element

## Trees
- Maximum Depth
- Invert Binary Tree
- Level Order Traversal
- Validate BST
- Lowest Common Ancestor

## Heaps
- Top K Frequent Elements
- Merge K Sorted Lists
- Find Median from Data Stream
- Kth Largest Element

## Graphs
- Number of Islands
- Clone Graph
- Course Schedule
- Pacific Atlantic Water Flow
- Word Ladder

## DP
- Climbing Stairs
- Coin Change
- Longest Increasing Subsequence
- Longest Common Subsequence
- 0/1 Knapsack
- Edit Distance

---

# 89. Common Mistakes in DSA

1. Not checking edge cases
2. Forgetting base case in recursion
3. Using wrong loop bounds
4. Modifying list while iterating
5. Not handling duplicate elements
6. Using greedy when DP is needed
7. Ignoring space complexity
8. Choosing wrong data structure
9. Not sorting before two-pointer approach
10. Forgetting visited set in graph traversal

---

# 90. How to Approach a DSA Problem

## Step-by-Step
1. Understand the problem
2. Identify input/output constraints
3. Think of brute force
4. Optimize using patterns
5. Choose data structure
6. Write pseudocode
7. Implement
8. Test edge cases
9. Analyze complexity

---

# 91. Edge Cases to Always Consider

- Empty input
- Single element
- All duplicates
- Negative numbers
- Large input
- Sorted/reverse sorted array
- Zero values
- Cycle in graph/list
- Disconnected graph
- Invalid input

---

# 92. Quick Formula Sheet

## Sum of first n numbers
```text
n(n + 1) / 2
```

## Sum of AP
```text
n/2 * (first + last)
```

## Number of subarrays
```text
n(n + 1) / 2
```

## Number of subsets
```text
2^n
```

## Number of permutations
```text
n!
```

## Number of combinations
```text
nCr = n! / (r! * (n-r)!)
```

## Height of binary tree with n nodes
- Minimum: `floor(log2 n)`
- Maximum: `n - 1`

---

# 93. Final One-Liners

- Array gives fast index access.
- Linked list gives fast insertion/deletion at known positions.
- Stack is LIFO.
- Queue is FIFO.
- Hash map gives average `O(1)` lookup.
- Binary search needs sorted data.
- Merge sort is stable.
- Quick sort is usually fast but not stable.
- Heap gives quick min/max access.
- BFS finds shortest path in unweighted graph.
- Dijkstra fails with negative weights.
- Bellman-Ford handles negative weights.
- Floyd-Warshall gives all-pairs shortest path.
- Topological sort works only on DAG.
- DSU helps detect connected components.
- DP stores repeated subproblem results.
- Greedy makes local optimal choices.
- Backtracking explores and reverts choices.
- Trie is best for prefix-based search.
- Segment tree supports range queries.

---

# 94. Complete DSA Revision Checklist

## Basics
- [ ] Time complexity
- [ ] Space complexity
- [ ] Big-O notation
- [ ] Recursion

## Data Structures
- [ ] Array
- [ ] String
- [ ] Linked List
- [ ] Stack
- [ ] Queue
- [ ] Deque
- [ ] Hashing
- [ ] Tree
- [ ] BST
- [ ] Heap
- [ ] Graph
- [ ] Trie
- [ ] Segment Tree
- [ ] Fenwick Tree
- [ ] DSU

## Algorithms
- [ ] Linear search
- [ ] Binary search
- [ ] Sorting
- [ ] BFS
- [ ] DFS
- [ ] Dijkstra
- [ ] Bellman-Ford
- [ ] Floyd-Warshall
- [ ] Topological sort
- [ ] Kruskal
- [ ] Prim
- [ ] DP
- [ ] Greedy
- [ ] Backtracking
- [ ] Bit manipulation
- [ ] Sieve
- [ ] KMP

## Problem Patterns
- [ ] Two pointers
- [ ] Sliding window
- [ ] Prefix sum
- [ ] Fast/slow pointers
- [ ] Binary search on answer
- [ ] Monotonic stack
- [ ] Merge intervals
- [ ] Top K elements
- [ ] Union-Find
- [ ] DP patterns

---
