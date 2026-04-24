# Core Java Learning Guide

> **Version targeted**: Java 21 (LTS)
> **Assumes**: You can write code in *some* language (Python, JavaScript, C, anything). If Java is your first language ever, budget an extra week on Basics.
> **Scope note**: This guide covers the *language and JVM platform* — not frameworks. Spring Boot, Hibernate, Jakarta EE each deserve their own guide. Master this first.

---

## Section 1 — Overview & Concept Map

Java is a statically typed, object-oriented language that runs on the Java Virtual Machine (JVM) — meaning the same compiled bytecode runs on any OS with a JVM installed. It has been the dominant language for enterprise backends, Android (until Kotlin took over), and large-scale server-side systems for over 25 years, and Java 21's modern features (records, pattern matching, virtual threads) have made it genuinely competitive again with newer languages. Learning Core Java gives you the mental model shared by Kotlin, Scala, Groovy, and the entire Spring ecosystem — it's high-leverage knowledge.

### Concept Map

#### 🟢 Basics

| Concept | Summary |
|---|---|
| Variables, Types & Operators | Primitive types (`int`, `long`, `boolean`, `double`), reference types, type casting, and expressions |
| Control Flow | `if`/`else`, `switch` expressions, `for`, `while`, `do-while`, `break`, `continue` |
| Methods & Parameter Passing | Defining methods, return types, overloading, pass-by-value semantics |
| Classes & Objects | Defining classes, constructors, fields, `new`, `this`, access modifiers |
| Arrays & Strings | Array syntax, `String` immutability, common `String` methods, `StringBuilder` |
| Packages & the Classpath | How Java organizes code into packages; how `import` works; compiling and running from the command line |

#### 🔵 Foundational

| Concept | Summary |
|---|---|
| Inheritance, Interfaces & Polymorphism | `extends`, `implements`, method overriding, `abstract` classes, the Liskov Substitution Principle in practice |
| Exception Handling | Checked vs. unchecked exceptions, `try`/`catch`/`finally`, `try`-with-resources, custom exceptions |
| Collections Framework | `List`, `Set`, `Map`, `Queue` — their implementations, iteration, and choosing the right one |
| Generics | Type parameters, bounded wildcards (`? extends`, `? super`), generic methods |
| Lambdas & Functional Interfaces | `Function`, `Predicate`, `Consumer`, `Supplier`; method references; `@FunctionalInterface` |
| Streams API | `stream()`, `filter`, `map`, `reduce`, `collect`, `Optional` — the modern Java data-processing idiom |
| I/O & NIO.2 | Reading and writing files with `java.nio.file`, `BufferedReader`/`Writer`, `Path`, `Files` |

#### 🔴 Advanced

| Concept | Summary |
|---|---|
| Concurrency & Virtual Threads | `Thread`, `ExecutorService`, `CompletableFuture`, synchronized, `java.util.concurrent`, and Java 21 virtual threads |
| Java Memory Model & GC | Heap vs. stack, object lifecycle, GC generations, common GC algorithms (G1, ZGC), tuning basics |
| Reflection & Annotations | `Class`, `Method`, `Field` at runtime; defining and processing custom annotations |
| Records, Sealed Classes & Pattern Matching | Modern Java data modeling: `record`, `sealed`/`permits`, `switch` pattern matching (Java 16–21) |
| Modules (JPMS) | The Java Platform Module System — `module-info.java`, encapsulation, `requires`/`exports` |
| Performance & JVM Internals | JIT compilation, method inlining, escape analysis, profiling with JFR/async-profiler |

---

## Section 2 — Weekly Learning Schedule

> Assumes 1–2 hours/day, 5 days/week. Java is a large language — don't rush the first three weeks. The fundamentals compound hard.

### Week 1: The Language Skeleton

Set up your environment and build a solid intuition for how Java code is structured. Everything else builds on this week.

- **Day 1**: Install JDK 21, set up IntelliJ IDEA. Write and run your first program from the IDE *and* from the terminal (`javac`/`java`). Understand what bytecode is.
- **Day 2**: Learn all primitive types, their ranges, and arithmetic. Practice type casting. Understand that `String` is a reference type, not a primitive.
- **Day 3**: Write programs using `if`/`else`, `for` loops, and `while`. Implement FizzBuzz and a number-guessing game.
- **Day 4**: Learn `switch` expressions (the modern arrow-style from Java 14+). Write a day-of-week descriptor using it.
- **Day 5**: Review. Write a small program that uses every primitive type and at least three control flow constructs. Use the debugger to step through it.

---

### Week 2: Methods, Classes & Objects

This is where Java starts to feel like Java. Don't rush OOP — understanding it well here saves you pain for the rest of your career.

- **Day 1**: Write a class with fields, a constructor, and methods. Understand `this`. Practice access modifiers (`public`, `private`, `protected`).
- **Day 2**: Learn method overloading. Write a `Calculator` class with overloaded `add(int, int)`, `add(double, double)`, and `add(int, int, int)` methods.
- **Day 3**: Understand arrays — declaration, initialization, iteration. Write a method that sorts an integer array without using `Arrays.sort`.
- **Day 4**: Master `String` methods: `substring`, `indexOf`, `split`, `trim`, `replace`, `equals` vs `==`. Understand why `==` doesn't compare string content.
- **Day 5**: Review. Build a `BankAccount` class with deposit, withdraw, and balance methods. Write a `main` method that exercises it. Use the debugger to inspect object state.

---

### Week 3: OOP — Inheritance, Interfaces & Polymorphism

> **This week is conceptually dense — take your time.** These ideas will feel abstract at first but click hard once you see them in real code.

- **Day 1**: Learn `extends`. Build an `Animal → Dog → GoldenRetriever` hierarchy. Understand what's inherited and what's not.
- **Day 2**: Learn `abstract` classes and `abstract` methods. Understand when to use them vs. concrete superclasses.
- **Day 3**: Learn `interface`. Implement `Comparable<T>` on one of your classes. Write a second interface and implement both on the same class.
- **Day 4**: Study polymorphism deeply. Write code that holds a `List<Animal>` containing Dogs, Cats, and Birds, and calls `makeSound()` on each. Watch dispatch happen.
- **Day 5**: Review. Implement a mini-shapes library: `Shape` interface, `Circle`, `Rectangle`, `Triangle` implementations, a method that computes total area from a `List<Shape>`.

---

### Week 4: Exceptions & Collections

Two pillars of everyday Java. You'll use both in every program you write from now on.

- **Day 1**: Understand the exception hierarchy: `Throwable → Error / Exception → RuntimeException`. Learn when to use checked vs. unchecked exceptions. Write `try`/`catch`/`finally`.
- **Day 2**: Learn `try`-with-resources. Write a custom checked exception and a custom unchecked exception. Practice throwing and catching your own exceptions.
- **Day 3**: Learn `List` — `ArrayList` vs. `LinkedList` trade-offs. Iterate with `for-each`, `iterator()`, and index. Use `Collections.sort()` and `Collections.unmodifiableList()`.
- **Day 4**: Learn `Map` — `HashMap` vs. `LinkedHashMap` vs. `TreeMap`. Practice `put`, `get`, `containsKey`, `entrySet()` iteration. Count word frequencies in a string.
- **Day 5**: Learn `Set` and `Queue`. Understand `HashSet` deduplication. Use `ArrayDeque` as a stack and a queue. Review the full Collections cheat sheet.

---

### Week 5: Generics, Lambdas & Streams

This week is where Java goes from "verbose" to "expressive." Lambdas and Streams are how modern Java code actually looks.

- **Day 1**: Write a generic `Pair<A, B>` class and a generic `max(List<T extends Comparable<T>>)` method. Understand why generics exist (type safety without casting).
- **Day 2**: Learn `Function`, `Predicate`, `Consumer`, and `Supplier`. Write each as a lambda. Pass them as arguments to methods.
- **Day 3**: Learn method references (`::`). Convert lambdas to method references. Write a `filter`-`map`-`collect` pipeline using both.
- **Day 4**: Deep dive on `Stream`: `filter`, `map`, `flatMap`, `reduce`, `collect`, `Collectors.groupingBy`, `Collectors.joining`. Rewrite your week-4 word-frequency code using streams.
- **Day 5**: Learn `Optional`. Understand why it exists and how to use `map`, `flatMap`, `orElse`, `orElseThrow`. Refactor a method that returned `null` to return `Optional`.

---

### Week 6: I/O, Modern Java Features & Records

- **Day 1**: Learn `java.nio.file`: `Path`, `Paths.get`, `Files.readAllLines`, `Files.writeString`, `Files.walk`. Read a CSV file and process it with streams.
- **Day 2**: Learn `record` types (Java 16+). Replace a data-only class with a record. Understand what `record` generates: constructor, accessors, `equals`, `hashCode`, `toString`.
- **Day 3**: Learn `sealed` classes and `permits`. Model a payment method type hierarchy: `sealed interface Payment permits CreditCard, BankTransfer, Crypto`.
- **Day 4**: Learn pattern matching — `instanceof` patterns (Java 16), `switch` pattern matching (Java 21). Rewrite type-checking code that uses `instanceof` + cast to use pattern matching.
- **Day 5**: Review week 5–6. Write a program that reads a JSON-like text file, parses records from it, and uses streams + pattern matching to produce a report.

---

### Week 7: Concurrency

> **This week is the hardest in the guide — genuinely budget extra time.** Concurrency bugs are subtle and hard to reproduce. Take it slow.

- **Day 1**: Understand threads — `Thread`, `Runnable`, `start()` vs `run()`. Reproduce a race condition deliberately. Use `synchronized` to fix it.
- **Day 2**: Learn `ExecutorService`, `Executors.newFixedThreadPool`, `submit()`, `Future`, `Callable`. Understand why raw `Thread` creation is usually wrong.
- **Day 3**: Learn `CompletableFuture`: `supplyAsync`, `thenApply`, `thenCompose`, `thenCombine`, `exceptionally`. Write an async pipeline that fetches data and transforms it.
- **Day 4**: Learn Java 21 virtual threads (`Thread.ofVirtual()`). Understand the difference between platform and virtual threads. Write a server that handles 10,000 concurrent connections.
- **Day 5**: Learn `java.util.concurrent` utilities: `AtomicInteger`, `ConcurrentHashMap`, `CountDownLatch`, `Semaphore`. Replace `synchronized` blocks with appropriate concurrent types.

---

### Week 8: Memory, Reflection, Annotations & JVM Internals

- **Day 1**: Understand heap vs. stack. Learn GC basics: eden, survivor, old gen. Run your app with `-Xmx`, `-Xms` flags. Use `jconsole` or VisualVM to watch memory.
- **Day 2**: Learn reflection: `Class.forName`, `getDeclaredMethods`, `invoke`, `setAccessible`. Write code that inspects an arbitrary class at runtime.
- **Day 3**: Write a custom annotation (`@Retry`, `@LogExecutionTime`). Write an annotation processor that reads it via reflection. Understand the difference between compile-time and runtime annotation processing.
- **Day 4**: Learn the Module System (JPMS). Create a `module-info.java`. Understand `requires` and `exports`. Migrate a small multi-package project to modules.
- **Day 5**: Profile your code. Record a flight recording with Java Flight Recorder (JFR). Open it in JDK Mission Control. Find the hottest method in your app. This is the skill that separates senior engineers.

---

### Week 9–10: Ecosystem, Testing & Capstone Project

The last two weeks pull everything together. Pick your capstone project from Section 6 and build it.

- **Week 9, Days 1–2**: Learn JUnit 5 and Mockito. Write unit tests for your week-3 shapes library and week-4 BankAccount class. Practice TDD: write the test first, then the code.
- **Week 9, Days 3–5**: Learn Maven or Gradle. Understand `pom.xml` / `build.gradle`, dependency management, and the build lifecycle. Set up your capstone project properly.
- **Week 10**: Build your capstone. Apply everything: clean class design, streams, proper exception handling, concurrent components, unit tests, build tool integration.

---

## Section 3 — Local Development Setup

### Prerequisites

- Any OS (macOS, Windows, Linux)
- ~2 GB free disk space for JDK + IDE

### Installation Steps

**1. Install JDK 21 (use SDKMAN — the easiest way on macOS/Linux):**

```bash
# Install SDKMAN
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Install Java 21 (Eclipse Temurin — the recommended open-source JDK)
sdk install java 21.0.5-tem
sdk default java 21.0.5-tem
```

**Windows**: Download the JDK 21 MSI installer from [Adoptium](https://adoptium.net). Run it. Done.

**2. Verify Java is installed:**

```bash
java --version
# Expected: openjdk 21.x.x ...

javac --version
# Expected: javac 21.x.x
```

**3. Hello World from the terminal:**

```bash
mkdir hello && cd hello
```

Create `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, Java 21!");
    }
}
```

```bash
javac Hello.java    # Compiles to Hello.class
java Hello          # Runs it
# Output: Hello, Java 21!
```

### Recommended IDE

**IntelliJ IDEA Community Edition** (free) — this is the unambiguous choice for Java. It has the best refactoring, the best debugger, and the best Java-specific inspections of any editor.

Key settings to configure on day one:
- Enable **"Method separators"** (Settings → Editor → General → Appearance) — makes reading code easier
- Enable **auto-import** for Java (Settings → Editor → General → Auto Import)
- Install **SonarLint** plugin — real-time code quality feedback as you type

VS Code with the **Extension Pack for Java** (Microsoft) is a reasonable lightweight alternative, but I'd still recommend IntelliJ for serious learning.

### Useful Dev Tools

| Tool | What it does | How to get it |
|---|---|---|
| **SDKMAN** | Manages multiple JDK versions side-by-side | `curl -s "https://get.sdkman.io" \| bash` |
| **Maven** | The dominant Java build tool (you'll encounter it everywhere) | `sdk install maven` or bundled in IntelliJ |
| **Gradle** | Modern alternative to Maven (faster, Kotlin DSL) | `sdk install gradle` |
| **VisualVM** | JVM profiler and heap inspector | `sdk install visualvm` |
| **JDK Mission Control (JMC)** | Flight recorder analysis — the serious profiling tool | Bundled with some JDK distributions; available from [jdk.java.net/jmc](https://jdk.java.net/jmc/) |
| **Checkstyle / Spotless** | Code formatting and style enforcement | Maven/Gradle plugins |

---

## Section 4 — Concept Deep-Dives

---

## 🟢 Basics

---

### 🟢 Variables, Types & Operators

**What it is**: Java is statically typed — every variable has a declared type, checked at compile time. There are 8 primitive types (`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`) and reference types (objects, arrays). The compiler catches type mismatches before you run anything.

**Why it matters**: Understanding the type system prevents a whole class of bugs. Knowing when integer arithmetic overflows, when floating-point is imprecise, and when to use `long` vs `int` matters the moment you write financial or scientific code.

**How it works**:

```java
// Primitives — stored directly on the stack
int count = 42;
long bigNumber = 10_000_000_000L;   // L suffix for long literals
double pi = 3.14159;
boolean isReady = true;
char grade = 'A';

// Integer overflow — silently wraps around (this is a pitfall!)
int max = Integer.MAX_VALUE;         // 2,147,483,647
System.out.println(max + 1);        // -2,147,483,648 — not an error!

// Use BigDecimal for money — never double
import java.math.BigDecimal;
BigDecimal price = new BigDecimal("19.99");
BigDecimal tax = new BigDecimal("0.08");
System.out.println(price.multiply(tax));  // Exact: 1.5992

// var — local variable type inference (Java 10+)
var name = "Alice";     // inferred as String
var items = new ArrayList<String>();
```

**Common pitfalls**:
- Using `float` or `double` for currency — floating-point arithmetic is imprecise. Use `BigDecimal`.
- Comparing `Integer` objects with `==` — between -128 and 127 it "works" due to caching; outside that range it fails silently. Always use `.equals()` for objects.
- Forgetting the `L` suffix on large long literals — `long x = 3_000_000_000` is a compile error because the literal overflows `int` before assignment.

---
#### ✏️ Exercises

1. Declare variables of every primitive type. Print them. Then try to assign a `double` to an `int` without casting — read the compile error carefully.
2. Demonstrate integer overflow: write a loop that adds 1 to `Integer.MAX_VALUE` and prints what happens. Then fix it using `long`.
3. Write a method `currencyAdd(String a, String b)` that takes two decimal strings like `"9.99"` and `"0.01"`, adds them with `BigDecimal`, and returns the exact result as a string.

---

### 🟢 Control Flow

**What it is**: Java provides the standard control structures — `if`/`else`, `switch` (classic and modern expression form), `for`, `enhanced for-each`, `while`, `do-while` — plus `break` and `continue` for loop control.

**Why it matters**: You'll write control flow in every program. Java 14+ introduced `switch` *expressions* (as opposed to statements) that return values and are much cleaner than the classic fall-through form.

**How it works**:

```java
// Modern switch expression (Java 14+) — preferred
String dayType = switch (dayOfWeek) {
    case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday" -> "Weekday";
    case "Saturday", "Sunday" -> "Weekend";
    default -> throw new IllegalArgumentException("Unknown day: " + dayOfWeek);
};

// Enhanced for-each — always prefer over index-based for collections
List<String> names = List.of("Alice", "Bob", "Charlie");
for (String name : names) {
    System.out.println(name);
}

// Classic for when you need the index
for (int i = 0; i < names.size(); i++) {
    System.out.printf("%d: %s%n", i, names.get(i));
}

// while with break
int n = 100;
while (n > 1) {
    n = (n % 2 == 0) ? n / 2 : 3 * n + 1;   // Collatz sequence
}
```

**Common pitfalls**:
- Using the old `switch` statement with `case:` and forgetting `break` — fall-through is almost never what you want. Use the arrow `->` form instead.
- Using `==` in `switch` on strings — it works, but only because `switch` on strings uses `.equals()` under the hood. Don't confuse yourself by also using `==` for string comparison elsewhere.
- Mutating a collection while iterating it with `for-each` — throws `ConcurrentModificationException`. Use an `Iterator` with `iterator.remove()` instead.

---
#### ✏️ Exercises

1. Write a FizzBuzz using modern `switch` expression (not the classic if/else chain). Print 1–100 with Fizz, Buzz, FizzBuzz where appropriate.
2. Write a number-guessing game: generate a random number 1–100, let the user guess with `Scanner`, and print "too high", "too low", or "correct!" in a loop.
3. Write a method that takes an array of integers and returns a new array with duplicates removed — without using `Set`. Use nested loops and `continue`.

---

### 🟢 Methods & Parameter Passing

**What it is**: Methods are named, reusable blocks of code. Java is strictly pass-by-value — but for reference types, the "value" passed is the reference (memory address), not a copy of the object. This is a subtle but important distinction.

**Why it matters**: Misunderstanding pass-by-value for objects is one of the most common sources of bugs for Java beginners coming from other languages.

**How it works**:

```java
public class ParameterDemo {

    // Pass-by-value for primitives — the original is NOT modified
    static void doubleIt(int x) {
        x = x * 2;          // modifies only the local copy
    }

    // Pass-by-value for references — the object CAN be modified through the reference
    static void addItem(List<String> list, String item) {
        list.add(item);     // modifies the object the reference points to
    }

    // But reassigning the reference has no effect on the caller
    static void replaceList(List<String> list) {
        list = new ArrayList<>();   // only reassigns the local variable — caller unchanged
    }

    // Method overloading — same name, different parameter types
    static int add(int a, int b)       { return a + b; }
    static double add(double a, double b) { return a + b; }
    static int add(int a, int b, int c)   { return a + b + c; }

    public static void main(String[] args) {
        int n = 5;
        doubleIt(n);
        System.out.println(n);   // Still 5 — primitives are copied

        var items = new ArrayList<String>();
        addItem(items, "hello");
        System.out.println(items);   // [hello] — object was modified

        replaceList(items);
        System.out.println(items);   // [hello] — still the original list
    }
}
```

**Common pitfalls**:
- Thinking Java passes objects by reference — it passes the *reference by value*. You can mutate the object; you cannot make the caller's variable point to a different object.
- Overloading ambiguity — `add(1, 2)` when both `add(int, int)` and `add(long, long)` exist is fine; `add(1, null)` when both `add(String, String)` and `add(Object, Object)` exist causes a compile error.
- Using `void` when a result should be returned — prefer returning results over modifying shared state through parameters.

---
#### ✏️ Exercises

1. Write a method `swap(int[] arr, int i, int j)` that swaps two elements of an array. Call it and verify it works. Then write `swap(int a, int b)` and show why it *doesn't* work for primitives.
2. Write three overloaded `format` methods: one that formats an `int`, one that formats a `double` with 2 decimal places, and one that formats a `boolean` as "Yes"/"No".
3. Write a recursive `fibonacci(int n)` method. Then rewrite it iteratively. Compare their performance for `n=40` using `System.nanoTime()`.

---

### 🟢 Classes & Objects

**What it is**: A class is a blueprint defining data (fields) and behavior (methods). `new` creates an instance (object) of that class on the heap. The constructor initializes the object's state. `this` refers to the current instance.

**Why it matters**: Java is class-oriented at its core. Everything beyond trivial scripts is organized into classes. Getting comfortable with constructors, encapsulation, and the object lifecycle is prerequisite to everything else.

**How it works**:

```java
public class BankAccount {
    // Fields — encapsulated (private)
    private final String owner;
    private double balance;

    // Constructor
    public BankAccount(String owner, double initialBalance) {
        if (initialBalance < 0) throw new IllegalArgumentException("Balance can't be negative");
        this.owner = owner;
        this.balance = initialBalance;
    }

    // Methods
    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Deposit must be positive");
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > balance) throw new IllegalStateException("Insufficient funds");
        balance -= amount;
    }

    // Getter — no setter for balance; only deposit/withdraw can change it (encapsulation)
    public double getBalance() { return balance; }
    public String getOwner()   { return owner; }

    @Override
    public String toString() {
        return "BankAccount{owner='%s', balance=%.2f}".formatted(owner, balance);
    }
}

// Usage
var account = new BankAccount("Alice", 1000.0);
account.deposit(500.0);
account.withdraw(200.0);
System.out.println(account);   // BankAccount{owner='Alice', balance=1300.00}
```

**Common pitfalls**:
- Making all fields `public` — breaks encapsulation; any code can corrupt your object's state. Default to `private` fields.
- Exposing mutable objects via getters — if a field is a `List`, returning it directly lets callers modify it. Return `Collections.unmodifiableList(list)` or a copy.
- Not implementing `toString()`, `equals()`, and `hashCode()` on value objects — leads to confusing debug output and broken behavior in `Set`s and `Map`s.

---
#### ✏️ Exercises

1. Implement a `Temperature` class with a private `double celsius` field. Add constructor from Celsius, plus `static` factory methods `fromFahrenheit(double f)` and `fromKelvin(double k)`. Add `toCelsius()`, `toFahrenheit()`, `toKelvin()`.
2. Add `equals`, `hashCode`, and `toString` to `Temperature`. Put two equal temperatures into a `HashSet` — verify only one is stored.
3. Write a `Stack<T>` class backed by an `ArrayList`. Implement `push`, `pop`, `peek`, `isEmpty`, `size`. Throw an appropriate exception on pop/peek of an empty stack.

---

### 🟢 Arrays & Strings

**What it is**: Arrays are fixed-size, zero-indexed containers for a single type. `String` is an immutable object — every "modification" creates a new string. For building strings in a loop, use `StringBuilder`.

**Why it matters**: Arrays underpin most of Java's collection implementations. String handling appears in virtually every program. The immutability of `String` has important performance and safety implications.

**How it works**:

```java
// Arrays
int[] primes = {2, 3, 5, 7, 11};
System.out.println(primes.length);        // 5
System.out.println(Arrays.toString(primes));  // [2, 3, 5, 7, 11]
Arrays.sort(primes);

int[][] grid = new int[3][4];             // 2D array: 3 rows, 4 columns
grid[1][2] = 42;

// String — immutable
String s = "Hello";
s.toUpperCase();                          // does NOT modify s
s = s.toUpperCase();                      // reassign to get the result — "HELLO"

String csv = "Alice,30,Engineer";
String[] parts = csv.split(",");          // ["Alice", "30", "Engineer"]
String joined = String.join(" | ", parts);  // "Alice | 30 | Engineer"

// String.formatted (Java 15+) — prefer over printf for building strings
String msg = "Hello, %s! You are %d years old.".formatted("Alice", 30);

// StringBuilder — for building strings in loops
var sb = new StringBuilder();
for (int i = 1; i <= 5; i++) {
    sb.append(i).append(", ");
}
sb.setLength(sb.length() - 2);           // remove trailing ", "
System.out.println(sb);                   // 1, 2, 3, 4, 5
```

**Common pitfalls**:
- Concatenating strings in a loop with `+` — creates a new `String` object every iteration, O(n²) for n iterations. Use `StringBuilder`.
- Using `==` to compare strings — compares references, not content. `"hello" == "hello"` may be `true` (due to interning) but `new String("hello") == new String("hello")` is `false`. Always use `.equals()`.
- Off-by-one errors on array indices — arrays are 0-indexed; accessing `arr[arr.length]` throws `ArrayIndexOutOfBoundsException`.

---
#### ✏️ Exercises

1. Write a method `reverse(String s)` that reverses a string without using `StringBuilder.reverse()`. Use a `char[]` or `StringBuilder` manually.
2. Write a method `isPalindrome(String s)` that ignores case and non-alphanumeric characters (so `"A man, a plan, a canal: Panama"` returns `true`).
3. Write a method that takes a `String[]` of words and returns the most frequent word (case-insensitive). Handle ties by returning any one of them.

---

### 🟢 Packages & the Classpath

**What it is**: Packages are Java's namespace mechanism — `com.company.project.domain`. They map directly to directory structure. `import` brings types from other packages into scope. The classpath is the list of locations the JVM searches for compiled classes and JARs.

**Why it matters**: Without understanding packages, you'll copy-paste code into one massive file and wonder why you can't organize anything. Understanding the classpath is essential for debugging `ClassNotFoundException` — a rite of passage everyone goes through.

**How it works**:

```
src/
  com/myapp/
    model/
      User.java         → package com.myapp.model;
    service/
      UserService.java  → package com.myapp.service;
    Main.java           → package com.myapp;
```

```java
// User.java
package com.myapp.model;

public class User {
    public final String name;
    public User(String name) { this.name = name; }
}
```

```java
// UserService.java
package com.myapp.service;

import com.myapp.model.User;   // explicit import

public class UserService {
    public User findByName(String name) {
        return new User(name);
    }
}
```

```java
// Main.java
package com.myapp;

import com.myapp.model.User;
import com.myapp.service.UserService;

public class Main {
    public static void main(String[] args) {
        var svc = new UserService();
        User user = svc.findByName("Alice");
        System.out.println(user.name);
    }
}
```

**Common pitfalls**:
- Package name not matching the directory structure — `package com.myapp.model` must live in a `com/myapp/model/` directory or the compiler rejects it.
- Using wildcard imports (`import java.util.*`) in production code — it saves typing but obscures which types you actually use. IntelliJ will auto-manage imports for you.
- Confusing `public`, package-private (no modifier), `protected`, and `private` visibility — `public` is visible everywhere; no-modifier is visible only within the same package.

---
#### ✏️ Exercises

1. Create a proper package structure with at least three packages. Move the `BankAccount` class from an earlier exercise into `com.yourname.bank.model`. Fix all the import errors.
2. Create a package-private class (no `public` keyword). Try to instantiate it from another package. Read the compile error. Understand what it's telling you.
3. Compile your multi-package project from the command line (without an IDE). Use `javac -d out $(find src -name "*.java")` and then `java -cp out com.yourname.Main`.

---

## 🔵 Foundational

---

### 🔵 Inheritance, Interfaces & Polymorphism

**What it is**: `extends` lets one class inherit fields and methods from another. `implements` declares that a class fulfills a contract defined by an interface. Polymorphism means a variable of type `Animal` can hold a `Dog` object and call `makeSound()` — the runtime dispatches to `Dog.makeSound()`, not `Animal.makeSound()`.

**Why it matters**: This is the foundation of extensible design. Every major Java framework (Spring, JUnit, JDBC) is built on interfaces and polymorphism. Getting this right is the difference between code that is easy to test and extend vs. a tangled mess.

**How it works**:

```java
// Interface — a contract with no implementation (mostly)
public interface Shape {
    double area();
    double perimeter();

    // Default method — has an implementation; implementing classes can override
    default String describe() {
        return "Shape with area=%.2f".formatted(area());
    }
}

// Abstract class — partially implemented; forces subclasses to fill in the rest
public abstract class AbstractLogger {
    // Template method pattern
    public final void log(String message) {
        String formatted = format(message);   // subclass defines this
        write(formatted);
    }
    protected abstract String format(String message);
    protected abstract void write(String formatted);
}

// Concrete implementation
public class Circle implements Shape {
    private final double radius;
    public Circle(double radius) { this.radius = radius; }

    @Override public double area()      { return Math.PI * radius * radius; }
    @Override public double perimeter() { return 2 * Math.PI * radius; }
}

// Polymorphism in action
List<Shape> shapes = List.of(new Circle(5), new Rectangle(4, 6), new Triangle(3, 4, 5));
double totalArea = shapes.stream()
    .mapToDouble(Shape::area)    // dispatches to each concrete type's area()
    .sum();
```

**Common pitfalls**:
- Extending concrete classes just to reuse code — prefer composition over inheritance. Inherit only when there's a genuine "is-a" relationship.
- Making interfaces too large — the Interface Segregation Principle says many small, focused interfaces beat one fat one. A class implementing a 15-method interface likely only needs 3 of them.
- Forgetting `@Override` — without it, a typo in an override method name creates a new method silently instead of failing with a compile error.

---
#### ✏️ Exercises

1. Build a shapes library: `Shape` interface with `area()` and `perimeter()`. Implement `Circle`, `Rectangle`, `Triangle`. Write a method that finds the shape with the largest area from a `List<Shape>`.
2. Add a `Drawable` interface with a `draw()` method. Make `Circle` implement both `Shape` and `Drawable`. Write code that accepts a `List<Drawable>` and draws each one.
3. Implement `Comparable<Circle>` on your `Circle` class (compare by area). Put 5 circles in an `ArrayList` and call `Collections.sort()`. Verify the order.

---

### 🔵 Exception Handling

**What it is**: Java exceptions fall into two families: checked exceptions (must be declared or caught — `IOException`, `SQLException`) and unchecked exceptions (runtime exceptions — `NullPointerException`, `IllegalArgumentException`). `try`-with-resources automatically closes `AutoCloseable` resources.

**Why it matters**: Proper exception handling is what separates programs that crash with a stack trace from ones that fail gracefully and give users useful messages. I'd say 30% of code review feedback in Java is about exception handling.

**How it works**:

```java
// Custom exceptions
public class InsufficientFundsException extends RuntimeException {
    private final double shortfall;
    public InsufficientFundsException(double shortfall) {
        super("Insufficient funds — shortfall: %.2f".formatted(shortfall));
        this.shortfall = shortfall;
    }
    public double shortfall() { return shortfall; }
}

// try-with-resources — file is closed automatically, even if an exception is thrown
public List<String> readLines(Path path) throws IOException {
    try (var reader = Files.newBufferedReader(path)) {
        return reader.lines().toList();
    }
    // No finally needed — AutoCloseable handles it
}

// Catching and rethrowing with context
public User loadUser(long id) {
    try {
        return userDao.findById(id);
    } catch (SQLException e) {
        throw new RuntimeException("Failed to load user id=" + id, e);  // preserve cause
    }
}

// Multi-catch (Java 7+)
try {
    riskyOperation();
} catch (IOException | SQLException e) {
    logger.error("Operation failed", e);
}
```

**Common pitfalls**:
- Swallowing exceptions silently: `catch (Exception e) { }` — this is the single most dangerous pattern in Java. At minimum, log the exception.
- Catching `Exception` or `Throwable` too broadly — catch the most specific type you can handle. Catching `Throwable` swallows `OutOfMemoryError` and `StackOverflowError`.
- Losing the original cause when rethrowing — always pass the original exception as the `cause` argument: `new RuntimeException("context", originalException)`.

---
#### ✏️ Exercises

1. Write a `parsePositiveInt(String s)` method that throws an `IllegalArgumentException` with a helpful message if the string is null, blank, not numeric, or not positive.
2. Write a `copyFile(Path src, Path dest)` method using `try`-with-resources. Handle `FileNotFoundException` and `IOException` differently with different error messages.
3. Create a custom `ValidationException` that holds a `List<String>` of error messages. Throw it from a user input validation method and catch it in a caller that prints each error on its own line.

---

### 🔵 Collections Framework

**What it is**: `java.util.Collections` is a hierarchy of interfaces (`List`, `Set`, `Map`, `Queue`, `Deque`) with multiple implementations. `ArrayList`, `HashMap`, and `HashSet` cover 90% of use cases. Choose based on the access pattern you need.

**Why it matters**: Picking the wrong collection type is a performance trap. `ArrayList.contains()` is O(n); `HashSet.contains()` is O(1). Knowing the complexity of common operations is table-stakes for code review.

**How it works**:

```java
// List — ordered, allows duplicates
List<String> names = new ArrayList<>();      // resizable array
names.add("Alice");
names.add("Bob");
names.add(0, "Zara");                        // insert at index
names.remove("Bob");
Collections.sort(names);

// Use List.of() for immutable lists
List<String> fixed = List.of("a", "b", "c");

// Map — key-value pairs, keys are unique
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 95);
scores.put("Bob", 87);
scores.getOrDefault("Charlie", 0);           // 0 — key doesn't exist
scores.computeIfAbsent("Dave", k -> 100);    // put only if absent

// Iterating a Map — use entrySet()
for (var entry : scores.entrySet()) {
    System.out.printf("%s: %d%n", entry.getKey(), entry.getValue());
}

// Set — no duplicates
Set<String> unique = new HashSet<>(names);   // deduplicate a list
Set<String> sorted = new TreeSet<>(names);   // keeps insertion order sorted

// Queue / Deque — FIFO and LIFO
Deque<String> stack = new ArrayDeque<>();
stack.push("first");
stack.push("second");
System.out.println(stack.pop());             // "second" — LIFO
```

**Collection selection cheat sheet**:
| Need | Use |
|---|---|
| Ordered list, fast random access | `ArrayList` |
| Frequent insertions/deletions at head/tail | `ArrayDeque` |
| Fast key lookup | `HashMap` |
| Key lookup + insertion order preserved | `LinkedHashMap` |
| Key lookup + sorted keys | `TreeMap` |
| Unique elements, fast membership test | `HashSet` |
| Unique + sorted elements | `TreeSet` |

**Common pitfalls**:
- Modifying a `List.of()` / `Map.of()` — they're immutable; `add()` throws `UnsupportedOperationException`. To get a mutable copy: `new ArrayList<>(List.of(...))`.
- Using `HashMap` and expecting consistent iteration order — use `LinkedHashMap` if order matters.
- Calling `remove(int index)` vs. `remove(Object o)` on a `List<Integer>` — `list.remove(1)` removes the element at index 1; `list.remove(Integer.valueOf(1))` removes the element with value 1. They do different things.

---
#### ✏️ Exercises

1. Count the frequency of each word in a paragraph (split by spaces) using a `HashMap<String, Integer>`. Print the top 5 most frequent words.
2. Write a `uniqueChars(String s)` method that returns the characters of `s` that appear exactly once, in the order they first appeared. Use a `LinkedHashMap` to track counts while preserving order.
3. Implement a simple LRU cache using `LinkedHashMap` (override `removeEldestEntry`). The cache should evict the least recently used entry when it exceeds a given capacity.

---

### 🔵 Generics

**What it is**: Generics let you write type-safe, reusable code — `List<String>` vs. the old `List` of `Object`. Type parameters (`<T>`, `<K, V>`) are checked at compile time and erased at runtime (type erasure). Wildcards (`?`) allow flexible method signatures.

**Why it matters**: Generics eliminate casting and `ClassCastException` at runtime. Understanding bounded wildcards (`? extends T`, `? super T`) is essential once you write utility methods that work on collections of different types.

**How it works**:

```java
// Generic class
public class Pair<A, B> {
    private final A first;
    private final B second;
    public Pair(A first, B second) { this.first = first; this.second = second; }
    public A first()  { return first; }
    public B second() { return second; }

    public static <A, B> Pair<A, B> of(A a, B b) { return new Pair<>(a, b); }
}

// Generic method
public static <T extends Comparable<T>> T max(List<T> list) {
    if (list.isEmpty()) throw new NoSuchElementException();
    T result = list.get(0);
    for (T item : list) {
        if (item.compareTo(result) > 0) result = item;
    }
    return result;
}

// Wildcards
// "? extends T" — read from (producer). You can GET items, but not ADD (except null)
public double sumAreas(List<? extends Shape> shapes) {
    return shapes.stream().mapToDouble(Shape::area).sum();
}

// "? super T" — write to (consumer). You can ADD items, but GET returns Object
public void addShapes(List<? super Circle> list) {
    list.add(new Circle(1.0));
}
```

> **Remember PECS: Producer Extends, Consumer Super.** If you're reading from a collection, use `? extends T`. If you're writing to it, use `? super T`.

**Common pitfalls**:
- Creating generic arrays (`new T[10]`) — you can't; type erasure makes this impossible. Use `ArrayList<T>` instead.
- Confusing `List<?>` with `List<Object>` — `List<?>` is read-only (you can only add `null`); `List<Object>` accepts any object but doesn't accept `List<String>` where a `List<Object>` is expected.
- Overcomplicating wildcards early on — for your first month, stick to `<T extends SomeInterface>` and come back to `? super T` when you actually need it.

---
#### ✏️ Exercises

1. Write a generic `Optional`-like class `Maybe<T>` with `empty()`, `of(T value)`, `isPresent()`, and `get()` methods (throw an exception if empty).
2. Write a generic `filter(List<T> list, Predicate<T> pred)` method that returns a new list of elements matching the predicate. (Yes, `Stream` does this — implement it from scratch to understand how it works.)
3. Write a `copyFromTo(List<? extends T> source, List<? super T> destination)` method. Demonstrate why the wildcard bounds are necessary by trying to call it with mismatched types and reading the compile error.

---

### 🔵 Lambdas & Functional Interfaces

**What it is**: A lambda is a short anonymous function: `(x) -> x * 2`. A functional interface is any interface with exactly one abstract method (annotated `@FunctionalInterface`). Java's `java.util.function` package provides the common ones: `Function<T,R>`, `Predicate<T>`, `Consumer<T>`, `Supplier<T>`.

**Why it matters**: Lambdas eliminated much of Java's verbosity. Modern Java APIs (Streams, CompletableFuture, Spring) are built around functional interfaces. Being fluent with them is non-negotiable.

**How it works**:

```java
import java.util.function.*;

// Function<T, R> — takes T, returns R
Function<String, Integer> strLen = s -> s.length();
Function<String, Integer> strLen2 = String::length;  // method reference — same thing

// Predicate<T> — takes T, returns boolean
Predicate<String> isLong = s -> s.length() > 5;
Predicate<String> startsWithA = s -> s.startsWith("A");
Predicate<String> combined = isLong.and(startsWithA);   // AND composition

// Consumer<T> — takes T, returns void
Consumer<String> printer = System.out::println;          // method reference

// Supplier<T> — takes nothing, returns T
Supplier<List<String>> listFactory = ArrayList::new;

// BiFunction<T, U, R> — takes two args
BiFunction<String, Integer, String> repeat = (s, n) -> s.repeat(n);

// Composing functions
Function<Integer, Integer> times2 = x -> x * 2;
Function<Integer, Integer> plus3  = x -> x + 3;
Function<Integer, Integer> times2ThenPlus3 = times2.andThen(plus3);
System.out.println(times2ThenPlus3.apply(5));  // (5 * 2) + 3 = 13
```

**Common pitfalls**:
- Mutating variables from the enclosing scope inside a lambda — variables used in a lambda must be effectively final. The compiler enforces this because lambdas can outlive the stack frame.
- Writing lambdas that are too long — if it's more than 2–3 lines, extract it to a named method and use a method reference instead.
- Ignoring method references — `String::length` is more readable than `s -> s.length()`. Prefer them when the mapping is clear.

---
#### ✏️ Exercises

1. Write a `transform(List<T> list, Function<T, R> fn)` method. Use it to (a) convert a list of strings to their lengths, and (b) convert a list of integers to their square roots.
2. Write a `retry(Supplier<T> task, int maxAttempts, Predicate<Exception> retryOn)` method that retries `task` up to `maxAttempts` times if the thrown exception matches `retryOn`.
3. Build a simple function pipeline class that lets you chain transformations: `Pipeline.of(List.of(1,2,3)).map(x -> x * 2).filter(x -> x > 3).toList()`. Implement it with a list of `Function`s applied in sequence.

---

### 🔵 Streams API

**What it is**: `Stream<T>` is a lazily-evaluated pipeline for processing sequences of data. Operations are either intermediate (return a new stream: `filter`, `map`, `sorted`, `distinct`) or terminal (produce a result: `collect`, `forEach`, `reduce`, `count`). A stream is consumed once — you can't re-use it.

**Why it matters**: Streams replace most loops in modern Java code. They're more composable, more readable, and can be parallelized with `.parallelStream()`. `Optional` — the stream for 0 or 1 elements — eliminates most `null` checks.

**How it works**:

```java
List<String> names = List.of("Alice", "Bob", "Charlie", "Anna", "Brian");

// Basic pipeline
List<String> result = names.stream()
    .filter(n -> n.startsWith("A"))    // intermediate
    .map(String::toUpperCase)          // intermediate
    .sorted()                          // intermediate
    .toList();                         // terminal (Java 16+)
// result: [ALICE, ANNA]

// Collectors
Map<Integer, List<String>> byLength = names.stream()
    .collect(Collectors.groupingBy(String::length));
// {3=[Bob], 5=[Alice, Brian], 7=[Charlie], 4=[Anna]}

String joined = names.stream()
    .collect(Collectors.joining(", ", "[", "]"));
// [Alice, Bob, Charlie, Anna, Brian]

// reduce
int total = IntStream.rangeClosed(1, 10)
    .reduce(0, Integer::sum);   // 55

// flatMap — flatten a stream of streams
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4), List.of(5));
List<Integer> flat = nested.stream()
    .flatMap(Collection::stream)
    .toList();   // [1, 2, 3, 4, 5]

// Optional
Optional<String> first = names.stream()
    .filter(n -> n.startsWith("Z"))
    .findFirst();
String name = first.orElse("Unknown");   // "Unknown" — no match
```

**Common pitfalls**:
- Calling a terminal operation twice on the same stream — throws `IllegalStateException`. A stream can only be consumed once.
- Using `stream().forEach()` when a simple `for-each` loop is clearer — streams shine for transformations and aggregations, not simple iteration with side effects.
- Using `.parallel()` thoughtlessly — parallel streams have overhead and can cause race conditions if the operations have side effects. Benchmark before using.

---
#### ✏️ Exercises

1. Given a list of `Employee` objects with `name`, `department`, and `salary` fields: use streams to find the highest-paid employee in each department.
2. Given a list of sentences (strings), use streams to find the top-5 most frequent words across all sentences (split by spaces, case-insensitive).
3. Implement `Optional.flatMap` behavior manually: write a method `flatMap(Optional<T> opt, Function<T, Optional<U>> fn)` that returns an empty `Optional` if `opt` is empty, otherwise applies `fn` to the value.

---

### 🔵 I/O & NIO.2

**What it is**: `java.nio.file` (`NIO.2`, introduced Java 7) is the modern file I/O API. `Path` represents a file location; `Files` is a utility class with static methods for reading, writing, copying, and walking files. The older `java.io` classes (`File`, `FileInputStream`) are largely superseded but still appear in legacy code.

**Why it matters**: Every server-side program reads config files, writes logs, or processes uploaded data. NIO.2 is vastly better than the old `File` API — cleaner, safer, and integrates naturally with Streams.

**How it works**:

```java
import java.nio.file.*;
import java.nio.charset.StandardCharsets;

// Reading
Path path = Path.of("data/users.txt");
List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8);
String content = Files.readString(path);    // entire file as one String

// Stream-based reading (lazy — good for large files)
try (Stream<String> stream = Files.lines(path)) {
    long count = stream.filter(line -> line.contains("ERROR")).count();
}

// Writing
Files.writeString(Path.of("output.txt"), "Hello, file!");
Files.write(Path.of("lines.txt"), List.of("line1", "line2", "line3"));

// Appending
Files.writeString(Path.of("log.txt"), "new entry\n",
    StandardOpenOption.CREATE, StandardOpenOption.APPEND);

// Walking a directory tree
try (Stream<Path> paths = Files.walk(Path.of("src"))) {
    paths.filter(p -> p.toString().endsWith(".java"))
         .forEach(System.out::println);
}

// Creating, copying, moving, deleting
Files.createDirectories(Path.of("output/reports"));
Files.copy(Path.of("src.txt"), Path.of("dest.txt"), StandardCopyOption.REPLACE_EXISTING);
Files.move(Path.of("old.txt"), Path.of("new.txt"));
Files.deleteIfExists(Path.of("temp.txt"));
```

**Common pitfalls**:
- Not specifying a charset on `readAllLines` — defaults to UTF-8 since Java 11, but explicitly specifying `StandardCharsets.UTF_8` is clearer and protects against platform default charset issues on older JVMs.
- Not using `try`-with-resources for `Files.lines()` — the underlying file handle is only closed when the stream is closed. Leaking it causes "too many open files" errors.
- Using the old `new File(path)` API — prefer `Path.of(...)` and `Files.*` for all new code.

---
#### ✏️ Exercises

1. Write a program that reads a CSV file of `name,age,city` records, parses each line, and writes a new CSV sorted by age.
2. Write a word-count program similar to Unix `wc -w`: count words across all `.txt` files in a given directory (non-recursively). Use `Files.walk` with `maxDepth(1)`.
3. Implement a simple file-based log rotator: if `app.log` exceeds 1 MB, rename it to `app.log.1` (overwriting any existing one) and create a new empty `app.log`.

---

## 🔴 Advanced

---

### 🔴 Concurrency & Virtual Threads

**What it is**: Java's concurrency model lets multiple threads run simultaneously. The classic tools are `Thread`, `Runnable`, `synchronized`, and `java.util.concurrent`. Java 21 added **virtual threads** — lightweight, JVM-managed threads that can scale to millions without the OS-thread overhead, making blocking code performant again.

**Why it matters**: Every server handles concurrent requests. Understanding thread safety prevents data corruption; understanding virtual threads lets you write simple blocking code that scales like async code.

**How it works**:

```java
// The modern way: ExecutorService + Callable/Future
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<Integer> future = pool.submit(() -> computeExpensiveResult());
Integer result = future.get();   // blocks until done
pool.shutdown();

// CompletableFuture — non-blocking async pipelines
CompletableFuture<String> cf = CompletableFuture
    .supplyAsync(() -> fetchData())          // runs on ForkJoinPool
    .thenApply(data -> parse(data))          // transforms result
    .thenApply(parsed -> format(parsed))
    .exceptionally(ex -> "Error: " + ex.getMessage());

String value = cf.join();   // block and get result

// Java 21 Virtual Threads — the game changer
// Old: 1 OS thread per request → limits to ~10K concurrent requests
// New: 1 virtual thread per request → millions of concurrent requests
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1));  // blocking is fine — VT parks, not blocks OS thread
            return "done";
        });
    }
}

// Thread safety — when multiple threads share mutable state
public class SafeCounter {
    private final AtomicInteger count = new AtomicInteger(0);
    public void increment() { count.incrementAndGet(); }
    public int get()        { return count.get(); }
}
```

**Common pitfalls**:
- Using `synchronized` on the wrong object — `synchronized(this)` in an instance method locks on the instance, but if two threads have different instances they don't synchronize at all.
- Mixing virtual threads with `ThreadLocal` patterns — `ThreadLocal` works with virtual threads but can leak if not cleaned up since VTs are pooled under the hood. Prefer `ScopedValue` (Java 21 preview) for new code.
- Calling `future.get()` without a timeout — if the task hangs, your thread hangs forever. Always use `get(timeout, TimeUnit)`.

---
#### ✏️ Exercises

1. Write a `ParallelDownloader` that takes a list of URLs (simulate with `Thread.sleep`) and downloads them concurrently using `ExecutorService`. Return results in the order they were submitted, not the order they completed.
2. Reproduce a race condition: two threads incrementing a shared `int` counter 1,000,000 times each. Verify the result is wrong, then fix it with `AtomicInteger`. Verify the result is now correct.
3. Write an HTTP simulation using virtual threads: spawn 10,000 virtual threads, each sleeping for 100ms (simulating a DB call), then returning a result. Time it with a platform thread pool of 200 threads and compare.

---

### 🔴 Java Memory Model & GC

**What it is**: The JVM divides memory into the heap (objects), stack (frames per thread), metaspace (class metadata), and native memory. The garbage collector automatically reclaims unreachable heap objects. Java 21's default GC is G1 (Garbage First); ZGC is available for low-latency requirements.

**Why it matters**: Memory leaks in Java are subtler than in C — they're usually *logical* leaks (references held too long) rather than forgetting to free. Understanding GC tuning is the difference between an app that pauses for seconds and one that pauses for milliseconds.

**How it works**:

```bash
# JVM flags for tuning and observability
java -Xms512m -Xmx2g          # min/max heap
java -XX:+UseZGC               # use ZGC (low latency, Java 15+)
java -XX:+PrintGCDetails        # verbose GC logging (old way)
java -Xlog:gc*:file=gc.log      # modern GC logging

# Profile heap with JFR
java -XX:StartFlightRecording=duration=60s,filename=app.jfr MyApp
```

```java
// Common logical memory leak: static map that grows unbounded
class Cache {
    private static final Map<String, byte[]> CACHE = new HashMap<>();
    // Nothing ever removes entries — CACHE grows until OOM!

    // Fix: use a bounded cache or WeakReference
    private static final Map<String, WeakReference<byte[]>> WEAK_CACHE = new HashMap<>();
}

// soft references — GC collects them only when memory is low
SoftReference<byte[]> softRef = new SoftReference<>(new byte[1024 * 1024]);

// Understanding GC generations (G1)
// Young gen: eden (new objects) → survivor spaces
// Old gen: long-lived objects
// Minor GC: collects young gen — fast (ms)
// Major/Full GC: collects old gen — slower (10s of ms with G1, <10ms with ZGC)
```

**Common pitfalls**:
- Adding objects to a static `Map` or `List` that is never cleared — classic logical memory leak. Use a profiler to find them.
- Setting `-Xmx` too high "just in case" — wastes memory that could be used by other processes. Size based on actual measurement.
- Assuming `System.gc()` does anything useful — it's a *hint*, not a command. The JVM ignores it freely.

---
#### ✏️ Exercises

1. Deliberately create a memory leak: a static `List` that a background thread adds to indefinitely. Run with `-Xmx64m` and watch the `OutOfMemoryError`. Fix it.
2. Use VisualVM or JDK Mission Control to take a heap dump of a running application. Find the top 5 objects by heap size.
3. Write a benchmark that allocates 1 million small objects in a loop, once with object pooling and once without. Profile the GC activity with `-Xlog:gc*` and compare pause times.

---

### 🔴 Reflection & Annotations

**What it is**: Reflection lets you inspect and invoke Java classes, methods, and fields at runtime — even private ones. Annotations are metadata you attach to code that can be read at compile-time (annotation processors) or runtime (reflection). Every framework you use — Spring, JUnit, Jackson — is built on these two features.

**Why it matters**: You almost never write reflection in application code, but you *read* reflective code constantly when debugging frameworks. Understanding how `@Autowired` or `@Test` works demystifies the magic.

**How it works**:

```java
// Custom annotation
@Retention(RetentionPolicy.RUNTIME)   // available at runtime via reflection
@Target(ElementType.METHOD)
public @interface LogExecutionTime {
    String label() default "";
}

// Reflection-based annotation processor
public class AnnotationRunner {
    public static void run(Object target) throws Exception {
        Class<?> clazz = target.getClass();
        for (Method method : clazz.getDeclaredMethods()) {
            if (method.isAnnotationPresent(LogExecutionTime.class)) {
                LogExecutionTime ann = method.getAnnotation(LogExecutionTime.class);
                long start = System.nanoTime();
                method.invoke(target);
                long elapsed = System.nanoTime() - start;
                String label = ann.label().isEmpty() ? method.getName() : ann.label();
                System.out.printf("%s took %.2f ms%n", label, elapsed / 1_000_000.0);
            }
        }
    }
}

// Using it
class Service {
    @LogExecutionTime(label = "data-fetch")
    public void fetchData() throws InterruptedException {
        Thread.sleep(150);
    }
}

public static void main(String[] args) throws Exception {
    AnnotationRunner.run(new Service());
    // Output: data-fetch took 150.xx ms
}
```

**Common pitfalls**:
- Forgetting `@Retention(RetentionPolicy.RUNTIME)` — without it, the annotation is erased at compile time and `isAnnotationPresent()` always returns false.
- Calling `setAccessible(true)` in production code — it bypasses the module system and access checks. It works today but may break in future Java versions that enforce strong encapsulation.
- Relying heavily on reflection in hot paths — it's significantly slower than direct calls. Cache `Method` objects if you must use reflection in a loop.

---
#### ✏️ Exercises

1. Write a `@NotNull` annotation and a `validate(Object obj)` method that uses reflection to find all fields annotated with `@NotNull` and throws a `ValidationException` if any are null.
2. Write a simple dependency injection container: given a class, use reflection to find `@Inject`-annotated fields and set them with instances it constructs (assuming no-arg constructors).
3. Write a JSON serializer using reflection: given any object, use `getDeclaredFields()` to produce `{"fieldName": "fieldValue", ...}`. Handle `String`, `int`, `boolean`, and nested objects.

---

### 🔴 Records, Sealed Classes & Pattern Matching

**What it is**: Three modern Java features (Java 16–21) for safer, more expressive data modeling. **Records** are concise immutable data carriers. **Sealed classes** restrict which classes can extend a type, making hierarchies exhaustive and checkable. **Pattern matching** in `switch` lets you dispatch on type and destructure in one step.

**Why it matters**: These features bring Java closer to Kotlin and Scala in expressiveness. They eliminate entire categories of boilerplate and enable the compiler to verify exhaustiveness — if you add a new subtype, every switch on the sealed hierarchy becomes a compile error until you handle it.

**How it works**:

```java
// Record — generates constructor, accessors, equals, hashCode, toString automatically
public record Point(double x, double y) {
    // Compact constructor for validation
    public Point {
        if (Double.isNaN(x) || Double.isNaN(y))
            throw new IllegalArgumentException("Coordinates cannot be NaN");
    }

    // Custom method
    public double distanceTo(Point other) {
        return Math.hypot(this.x - other.x, this.y - other.y);
    }
}

// Sealed interface — only these implementations exist
public sealed interface Shape permits Circle, Rectangle, Triangle {}

public record Circle(double radius)            implements Shape {}
public record Rectangle(double w, double h)   implements Shape {}
public record Triangle(double a, double b, double c) implements Shape {}

// Pattern matching switch — exhaustive (compiler knows all permitted types)
public static double area(Shape shape) {
    return switch (shape) {
        case Circle c            -> Math.PI * c.radius() * c.radius();
        case Rectangle r         -> r.w() * r.h();
        case Triangle(var a, var b, var c) -> {   // record deconstruction (Java 21)
            double s = (a + b + c) / 2;
            yield Math.sqrt(s * (s-a) * (s-b) * (s-c));
        }
    };
    // No 'default' needed — sealed hierarchy is exhaustive!
    // Add a new Shape subtype → compile error here until you handle it
}
```

**Common pitfalls**:
- Trying to make a record mutable — records are shallowly immutable (the reference can't change), but if a field is a `List`, its *contents* can still be mutated. Return `List.copyOf()` from accessors.
- Putting domain logic in records — records are data carriers, not service objects. Keep them thin; put business logic elsewhere.
- Not using sealed types when you have a closed hierarchy — every `Shape` class hierarchy in a codebase is a sealed hierarchy waiting to be declared. The compiler will reward you.

---
#### ✏️ Exercises

1. Model a `Result<T>` type with two sealed subtypes: `Success<T>` (holds a value) and `Failure<T>` (holds an exception). Write a `map` method using `switch` pattern matching.
2. Model a JSON AST with a sealed interface: `JsonValue` with subtypes `JsonString`, `JsonNumber`, `JsonBoolean`, `JsonNull`, `JsonArray`, `JsonObject`. Write a pretty-printer using pattern matching.
3. Replace an existing class hierarchy in one of your earlier projects with records + a sealed interface. Measure how much code you removed.

---

### 🔴 Modules (JPMS)

**What it is**: The Java Platform Module System (JPMS), introduced in Java 9, adds a third level of encapsulation above packages: modules. A module declares what it requires and what it exports via `module-info.java`. Code in a non-exported package is completely invisible to other modules — even via reflection (unless explicitly opened).

**Why it matters**: Modules enforce architectural boundaries at the compiler and JVM level. You can build smaller runtime images with `jlink`. You encounter module errors when adding libraries to Java 9+ projects that weren't designed for JPMS.

**How it works**:

```
project/
  src/
    com.myapp.core/
      module-info.java
      com/myapp/core/
        User.java
        UserRepository.java
    com.myapp.api/
      module-info.java
      com/myapp/api/
        UserController.java
```

```java
// com.myapp.core/module-info.java
module com.myapp.core {
    exports com.myapp.core;                    // public API
    // com.myapp.core.internal is NOT exported — not visible to other modules
}

// com.myapp.api/module-info.java
module com.myapp.api {
    requires com.myapp.core;       // declare dependency
    requires java.net.http;        // JDK module
}
```

```bash
# Build with modules
javac -d out --module-source-path src $(find src -name "*.java")

# Create a minimal runtime image (only includes the modules you need!)
jlink --module-path out:$JAVA_HOME/jmods \
      --add-modules com.myapp.api \
      --output runtime-image

# Run it — no JDK needed on the target machine
./runtime-image/bin/java -m com.myapp.api/com.myapp.api.Main
```

**Common pitfalls**:
- Forgetting `requires` for transitive dependencies — if your module uses a type from a module your dependency provides, you need `requires transitive` in the dependency or a direct `requires` in your module.
- Mixing classpath and module path — you can put non-module JARs on the classpath alongside modular code (they become "unnamed module"), but it's messy. Prefer all-module or all-classpath for clarity.
- Reflection across module boundaries — `Class.forName` and `method.invoke` across module boundaries fails unless the target module uses `opens`. This is how JPMS breaks legacy frameworks.

---
#### ✏️ Exercises

1. Convert your multi-package `BankAccount` project from earlier into a proper multi-module project. Write `module-info.java` for each module. Fix all the compile errors.
2. Add a fourth module that tries to access a non-exported package from another module. Read and understand the resulting error.
3. Use `jlink` to create a runtime image for a simple "Hello, World" Java app. Measure the size of the runtime image vs. a full JDK installation.

---

### 🔴 Performance & JVM Internals

**What it is**: The JVM runs your bytecode through an interpreter initially, then the JIT compiler identifies hot methods and compiles them to native machine code with aggressive optimizations: method inlining, escape analysis, dead code elimination, loop unrolling. Understanding this — and how to profile — is what makes you a performance-conscious engineer.

**Why it matters**: Most Java performance problems are not where you think they are. Profiling first, optimizing second is the only disciplined approach. Guessing at optimizations without measurement is usually wrong and often harmful.

**How it works**:

```bash
# Java Flight Recorder — zero-overhead profiling (production-safe)
java -XX:StartFlightRecording=duration=30s,filename=app.jfr,settings=profile MyApp

# Async-profiler — CPU and allocation profiling
java -agentpath:./libasyncProfiler.so=start,event=cpu,file=flamegraph.html MyApp

# JVM flags that expose JIT behavior
java -XX:+PrintCompilation MyApp         # show methods being JIT-compiled
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining MyApp  # show inlining decisions
```

```java
// Microbenchmarking with JMH (Java Microbenchmark Harness)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@State(Scope.Thread)
public class StringBenchmark {
    private static final int N = 1000;

    @Benchmark
    public String concatenation() {
        String result = "";
        for (int i = 0; i < N; i++) result += i;   // O(n²) — bad
        return result;
    }

    @Benchmark
    public String stringBuilder() {
        var sb = new StringBuilder();
        for (int i = 0; i < N; i++) sb.append(i);  // O(n) — good
        return sb.toString();
    }
}
// Run: java -jar benchmarks.jar StringBenchmark
```

**Common pitfalls**:
- Writing microbenchmarks without JMH — `System.nanoTime()` loops are meaningless for JVM code because JIT warmup, GC, and OS scheduling all affect results. Use JMH or don't benchmark at all.
- Optimizing before profiling — I can't say this enough. Profile first. The hot path is almost always not where you expect.
- Misunderstanding JIT warmup — a method doesn't get JIT-compiled until it's called ~10,000 times (C2 tier). Benchmarks that don't account for warmup measure interpreter performance, not optimized performance.

---
#### ✏️ Exercises

1. Set up JMH in a Maven/Gradle project. Write benchmarks for the string concatenation vs. `StringBuilder` comparison. Run them and read the output.
2. Create a JFR recording of a running application (30 seconds). Open it in JDK Mission Control. Identify the method with the most CPU samples.
3. Write a tight loop that allocates many small objects. Profile it with async-profiler's allocation mode. Refactor to reduce allocations (e.g., use primitives instead of boxed types, reuse objects). Measure the improvement.

---

## Section 5 — Popular Libraries & Ecosystem

### Testing

| Tool | What it does | Simple Example |
|---|---|---|
| **JUnit 5** | The standard Java testing framework — parameterized tests, extensions, nested test classes | `@Test void shouldAdd() { assertEquals(4, calc.add(2, 2)); }` |
| **Mockito** | Mocking framework — create test doubles for dependencies | `var mock = mock(UserRepository.class); when(mock.findById(1L)).thenReturn(user);` |
| **AssertJ** | Fluent assertion library — far more readable than JUnit's built-ins | `assertThat(list).hasSize(3).contains("Alice").doesNotContain("Eve");` |

### Build Tools

| Tool | What it does | When to use |
|---|---|---|
| **Maven** | Convention-over-configuration build tool; `pom.xml`; huge ecosystem support | Use it unless you have a specific reason not to — it's everywhere in enterprise Java |
| **Gradle** | Flexible, fast build tool with Kotlin/Groovy DSL | Android projects and Kotlin-heavy codebases; better incremental builds than Maven |

### Utilities

```java
// Guava (Google) — fills gaps in the JDK
// Immutable collections, Multimap, Optional utilities, caching
ImmutableList<String> list = ImmutableList.of("a", "b", "c");
Cache<String, String> cache = CacheBuilder.newBuilder()
    .maximumSize(100)
    .expireAfterWrite(Duration.ofMinutes(10))
    .build();

// Apache Commons Lang — string utilities, reflection helpers
StringUtils.isBlank("  ");          // true
StringUtils.abbreviate("Hello, World!", 8);  // "Hello..."
```

| Tool | What it does | When to use |
|---|---|---|
| **Guava** | Immutable collections, caching, Multimap, string utilities, event bus | When the JDK is missing something obvious; add selectively |
| **Apache Commons Lang** | `StringUtils`, `ArrayUtils`, `ToStringBuilder`, reflection helpers | Utility code where JDK falls short |
| **SLF4J + Logback** | The standard Java logging stack — SLF4J is the API, Logback is the implementation | Every real application. Use `LoggerFactory.getLogger(getClass())` |
| **Jackson** | JSON serialization/deserialization | REST APIs, config files, any JSON I/O |

### HTTP

```java
// java.net.http (built-in, Java 11+) — no extra dependency needed
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/users"))
    .GET()
    .build();
HttpResponse<String> response = client.send(request, BodyHandlers.ofString());
System.out.println(response.body());
```

For more complex HTTP clients (retry, circuit breaking, pooling), look at **OkHttp** (from Square) or use the HTTP client bundled with Spring.

---

## Section 6 — Project Ideas

### 1. [Small] Personal Finance Tracker (CLI)

**Timeline**: 1–2 weeks

Build a command-line app that reads and writes transactions to a CSV file, with summaries and category breakdowns. Simple, file-based, no databases.

**Features**:
- Add, list, and delete transactions (date, amount, category, description)
- Summarize total income/expenses by month and category
- Export a filtered report to a new CSV
- Read/write persistence using `java.nio.file`

**Concepts practiced**: Classes & objects, Collections, Streams, File I/O, `record` types (each transaction is a record), exception handling
**Stack**: Pure Java, CSV files, command-line arguments with a simple args parser

---

### 2. [Medium] Library Book Catalog (REST API)

**Timeline**: 3–5 weeks

Build a REST API that manages a collection of books. Use an embedded database (H2) via raw JDBC, implement proper layering (controller → service → repository), and write a comprehensive test suite.

**Features**:
- CRUD endpoints for books (title, author, ISBN, availability)
- Search by author or title using a query parameter
- Borrow/return workflow with availability tracking
- Full JUnit 5 + Mockito test suite for service layer
- Maven build with Checkstyle and Spotless configured

**Concepts practiced**: OOP (layered architecture), Generics, Exception handling (custom exceptions per layer), Lambdas + Streams (in service logic), Interfaces (repository abstraction), I/O (JDBC), Testing
**Stack**: Java 21, Java's built-in `com.sun.net.httpserver` or Javalin (lightweight), H2 in-memory database, JDBC

---

### 3. [Stretch] Concurrent Task Queue with Observability

**Timeline**: Open-ended (6–10 weeks)

Build a robust task processing system: producers submit work, a thread pool processes it, results are stored, and a web dashboard shows live metrics. This one pushes every advanced concept in this guide.

**Features**:
- Producer API to submit `Task` objects (sealed interface: `ComputeTask`, `IOTask`, `NetworkTask`)
- Thread pool implementation with configurable concurrency, using `ExecutorService` and `CompletableFuture`
- Virtual thread support for I/O-bound tasks (Java 21)
- Retry logic with exponential backoff (annotations + reflection, or explicit)
- Persistent task log using NIO.2 (append to file, rotate at size limit)
- Live metrics endpoint: queue depth, tasks/sec, average duration, error rate
- JFR-based profiling hooks in the hot path
- JPMS-modularized: `tasks.api`, `tasks.core`, `tasks.metrics`, `tasks.cli`

**Concepts practiced**: Everything. Sealed types, records, generics, concurrency, virtual threads, NIO.2, reflection/annotations, modules, performance profiling
**Stack**: Java 21, JMH for benchmarking, JFR for profiling, simple HTTP server for the metrics endpoint

---

## Section 7 — What's Next

You've covered the Java language thoroughly — types, OOP, collections, generics, functional programming, concurrency, the memory model, modern features, and JVM internals. Here's where to go from here.

### Adjacent Technologies to Explore

- **Spring Boot** — The dominant Java backend framework; everything you learned about interfaces, dependency injection, and REST APIs maps directly. Start with Spring Boot 3.x.
- **Kotlin** — JVM language designed as a "better Java." Reads like Java, interoperates fully with Java libraries, and all your Java knowledge transfers with a 2-week syntax overlay.
- **Gradle (deeper)** — If you used Maven in this guide, now learn Gradle's Kotlin DSL. It's faster and more expressive for complex build logic.

### Advanced Java Topics (Not Covered Here)

- **Project Loom (Structured Concurrency)** — Java 21 introduced structured concurrency APIs (`StructuredTaskScope`) that make concurrent code safer. Still in preview but the future of Java concurrency.
- **GraalVM Native Image** — Compile Java to a native binary with sub-millisecond startup time and lower memory use. Essential for CLI tools and serverless functions.
- **Annotation Processors (compile-time)** — Build your own compile-time code generators using the `javax.annotation.processing` API. This is how Lombok, MapStruct, and Dagger work.

### Community Resources

- **Inside Java (inside.java)** — The official Oracle blog for Java platform news, new feature explanations, and "Java Newscast" video series. Best way to stay current with language evolution.
- **r/java and r/learnjava (Reddit)** — Active communities. `r/java` for news and ecosystem discussion; `r/learnjava` for beginner questions without judgment.

---

## Section 8 — Resources

### Official Docs

- **Java 21 API Documentation (docs.oracle.com/en/java/javase/21/docs/api/)** — The canonical API reference. Learn to navigate it early — it's comprehensive and accurate.
- **dev.java** — Oracle's modern learning hub for Java: tutorials, guides for new language features. Better organized than the older oracle.com/java docs.

### Books

- **"Effective Java" — Joshua Bloch (3rd edition)** — The most important Java book ever written. Not for absolute beginners, but read it after your first month. Every item is a lesson from real Java library design.
- **"Core Java" (Volumes I & II) — Cay Horstmann** — The most thorough reference text. Volume I covers everything in this guide. Volume II covers advanced APIs. Use as a reference, not a cover-to-cover read.
- **"Java Concurrency in Practice" — Brian Goetz et al.** — The definitive concurrency book for Java. Dense, but if you do concurrent programming, read it. Nothing else comes close.

### Online Courses

- **"Java Programming Masterclass" (Udemy, Tim Buchalka)** — Comprehensive video course for beginners. Good pacing, covers Java 17+. Best for visual learners starting from scratch.
- **JetBrains Academy (Java track)** — Project-based learning with in-IDE exercises. Particularly good because feedback is instant. Pairs well with IntelliJ IDEA.

### Blogs / Sites

- **Baeldung (baeldung.com)** — The best Java tutorial site. Searchable, up-to-date, and covers everything from `String` basics to reactive streams. I use it as a quick reference weekly.
- **InfoQ Java (infoq.com/java)** — Architecture-level articles and conference talk summaries. Good for keeping up with where the ecosystem is going.

### YouTube / Video

- **"Inside Java Podcast / Newscast" (YouTube)** — Official Oracle channel covering new Java features, JEPs, and JVM internals. Subscribe for language evolution news.

### Community

- **r/learnjava (Reddit)** — Active, welcoming community for beginners. Post your code and get feedback.
- **StackOverflow [java] tag** — Not a community to participate in casually, but the tagged questions and answers are some of the best Java Q&A on the internet. Search before asking anywhere else.
