# Generics

## 1. Introduction

Generics let you **parameterize types**: you pass a type as an argument, the same way you pass a value to a method. With them you can write one class, interface or method that works with many types, and the compiler fills in the concrete type.

**Why use generics**
- **Errors are caught at compile time, not at runtime.** You state which types a class or method accepts, and the compiler rejects anything else.
- **No casts.** The compiler knows the element type, so `get()` already returns the right type.
- **Reusable code.** One `GenericStack<E>` works for Strings, Integers or any other type.

```java
// Before generics (JDK 1.4): compiles, fails at runtime
List rawList = new ArrayList();
rawList.add("hello");
Integer n = (Integer) rawList.get(0);   // ClassCastException

// With generics (JDK 1.5+): the error is caught by the compiler
List<String> names = new ArrayList<>();
names.add("hello");
names.add(42);                          // compile error: int cannot be converted to String
String s = names.get(0);                // no cast needed
```

**Type arguments must be reference types.** Use the wrapper class instead of a primitive. Autoboxing and unboxing do the conversion for you.

```java
// ArrayList<int> list = new ArrayList<>();   // compile error
ArrayList<Integer> list = new ArrayList<>();
list.add(40);                                 // 40 is boxed to Integer
int first = list.get(0);                      // unboxed back to int
```

See `Main.java`.

## 2. Generic Classes and Interfaces

Declare type parameters in angle brackets after the class or interface name. Inside the class, use them like any other type.

```java
public class GenericStack<E> {
    private ArrayList<E> list = new ArrayList<>();

    public void push(E o) { list.add(o); }
    public E pop()        { return list.remove(list.size() - 1); }
}

GenericStack<String> cities = new GenericStack<>();
cities.push("Nairobi");
// cities.push(100);                          // compile error
```

- A class can have **several type parameters**, e.g. `Pair<K, V>`. They can be different types or the same type.
- A type argument can itself be generic: `Pair<String, GenericStack<Integer>>`.
- The **constructor** has no type parameter in its declaration: write `public GenericStack()`, not `public GenericStack<E>()`.
- The **diamond** `<>` lets the compiler infer the type argument on the right-hand side: `new GenericStack<>()`.
- A generic **interface** works the same way, e.g. `Comparable<T>`. `Comparable<Date>` only compares against a `Date`, so `compareTo("red")` is a compile error.
- A class can extend or implement a generic type, and either fix the type (`class Name implements Comparable<Name>`) or pass its own parameter on (`class MyList<E> implements List<E>`).

See `GenericStack.java` and `Pair.java`.

## 3. Generic Methods

A method can declare its own type parameters, placed **before the return type**. This works in non-generic classes and in static methods.

```java
public static <E> void print(E[] list) {
    for (E item : list) {
        System.out.print(item + " ");
    }
}

print(new Integer[]{1, 2, 3});                    // E inferred as Integer
GenericMethodDemo.<String>print(new String[]{"a"}); // E given explicitly
```

The compiler usually infers the type, so the explicit form `ClassName.<Type>method()` is rarely needed.

**Bounded generic type:** a type parameter can be limited to a subtype of another type with `extends`. You can then call that type's methods on it.

```java
public static <E extends GeometricClass> boolean equalArea(E a, E b) {
    return a.getArea() == b.getArea();            // getArea() is allowed because E is a GeometricClass
}
```

- An unbounded `<E>` is the same as `<E extends Object>`.
- `extends` is used for both classes and interfaces, e.g. `<T extends Comparable<T>>`.

See `GenericMethodDemo.java`.

## 4. Raw Types and Backward Compatibility

A **raw type** is a generic class or interface used without a type argument, e.g. `ArrayList` instead of `ArrayList<String>`. It behaves as if the type argument were `Object`.

```java
ArrayList dates = new ArrayList();               // raw type
dates.add(new Date());                           // unchecked warning
dates.add("not a date");                         // also compiles: nothing restricts the type
Date d = (Date) dates.get(0);                    // get() returns Object, so a cast is needed
```

**Why raw types exist:** generics arrived in Java 5. Old code used plain `List`, and raw types let that code keep compiling and keep working with new generic code.

```java
// Written before Java 5
class OldLibrary {
    static void printAll(List items) { for (Object o : items) System.out.println(o); }
    static List getNames()           { List l = new ArrayList(); l.add("Dickens"); return l; }
}

List<String> cities = new ArrayList<>();
OldLibrary.printAll(cities);                     // OK, no warning
List<String> names = OldLibrary.getNames();      // OK, unchecked warning
```

The warning on the last line means the compiler cannot prove the list holds only Strings. You are responsible for that.

**Why raw types are unsafe**

1. The compiler cannot reject bad arguments, so the error moves to runtime.

```java
static Comparable max(Comparable a, Comparable b) { return a.compareTo(b) > 0 ? a : b; }
max("Welcome", 23);                              // compiles, ClassCastException at runtime

static <T extends Comparable<T>> T max(T a, T b) { return a.compareTo(b) > 0 ? a : b; }
max("Welcome", 23);                              // compile error
```

2. A raw reference can put the wrong type into a generic object (**heap pollution**). The crash then happens on a different line from the bug.

```java
List<String> strings = new ArrayList<>();
List alias = strings;                            // same list, raw reference
alias.add(42);                                   // the bug: an Integer goes in (warning only)
String s = strings.get(0);                       // the crash: ClassCastException
```

The compiler inserts a hidden `(String)` cast on `strings.get(0)`. Because of type erasure (section 6), nothing stopped the `Integer` from going in, so that cast fails.

**Notes**
- Raw `List` is not the same as `List<Object>`. A `List<String>` can be assigned to a raw `List`, but not to a `List<Object>`.
- Compile with `javac -Xlint:unchecked` to see every unchecked warning.
- Do not use raw types in new code.

## 5. Wildcard Generic Types

Generic types are **invariant**: `Integer` is a subtype of `Number`, but `List<Integer>` is **not** a subtype of `List<Number>`.

```java
static double sum(List<Number> list) { ... }
sum(List.of(1, 2, 3));                           // compile error: List<Integer> is not a List<Number>
```

This is for safety: if it were allowed, you could add a `Double` to a list of Integers through the `List<Number>` reference.

A **wildcard** (`?`) lets a parameter accept a range of generic types.

| Form | Accepts | Read as | Can add |
|---|---|---|---|
| `?` (unbounded) | any type | `Object` | nothing (only `null`) |
| `? extends T` (upper bound) | `T` or a subtype | `T` | nothing (only `null`) |
| `? super T` (lower bound) | `T` or a supertype | `Object` | `T` and its subtypes |

"Read" means a method that returns the element (`get`, `pop`, `peek`). "Add" means a method that takes one (`add`, `push`, `set`). The compiler only allows a call that is safe whatever the real type turns out to be.

**`<?>`: any type.** Use it when the code doesn't depend on the element type (only `Object` methods, `size()`, `isEmpty()`, `clear()`).

```java
static void printAll(List<?> list) {
    for (Object item : list) System.out.print(item + " ");
    // list.add("x");                            // compile error: real type unknown
}
```

**`<? extends T>`: a producer.** You read `T` values out of it. You cannot add, because it might be a `List<Double>` when you add an `Integer`.

```java
static double sum(List<? extends Number> list) {
    double total = 0;
    for (Number n : list) total += n.doubleValue();
    return total;
}
sum(List.of(1, 2, 3));                           // OK
sum(List.of(1.5, 2.5));                          // OK
```

**`<? super T>`: a consumer.** You write `T` values into it. Reading only gives `Object`, because it might be a `List<Object>`.

```java
static void addNumbers(List<? super Integer> list) {
    for (int i = 1; i <= 3; i++) list.add(i);
}
addNumbers(new ArrayList<Integer>());            // OK
addNumbers(new ArrayList<Number>());             // OK
addNumbers(new ArrayList<Object>());             // OK
// addNumbers(new ArrayList<Double>());          // compile error
```

**Choosing one: PECS (Producer `extends`, Consumer `super`)**
- You only read from it: `? extends T`.
- You only write into it: `? super T`.
- The type doesn't matter: `?`.
- You read and write: plain `T`, no wildcard.

```java
// JDK: reads from src, writes into dest
public static <T> void copy(List<? super T> dest, List<? extends T> src)
```

This lets you copy a `List<Integer>` into a `List<Number>` or a `List<Object>`.

## 6. Erasure and Restrictions on Generics

**Type erasure:** generic type information is used only by the compiler. After checking the code, the compiler removes it and inserts the casts that are needed. At runtime the type arguments no longer exist.

```java
// What you write
ArrayList<String> list = new ArrayList<>();
list.add("Oklahoma");
String state = list.get(0);

// What runs (after erasure)
ArrayList list = new ArrayList();
list.add("Oklahoma");
String state = (String) list.get(0);
```

- An unbounded type parameter is replaced by `Object`. A bounded one is replaced by its bound: `<E extends GeometricClass>` becomes `GeometricClass`.
- All instances of a generic class share **one runtime class**. `new ArrayList<String>()` and `new ArrayList<Integer>()` are both just `ArrayList`:

```java
ArrayList<String> a = new ArrayList<>();
ArrayList<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());   // true
```

Erasure is what lets generic code run on the same JVM as old, non-generic code. It also causes the following restrictions, because the type is not known at runtime.

**Restrictions**

| Not allowed | Why | Instead |
|---|---|---|
| `new E()` | The type of `E` is unknown at runtime | Pass in an object or a factory |
| `new E[10]` | Same reason | `(E[]) new Object[10]` (unchecked warning) or use an `ArrayList<E>` |
| `new ArrayList<String>[10]` | Arrays of parameterized types are unsafe | `List<List<String>>` |
| Using `E` in a static field, static method or static initializer | All instances share static members, whatever their type argument | Make the static method generic: `static <T> ...` |
| `obj instanceof List<String>` | `String` is erased at runtime | `obj instanceof List<?>` |
| `class MyException<T> extends Exception` | The JVM must check the exact type in `catch`, which erasure makes impossible | A non-generic exception class |
| `ArrayList<int>` | Type arguments must be reference types | `ArrayList<Integer>` |
