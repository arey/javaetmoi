---
title: "Value Types are not complex"
date: "2026-04-25T09:00:00+02:00"
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2026/04/value-types-are-not-complex/
author: Antoine Rey
categories:
  - conference
tags:
  - devoxx
  - java
  - valhalla
usePageBundles: true
featureImage: speakers.jpeg
featureImageAlt: "Clément de Tastes and Rémi Forax on the stage of the Maillot room at Devoxx France 2026"
thumbnail: logo/logo-devoxx-france-2026.webp
toc: true
summary: |-
    Conference: [Devoxx France 2026](https://www.devoxx.fr/)<br>
    Date: April 24, 2026<br>
    Speakers: Clément de Tastes (SCIAM) and Rémi Forax (Université Gustave Eiffel)<br>
    Format: conference talk (45 min)<br>
    Materials: [mandelbrot-valhalla GitHub repository](https://github.com/CodeSimcoe/mandelbrot-valhalla/tree/devoxxfr) / [YouTube replay](https://www.youtube.com/watch?v=4xGexqdLb3Q)

    This talk about the **future of Java** starts by immersing us in the world of **fractals**.
  
    [Romanesco broccoli](https://en.wikipedia.org/wiki/Romanesco_broccoli) is a fractal structure: its pattern repeats whatever the zoom level.
    Clément developed the JavaFX application [MandelbrotFx](https://github.com/CodeSimcoe/MandelbrotFx), which displays fractals, the best known of which is most certainly
    the [Mandelbrot fractal](https://en.wikipedia.org/wiki/Mandelbrot_set).

    The Java implementation of the algorithm, taken from [MandelbrotFractal.java](https://github.com/CodeSimcoe/MandelbrotFx/blob/main/src/main/java/com/codesimcoe/mandelbrotfx/fractal/MandelbrotFractal.java),
    uses the **primitive types** `double` and `int`.
    While efficient, this implementation is relatively hard to understand.
    To make it more maintainable, we can use **`record`** types by defining the [Complex](https://github.com/CodeSimcoe/mandelbrot-valhalla/blob/devoxxfr/src/main/java/com/codesimcoe/mandelbrotfx/Complex.java) type.
    This code is cleaner, but ten times more resource-hungry than with primitives. Beautiful, but expensive.
    This is where **Value Types** come to our rescue.

    ![Clément de Tastes and Rémi Forax on the stage of the Maillot room at Devoxx France 2026](/2026/04/les-value-types-ne-sont-pas-complexes/speakers.jpeg)
---

Conference: [Devoxx France 2026](https://www.devoxx.fr/)<br>
Date: April 24, 2026<br>
Speakers: Clément de Tastes (SCIAM) and Rémi Forax (Université Gustave Eiffel)<br>
Format: conference talk (45 min)<br>
Materials: [mandelbrot-valhalla](https://github.com/CodeSimcoe/mandelbrot-valhalla/tree/devoxxfr) GitHub repository
/ [YouTube replay](https://www.youtube.com/watch?v=4xGexqdLb3Q)

This talk about the **future of Java** starts by immersing us in the world of **fractals**.

## Fractals

[Romanesco broccoli](https://en.wikipedia.org/wiki/Romanesco_broccoli) is a fractal structure:
its pattern repeats whatever the zoom level.
![Romanesco broccoli, an example of a fractal structure in nature:left](chou-romanesco.png)
Clément developed the JavaFX application [MandelbrotFx](https://github.com/CodeSimcoe/MandelbrotFx),
which displays fractals, the best known of which is most certainly
the [Mandelbrot fractal](https://en.wikipedia.org/wiki/Mandelbrot_set),
defined by the following mathematical sequence:
![Mathematical formula of the Mandelbrot sequence](formule-mandelbrot.png)

Here is a screenshot of the Mandelbrot fractal in MandelbrotFx:
![Mandelbrot fractal displayed in the JavaFX application MandelbrotFx](mandelbrot-fx.png)

Java implementation taken from
[MandelbrotFractal.java](https://github.com/CodeSimcoe/MandelbrotFx/blob/main/src/main/java/com/codesimcoe/mandelbrotfx/fractal/MandelbrotFractal.java),
using the **primitive types** `double` and `int`:

```java

@Override
public int computeEscape(double re0, double im0, int max) {

    double re = 0;
    double im = 0;

    // Squared values
    double re2 = 0;
    double im2 = 0;
    double modulus2 = 0;

    // Iteration
    int i = 0;

    while (modulus2 <= 4 && i < max) {
        im = 2 * re * im + im0;
        re = re2 - im2 + re0;
        re2 = re * re;
        im2 = im * im;
        modulus2 = re2 + im2;
        i++;
    }

    return i;
}
```

While efficient, this implementation is relatively hard to understand.
To make it more maintainable, we can use **`record`** types by defining the
[Complex](https://github.com/CodeSimcoe/mandelbrot-valhalla/blob/devoxxfr/src/main/java/com/codesimcoe/mandelbrotfx/Complex.java) type:

```java
public record Complex(double re, double im) {
    public static final Complex ZERO = new Complex(0, 0);

    public double magnitudeSquared() {
        return this.re * this.re + this.im * this.im;
    }

    public Complex square() {
        return new Complex(this.re * this.re - this.im * this.im, 2 * this.re * this.im);
    }


    public Complex add(Complex other) {
        return new Complex(this.re + other.re, this.im + other.im);
    }
}
```

```java
@Override
public int computeEscape(double re0, double im0, int max) {
    Complex c = new Complex(re0, im0);
    Complex z = Complex.ZERO;
    int i = 0;

    while (z.magnitudeSquared() < 4 && i < max) {
        z = z.square().add(c);
        i++;
    }

    return i;
}
```

This implementation is cleaner, but ten times more resource-hungry than with primitives. Beautiful, but expensive.
This is where the subject of the talk comes in: **Value Types**.

## Value Types API

Disclaimer from Rémi: as of April 24, 2026, the Value Types API may still change, since it has not been released yet.

OpenJDK's **[Project Valhalla](https://openjdk.org/projects/valhalla/)** started in 2014, just after the release of Java 8.

Its goal: no longer having to choose between **readable code** and **performance**, and getting rid of the cost of classes.
To date, in April 2026, this refactoring is still in progress.

A quote from Java Language Architect [Brian Goetz at Devoxx Belgium 2024](https://inside.java/2024/12/16/devoxxbelgium-valhalla/):
> Java's epic refactor

The designers of Java do not want to break existing code, to avoid what happened with Python.
Their goal is to enrich the Java language with value objects.

A second quote from Brian Goetz:
> Code like a class, works like an int

Value objects promise the best of both worlds:

- **Combine** the **abstraction of OOP** with the **performance of primitive types**.
- **Bridge the gap** between **primitive types** and **objects**.

Project Valhalla is being delivered through **[JEP 401: Value Classes and Objects (Preview)](https://openjdk.org/jeps/401)**.
As of April 25, 2026, the JEP has the **Submitted** status and is not yet officially integrated into OpenJDK.

Before looking into value classes, here is a reminder about the two memory areas that coexist in Java:

**Stack**:

- Used to execute methods
- Each method call pushes a new frame onto the stack
- Stores local variables

**Heap**:

- Used to store objects (class instances)
- Each `new` allocates memory for the object and its header
- Stores the fields (the object size is rounded up to a multiple of 8 bytes)

**Primitive types** are stored directly on the stack.

The goal of the Java language architects is to reconcile classes and primitive types
by temporarily introducing a 3rd kind of type: **value objects**.
Value objects are a mix between classes and primitive types:

| Classes | Value Classes | Primitives |
|---|---|:---|
| Identity | **No identity** | **No identity** |
| Fields, methods, can implement interfaces<br>Encapsulation | Fields, methods, can implement interfaces<br>Encapsulation | |
| | **Flattened on the stack**<br>Can be flattened on the heap | **Flattened on the stack** and the heap |
| Nullable instances | Instances can be nullable | |
| Integrity | May not have integrity | May not have integrity ([long/double on 32-bit CPUs](https://docs.oracle.com/javase/specs/jls/se8/html/jls-17.html)) |

In Java, primitive types are flattened on the stack and the heap: values are used directly,
never pointers (unlike Python, where primitive types are handled through pointers).

With Value Classes, on the stack, values are handled directly,
whereas at the Java language level they remain references, which are no longer pointers.

Stored on the heap, Java classes have integrity.
You cannot see half of a value, unlike with 64-bit primitive types.
For performance reasons, Value Classes might not guarantee integrity.

Rémi Forax mentions that in the very long term, perhaps in 10 years, removing primitive types from the Java language could be considered.

Value Classes come with the **new `value` keyword**.  
This keyword lets you define a **`value class`** or a **`value record`**. You then give up identity.

## Benchmark

To test Value Classes, Clément and Rémi created the fork
[**mandelbrot-valhalla**](https://github.com/CodeSimcoe/mandelbrot-valhalla),
built around the [bworld](https://github.com/openjdk/valhalla/tree/bworld) branch
of [OpenJDK's Project Valhalla](https://github.com/openjdk/valhalla), based on **Java 27**.

In the code, the only change is replacing `record` with `value record`.  
The JMH microbenchmark
[PrimitiveRecordValueBenchmark](https://github.com/CodeSimcoe/mandelbrot-valhalla/blob/devoxxfr/src/main/java/com/codesimcoe/mandelbrotfx/benchmark/PrimitiveRecordValueBenchmark.java)
shows that the implementation with `value record` comes very close to the execution time of primitives.
![Results of the JMH microbenchmark comparing primitive, record and value record](benchmark.jpeg)

The Java Flight Recorder (JFR) recording
[va-record.jfr](https://github.com/CodeSimcoe/mandelbrot-valhalla/blob/devoxxfr/va-record.jfr),
read with the [JDK Mission Control](https://www.oracle.com/java/technologies/jdk-mission-control.html) tool,
provides more details:

- Benchmark with **primitives**: nothing special
- Benchmark with **records**: allocation of **107 GB of instances** of the `Complex` record + heavy use of the Garbage
  Collector
- Benchmark with **value records**: we get close to primitive types.
  Only **11 MB of allocations** of `ValueComplex` objects. The VM performs optimizations.
  The first memory allocations are made by the Java interpreter.
  When the two JITs kick in, the JVM optimizes the allocations by injecting assembly code.
  The JVM's scalarization process places the field values in registers
  (the fields of value records cannot be modified).

![Memory allocation analysis in JDK Mission Control for the value record implementation](jdk-mission-control.png)

Rémi points out that value objects are not just about optimization and better performance.
They have other areas of application and will affect, for example, how we write **Builders**, which are usually mutable.
Changes are to be expected in the way we write Java code:
we will now be able to have plenty of small immutable objects.

To illustrate the specifics of value objects, particularly regarding their identity,
Rémi and Clément prepared the demo class
[03_Properties.java](https://github.com/CodeSimcoe/mandelbrot-valhalla/blob/devoxxfr/src/main/java/demo/_03_Properties.java):

```java
value record

ValueComplex(double re, double im) {
}

// JEP 512 : Compact Source Files and Instance Main Methods
void main() {
    IO.println("JDK version : " + Runtime.version());

    var c1 = new ValueComplex(2, -1);
    var c2 = new ValueComplex(2, -1);
    IO.println(c1);

    IO.println("isValue : " + c1.getClass().isValue());
    IO.println("isIdentity : " + c1.getClass().isIdentity());

    // true because the values are what gets compared.
    // The comparison is recursive for fields that are themselves value objects.
    // However, a field of type String is still compared by identity with ==
    IO.println("c1 == c2 : " + (c1 == c2));

    IO.println("==============");

    // identityHashCode method: default hash,
    // whether or not the dev overrides hashCode()
    IO.println(System.identityHashCode(c1));
    IO.println(System.identityHashCode(c2));

    IO.println("==============");

    IO.println(System.identityHashCode(new Object()));
    IO.println(System.identityHashCode(new Object()));

    // Does not compile because the compiler expects an identity
    synchronized (c1) {
    }

    Object o1 = c1;
    // Throws an IdentityException at runtime
    synchronized (o1) {
    }
}
```

## Strict initialization in the constructor

Available since **Java 25**, **[JEP 513: Flexible Constructor Bodies](https://openjdk.org/jeps/513)**
now makes it possible to initialize fields in a constructor before the call to `this` or `super`.  
Value classes build on this work.
When the constructor of a value class contains no explicit constructor call,
an implicit call is made at the end of the constructor body, not at the beginning.
A constructor now has a **prologue** (the section before the call to `this` or `super`)
and an **epilogue** (the section after the call to `this` or `super`).

The `SafeComplex` class from the demo
[04_StrictInit.java](https://github.com/CodeSimcoe/mandelbrot-valhalla/blob/80cbde9789c0af60a2a6594cba2534e5be4e79ae/src/main/java/demo/_04_StrictInit.java)
illustrates the changes to make in the constructor when turning a `class` into a `value class`:

```java
/* value */ class SafeComplex {

    private final double re;
    private final double im;

    // JEP 513 : Flexible Constructor Bodies
    public SafeComplex(double re, double im) {

        // Prologue
        // Can initialize field or perform checks
//      this.re = re;
//      this.im = im;

        // Cannot reference 'this' before superclass constructor is called
//      this.prettyPrint();

        super();

        // Validation
        if (Double.isNaN(re)) {
            throw new IllegalArgumentException("re is NaN");
        }
        if (Double.isNaN(im)) {
            throw new IllegalArgumentException("im is NaN");
        }

        // Epilogue
        // "this" becomes available

        // strict field re is not initialized before the supertype constructor has been called
        this.re = re;
        this.im = im;

        this.prettyPrint();
    }

    void prettyPrint() {
        IO.println("re = " + this.re + ", im = " + this.im);
    }
}
```

When the `SafeComplex` class is turned into a `value class`,
the initialization of its `re` and `im` properties must be moved up into the prologue,
before the call to `super();`.

To be ready for value types, Rémi Forax makes students write their constructors this way.
Judicaël, sitting next to me, nods in agreement.

## Changes in the JDK

Rémi goes on to remind us that there is a notion of
[Value-based classes](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/doc-files/ValueBased.html)
in the JDK.
Value-based classes (such as `java.lang.Integer`, `java.util.Optional` or `java.time.LocalDate`)
are defined by their immutable internal data,
and their methods (`equals`, `hashCode`, `toString`) rely solely on these values, not on object identity.
Two equal instances must be considered interchangeable, with no impact on the program's behavior,
and you should not try to tell them apart by their reference or other identity-related mechanisms.
Finally, these classes are designed to avoid the use of synchronization (`synchronized`) and unique identity,
and their identity-related behavior could change in the future.

In the long term, a specific subset of the JDK's Value-based classes, annotated with `@jdk.internal.ValueBased`, could be migrated to `value class`.
JEP 401 notably mentions some `java.lang` wrappers, `Optional` and a specific list of `java.time` types.

Auto-boxing should then have much less overhead in some cases, but not all:
type erasure in generics or code that has not been recompiled could still limit the optimizations.  
For the wrappers that are actually migrated, the `==` operator will then reflect
the expected equality far more often; the different representations of [Not-a-Number (NaN)](https://www.baeldung.com/java-not-a-number)
remain a special case.

Since Java 16, following [JEP 390: Warnings for Value-Based Classes](https://openjdk.org/jeps/390),
the compiler generates a warning when `synchronized` is used on a Wrapper type.

These changes in the JDK may benefit legacy code, and binary compatibility remains an important goal.
Our old Java libraries will thus be automatically optimized when Valhalla is released.
However, to benefit fully from the optimizations, existing code may need to be recompiled:
the `LoadableDescriptors` metadata in class files helps the JVM apply flattening
and scalarization more easily when Value Classes appear in signatures.

## Arrays

Before wrapping up, the speakers come back to how memory is managed for arrays of objects.
Each object referenced in an array has a header, the object's data
and possibly some alignment bytes (padding).  
In the diagram below, the array of 4 `Orbit` objects, each containing 2 `float`s, has a memory overhead on the heap:

![Memory diagram of an array of Orbit objects on the heap with headers and padding](gestion-memoire.jpeg)

On top of this memory overhead, reading the array is slow at runtime,
because the CPU has to follow the pointers.
Unfortunately, the objects may be scattered across RAM.
This phenomenon is known as **pointer chasing**.
Thanks to Java's JIT, the slowdown is less costly than in C.

Once `class Orbit` is converted into `value class Orbit`,
the JVM will be able to take advantage of the flattening mechanism, which compacts the memory space.
Without identity, the header of each object disappears.
![Memory flattening of an array of value class Orbit without object headers](aplatissement-tableaux.jpeg)

Java allows `null` in an array of references, including an array of value objects.
This complicates flattening: a null element has to be distinguished from a non-null one.

In practice, it is not just "1 extra bit". The memory representation must also respect the word size,
the atomicity of reads and writes, and the platform's alignment constraints.
![Representation of the null bit in an array of value objects flattened in memory](aplatissement-tableaux-2.jpeg)

These constraints explain why some compact layouts remain tricky.
For example, a conceptual flattened `Character[]` array would probably require padding or another storage strategy.
Indeed, CPUs cannot read 24 bits.

![Memory alignment constraints for a Character array with extra padding](aplatissement-tableaux-3.jpeg)

To handle this topic properly, the draft JEPs [Null-Restricted and Nullable Types](https://openjdk.org/jeps/8303099)
and [Null-Restricted Value Class Types](https://openjdk.org/jeps/8316779) distinguish two levels:
1. The first introduces nullness markers in the type system,
with the expected "bang" syntax `!` for a null-restricted type,
    and `?` for an explicitly nullable type.
2. The second uses this information to allow more compact storage
    for some Value Class types, with additional notions such as "zero instances"
    and the "implicit constructor".

In the same vein as [JSpecify](https://jspecify.dev/), the exact syntax may still change, but the idea is indeed to be able to express that a value,
for example `Boolean! bool1`, cannot be `null`.

## Conclusion

There are 3 key takeaways about Value Types from this talk:

- Encapsulation (OOP) **and** the performance of Java primitives
- Not just a performance improvement
- Brings objects and primitive types closer together

Introducing Value Types has required several JEPs. Some have already been released, others will come over the course of
future Java releases.

Integrating the Value Types JEP 401 into OpenJDK is to date **the biggest refactoring** Rémi has ever seen.
**MrSimms**, a contributor to Project Valhalla, took on the exercise in
test PR [#30426](https://github.com/openjdk/jdk/pull/30426), closed and not intended for integration:
**206,994 lines of code added**, **40,537 lines deleted**, all across **2,665 files**.
![Statistics of pull request #30426 on OpenJDK: 206,994 lines added across 2,665 files](pr-30426.png)

## References

### OpenJDK specifications

- [JEP 401: Value Classes and Objects (Preview)](https://openjdk.org/jeps/401) - main specification of value classes and value objects
- [JEP 402: Enhanced Primitive Boxing (Preview)](https://openjdk.org/jeps/402) - improved boxing to value objects
- [JEP 390: Warnings for Value-Based Classes](https://openjdk.org/jeps/390) - compiler warnings for identity-based usages (Java 16)
- [JEP 513: Flexible Constructor Bodies](https://openjdk.org/jeps/513) - strict initialization in constructors before `super()` (Java 25)
- [JEP 512: Compact Source Files and Instance Main Methods](https://openjdk.org/jeps/512) - simplified entry point for Java programs
- [Draft JEP 8303099: Null-Restricted and Nullable Types](https://openjdk.org/jeps/8303099) - nullness markers in the type system
- [Draft JEP 8316779: Null-Restricted Value Class Types](https://openjdk.org/jeps/8316779) - compact storage of value classes without null

### OpenJDK documentation

- [Project Valhalla](https://openjdk.org/projects/valhalla/) - official page of the OpenJDK project
- [Value Classes and Objects - Project Valhalla page](https://openjdk.org/projects/valhalla/value-objects) -
  notes on performance, compatibility and links to the EA build
- [Value-based classes (JDK docs)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/doc-files/ValueBased.html) -
  definition of value-based classes in the JDK

### Source code

- [mandelbrot-valhalla (devoxxfr branch)](https://github.com/CodeSimcoe/mandelbrot-valhalla/tree/devoxxfr) -
  code of the demo presented at Devoxx France 2026
- [MandelbrotFx](https://github.com/CodeSimcoe/MandelbrotFx) - original JavaFX application by Clément de Tastes
- [OpenJDK Valhalla (bworld branch)](https://github.com/openjdk/valhalla/tree/bworld) - OpenJDK branch used for the benchmark (Java 27)
- [PR #30426 - test PR (closed) for JEP 401 in OpenJDK](https://github.com/openjdk/jdk/pull/30426) - 206,994 lines added across 2,665 files

### Other resources

- [Brian Goetz at Devoxx Belgium 2024 - Java's epic refactor](https://inside.java/2024/12/16/devoxxbelgium-valhalla/) -
  vision and motivations of Project Valhalla
- [Frederic Parain's talk at the JVM Language Summit 2025](https://www.youtube.com/watch?v=NF4CpL_EWFI) -
  details on the performance optimizations (flattening, scalarization)
- [JSpecify](https://jspecify.dev/) - specification of nullness annotations for Java, background for null-restricted types
