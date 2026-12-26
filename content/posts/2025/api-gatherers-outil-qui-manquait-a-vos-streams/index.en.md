---
author: Antoine Rey
categories:
  - conference
date: "2025-04-25T06:09:01+00:00"
toc: true
thumbnail: logo/logo-java-duke.png
featureImage: word-image-2551-1-edited.jpeg
usePageBundles: true
summary: |-
  Date: April 16, 2025<br>
  Conference: [Devoxx France 2025](https://www.devoxx.fr/)<br>
  Speaker: [José Paumard](https://www.linkedin.com/in/jos%C3%A9-paumard-2458ba5/) (Oracle)<br>
  Format: 45-minute talk<br>
  Materials: [slides on Speakerdeck](https://speakerdeck.com/josepaumard/lapi-gatherer-loutil-qui-manquait-a-vos-streams-4df175d2-6466-479e-bff1-369a2cad324a) / [YouTube replay](https://www.youtube.com/watch?v=__piR-N9pXA)

  **José Paumard**, **Java Developer Advocate** at Oracle, introduces the new
  [**Gatherers API**](https://docs.oracle.com/en/java/javase/24/core/stream-gatherers.html) which, since Java 24,
  plugs into the Java **Stream API** released 11 years ago with Java 8.

  José starts by pointing out that, just like the Collector API, the Gatherers API is independent of the Stream API.
  It was introduced into Java through [JEP 485 Stream Gatherers](https://openjdk.org/jeps/485), led by [Viktor Klang](https://viktorklang.com/).
  If you are curious, you can watch the [YouTube video](https://www.youtube.com/watch?v=v_5SKpfkI2U) of the Deep Dive
  that Viktor gave at the JavaOne conference held in March 2025.

  The article [The Gatherer API](https://dev.java/learn/api/streams/gatherers/) is another way to dig deeper into Gatherers.
  Note that the [dev.java](https://dev.java/) website now lets you run Java snippets (not directly in the browser, but on a Cloud server).

  All the classes and interfaces of the Gatherers API have been added to the **java.util.stream package**.

  ![The Gatherers API: the tool your Streams were missing](/2025/04/api-gatherers-outil-qui-manquait-a-vos-streams/word-image-2551-1-edited.jpeg)
tags:
  - devoxx
  - java
title: 'The Gatherers API: the tool your Streams were missing'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2025/04/gatherers-api-the-tool-your-streams-were-missing/

---
Date: April 16, 2025  
Conference: [Devoxx France 2025](https://www.devoxx.fr/)  
Speaker: [José Paumard](https://www.linkedin.com/in/jos%C3%A9-paumard-2458ba5/) (Oracle)  
Format: 45-minute talk  
Materials: [slides on Speakerdeck](https://speakerdeck.com/josepaumard/lapi-gatherer-loutil-qui-manquait-a-vos-streams-4df175d2-6466-479e-bff1-369a2cad324a) / [YouTube replay](https://www.youtube.com/watch?v=__piR-N9pXA)

**José Paumard**, **Java Developer Advocate** at Oracle, introduces the new
[**Gatherers API**](https://docs.oracle.com/en/java/javase/24/core/stream-gatherers.html) which, since Java 24,
plugs into the Java **Stream API** released 11 years ago with Java 8.

José starts by pointing out that, just like the Collector API, the Gatherers API is independent of the Stream API.
It was introduced into Java through [JEP 485 Stream Gatherers](https://openjdk.org/jeps/485), led by [Viktor Klang](https://viktorklang.com/).
If you are curious, you can watch the [YouTube video](https://www.youtube.com/watch?v=v_5SKpfkI2U) of the Deep Dive
that Viktor gave at the JavaOne conference held in March 2025.

The article [The Gatherer API](https://dev.java/learn/api/streams/gatherers/) is another way to dig deeper into Gatherers.
Note that the [dev.java](https://dev.java/) website now lets you run Java snippets (not directly in the browser, but on a Cloud server).

All the classes and interfaces of the Gatherers API have been added to the `java.util.stream` package.

## Intermediate and terminal operations of a Stream

As a reminder, a Stream connects to a data source (collections, file, random number generator, regex). A stream is made up of:

1. zero, one or more **intermediate operations** that return a Stream
1. one and only one **terminal operation** that returns a result and closes the Stream.

José likens the Stream API to a **Builder**: you describe a pipeline of operations, then you call the terminal operation to trigger its processing.

Examples of **terminal operations** provided by the Stream API:

- `reduce()`: reduction operation
- `findFirst()`: returns an Optional wrapping the first element of the Stream if there is one; does not consume all the elements of the Stream.
- `collect()`: takes a Collector as a parameter
- `toList()`: shortcut method available since Java 16

Collectors let you create your own reduction operations. Gatherers are the counterpart of Collectors for intermediate operations.
One notable difference is that a Collector cannot interrupt a Stream: it knows nothing about it.

The JDK offers many **intermediate operations** such as `map()`, `filter()`, `dropWhile()`, `limit()` or the more recently added `mapMulti()`.
The Gatherers API will let us create our own intermediate operations. This was not possible until now.
Among these intermediate operations, there are **stateless operations** such as filter() and **stateful operations** such as sorted(),
which must consume all the elements of the stream before producing anything for the downstream.

There was no way to create intermediate operations until Gatherers came along.

## What does the Gatherer API offer?

The generic Gatherer interface relies on 3 parameters:

```java
interface Gatherer<T, A, R> {
    Integrator<A, T, R> integrator();
}
```

- **T**: type of the consumed elements
- **A**: mutable type used internally by Gatherers
- **R**: type of the elements pushed to the downstream

José compares the `Gatherer` interface, with its main method `integrator()`, to a functional interface of type `Supplier`.

The Gatherer interface provides **3 nested functional interfaces**, which we will look at in turn: `Downstream`, `Greedy` and `Integrator`.  
Here is the `Integrator` interface, for example:

```java
@FunctionalInterface
interface Integrator<A, T, R> {
    boolean integrate(A state, T element, Downstream<? super R> downstream);
}
```

To use the Gatherer, the Stream interface of the Stream API has offered the gather method since Java 24:

```java
Stream<R> downStream = upstream.gather(gatherer);
```

The JDK also gains the `Gatherers` factory class (note the plural), used by the various implementations of the `of()` methods of the `Gatherer` interface.

## Publishing to the Downstream

A Downstream receives data processed by an intermediate operation. It is the output flow of a Gatherer.  
Here is an example of a Gatherer that pushes an element to the Downstream:

```java
Gatherer<T, ?, R> gatherer = Gatherer.of(
     (_, element, downStream) -> downStream.push(element) // returns a boolean
);
```

The **returned boolean** matters. The way it works is subtle: returning **false** **stops the processing of the following elements**.
From then on, nothing happens when you push elements to the downStream, which no longer accepts any. No exception is thrown. This can be surprising.

When an Integrator directly returns the value of `downstream.push(element)`, it never decides on its own to stop the processing:
it can then be declared **Greedy**. Example of such an Integrator, not yet declared Greedy:

```java
Gatherer<T, ?, R> gatherer = Gatherer.of(
    Integrator.of((_, element, downstream) -> downstream.push(element))
);
```

When an Integrator does not short-circuit, and therefore consumes every element it receives,
it is recommended to use the `Integrator.ofGreedy()` factory method to instantiate an `Integrator`.
Its execution is then optimized:

```java
Gatherer<T, ?, R> gatherer = Gatherer.of(
    Integrator.ofGreedy((_, element, downstream) -> downstream.push(element))
);
```

A `Downstream` has a **state** called **rejecting**.
The `isRejecting()` method of the Downstream interface gives access to it. This state has 3 properties:

1. It starts at `false`
1. It can only switch from `false` to `true` (it cannot reopen)
1. The state can only **switch** during a `push()` =\> a rule specific to the JDK APIs

José warns us: inside an `Integrator`, calling the `isRejecting()` method is pointless.
It is a false optimization that amounts to dead code.

```java
(_, element, downstream) -> {
    if (downstream.isRejecting()) { //
        return false;               // Useless condition
    }                               //
    return downstream.push(mapper.apply(element));
}
```

José goes on to explain the best practices to follow when publishing to the `Downstream`:

- Do not test `isRejecting()` on the `Downstream`
- Prefer the `allMatch()` method, which is more efficient than `takeWhile()`
- Close resources if necessary. When the `Stream` works on a file, you must close the file, so do not forget the try-with-resources

A bug-free example:

```java
(_, element, downstream) -> {
    try (Stream<R> elements = flatMapper.apply(element);) {
        return elements.allMatch(downstream::push);
    }
}
```

A `Downstream` is **not a thread-safe object**. You must therefore avoid causing side effects on external data.
Watch out for race conditions, especially in **parallel streams**.  
To this end, the `Gatherer.ofSequential()` method creates a sequential (non-parallelizable) Gatherer.

The **state** element is a mutable state that the Gatherer can use.
In addition to the `Integrator`, you must provide the Gatherer creation API with a **Supplier** in charge of initializing the state.

Example of a Gatherer that limits the number of elements and initializes a counter:

```java
class Counter { long count = 0L; }

var gatherer = Gatherer.ofSequential(
    Counter::new, // the initializer
    (state, element, downstream) -> {
        if (state.count++ < limit) {
            return downstream.push(element);
        } else {
            return false;
        }
});
```

Note that the `var` operator retains the type of anonymous classes.

To work on all of the Gatherer's data, you can store the elements in a collection, such as a `HashSet` in the following "Distinct Gatherer" example:

```java
var gatherer = Gatherer.ofSequential(
    () -> new Object() { Set<T> set = new HashSet<>(); },
    (state, element, downstream) -> {
        if (state.set.add(element)) {
            return downstream.push(element);
        } else {
            return true;
        }
});
```

To publish the final state of a Gatherer, you can add a 3rd lambda of type `BiConsumer` after the `Initializer` and the `Integrator`.
It acts as a **finisher** and can consume all the elements of the state:

```java
var gatherer = Gatherer.ofSequential(
    () -> new Object() { Set<T> set = new TreeSet<>(); },
    (state, element, downstream) -> { ... },
    (state, downstream) -> { // finisher
        state.set.stream().allMatch(downstream::push);
});
```

## Parallel Gatherers

Java developers can choose to build a Gatherer that does or does not support parallelism and parallel Streams.
Two factory methods are available for this purpose:

1. `Gatherer.of()`
1. `Gatherer.ofSequential()`

To support parallelism, the Gatherer API adopts the following principle: **one state object per thread**.
This avoids synchronized collections, which degrade performance.  
In each parallel Stream, there are therefore as many states as threads.
At the end of the intermediate operation, a **Combiner** is needed to combine all the states.  
![Diagram illustrating the Combiner of the Gatherer API for parallel Java Streams](word-image-2551-2.png)


This **Combiner** is a **4th parameter** to pass to the `of()` factory method:

```java
var gatherer = Gatherer.of(
    () -> new Object() { Set<T> set = new HashSet<>(); },
    (state, element, downstream) -> { // executed in
        state.set.add(element); // different threads
        return true;
    },
    (state1, state2) -> { // combiner
        state1.set.addAll(state2.set);
        return state1;
    },
    (state, downstream) -> { // finisher
        state.set.stream().allMatch(downstream::push);
    }
);
```

Sequential Gatherers cannot be called at the same time from different threads.
They have no Combiner. Even so, José explains that the Stream API is able to sequence the calls to a **Sequential Gatherer**.
This feature is new, so use it with caution. Test the performance.

![Illustration of the Sequential Gatherer in the Java Streams API](word-image-2551-3.png)

To go further, José invites us to check out the GitHub repo [SvenWoltmann/stream-gatherers](https://github.com/SvenWoltmann/stream-gatherers).
The JDK ships with new Gatherers such as `scan()`, `fold()` and `mapConcurrent()`.  
Third-party libraries such as [gatherers4j](https://github.com/tginsberg/gatherers4j) also offer their own gatherers:
`reverse()`, `repeat(n)`, `groupBy(fn)`...

To conclude, let's remember that **a Gatherer is built from 4 elements**. Not all of them are mandatory.
