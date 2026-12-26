---
title: "JCStress: diving into the heart of Java concurrency"
date: "2026-04-26T22:18:00+02:00"
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2026/04/jcstress-diving-into-the-heart-of-java-concurrency/
author: Antoine Rey
categories:
  - conference
tags:
  - java
  - devoxx
  - jcstress
  - jmm
  - multithreading
usePageBundles: true
featureImage: speakers.jpeg
featureImageAlt: "Riad Maouchi and Christopher Etancelin presenting JCStress at Devoxx France 2026"
thumbnail: logo/logo-devoxx-france-2026.webp
toc: true
summary: |-
  Conference: [Devoxx France 2026](https://www.devoxx.fr/)<br>
  Date: April 24, 2026<br>
  Speakers: Riad Maouchi (Société Générale CIB) and Christopher Etancelin (Société Générale)<br>
  Format: Tools in action (30 min)<br>
  Materials: [jcstress-devoxx-demo GitHub repo](https://github.com/christopher-etancelin/jcstress-devoxx-demo) / [YouTube replay](https://www.youtube.com/watch?v=JzWex1hBZdE)

  In this Tools in action session, Riad and Christopher introduce us to a very handy tool
  to use on our multithreaded code.
  Maintained by [Aleksey Shipilëv](https://github.com/shipilev) (AWS),
  **Java Concurrency Stress** ([JCStress](https://github.com/openjdk/jcstress))
  is the **official OpenJDK framework** for
  **reproducing concurrency bugs** that other tools fail to detect.
  It puts Java code to the test by intensively exploring
  the different possible interleavings between threads.
  It can thus bring to light bugs that are invisible to classic JUnit unit tests:
  visibility, execution order or atomicity problems.

  ![Riad Maouchi and Christopher Etancelin presenting JCStress at Devoxx France 2026](/2026/04/jcstress-plonger-au-coeur-concurrence-java/speakers.jpeg)
---

Conference: [Devoxx France 2026](https://www.devoxx.fr/)<br>
Date: April 24, 2026<br>
Speakers: Riad Maouchi (Société Générale CIB) and Christopher Etancelin (Société Générale)<br>
Format: Tools in action (30 min)<br>
Materials: [jcstress-devoxx-demo GitHub repo](https://github.com/christopher-etancelin/jcstress-devoxx-demo) / [YouTube replay](https://www.youtube.com/watch?v=JzWex1hBZdE)

In this Tools in action session, Riad and Christopher introduce us to a very handy tool
to use on our multithreaded code.
Maintained by [Aleksey Shipilëv](https://github.com/shipilev) (AWS),
**Java Concurrency Stress** ([JCStress](https://github.com/openjdk/jcstress))
is the **official OpenJDK framework** for
**reproducing concurrency bugs** that other tools fail to detect.
It puts Java code to the test by intensively exploring
the different possible interleavings between threads.
It can thus bring to light bugs that are invisible to classic JUnit unit tests:
**visibility**, **execution order** or **atomicity** problems.

## The Java Memory Model

The speakers start with a few reminders about the **[Java Memory Model](https://en.wikipedia.org/wiki/Java_memory_model)** (JMM)
and bring up the classic problem of **memory visibility** in a multithreaded Java environment.
In a voting application, when two threads (hosted on 2 CPU cores, CPU Core 1 and CPU Core 2)
execute `votes++` simultaneously, each one reads the value from its own L1 cache (100x faster
than RAM), which means that they can both read `votes = 0` before either of them
has written to main memory.
The expected result after two increments is `2`, but we get `1`.
This is the **[lost update](https://www.baeldung.com/cs/concurrency-control-lost-update-problem)** phenomenon,
caused by the fact that shared memory (the JVM heap) is not immediately synchronized
with the CPU caches.
The JMM defines three mechanisms to address this problem:

1. `volatile`, which forces a flush to RAM on every write and guarantees visibility, but not the atomicity of `votes++`,
2. `synchronized`, which adds a lock and a memory barrier to guarantee both visibility and atomicity,
3. and `AtomicLong`, which relies on a hardware CAS instruction (`LOCK CMPXCHG` on x86)
   for lock-free atomicity.

The **JCStress** tool is recommended for experimentally reproducing and observing all these
**interleavings**, which are otherwise hard to trigger deterministically
during testing (unit tests, QA, load tests).

![Slide: memory visibility problem: non-atomic votes++ between two threads sharing the JVM heap](memoire-partagee.jpeg)

Another factor to be aware of is the **CPU cache hierarchy** and its direct impact on
concurrency in Java.
Each CPU core has its own registers and private level 1 and level 2 caches (L1 and L2).
This means that two threads running on cores 1 and 2 can have
**diverging copies** of the same variable in RAM, such as `votes`.
The L3 cache is shared between the cores of a given socket, which provides a first level of coherence,
but in the **multi-socket NUMA** architecture presented in this talk,
synchronization between the two L3 caches becomes even more expensive.
Main RAM is admittedly shared by all the cores, but the latency gap between a
register access and a RAM access (a factor of **100 to 300x**) explains why the CPU prefers to work on its
local caches, at the risk of reading stale values.
It is precisely this hardware architecture that justifies the existence of the Java Memory Model:
without explicit mechanisms such as `volatile`, `synchronized` or `AtomicLong`,
the JVM does not guarantee any visibility of memory writes between cores.
Moreover, the **latency between the different sockets** of a server is hard to reproduce
locally, on a developer's workstation.

![Slide: CPU cache hierarchy (L1/L2/L3/RAM) and its impact on Java concurrency in a multi-socket NUMA architecture](hierarchie-caches-cpu.jpeg)

## Happens-Before

As we have seen, the **Java Memory Model (JMM)** does not guarantee that a thread immediately sees
the writes made by another thread.
Each thread can work on its own local copy of the variables (CPU registers, L1/L2 cache).
This is where the **Happens-Before** relationship comes in, which every Java developer should know.

> **If an action A Happens-Before an action B**, then all the memory effects of A (writes)
> are **guaranteed to be visible** to B when B executes.

Without this relationship, thread B can read a stale value, or even never see the update,
because the compiler and the CPU are free to reorder instructions.

![Slide: the golden rule of the JMM: without volatile (indeterminate behavior) vs with volatile (Happens-Before guaranteed)](happens-before.jpeg)

- In the example on the **left, without volatile**, `flag = 1` in Thread A does not establish any
  Happens-Before relationship with the read in Thread B. Thread B can read `0` or `1`.
  The behavior of the JVM is indeterminate.
- In the example on the **right, with volatile**, every write to the `flag` variable is immediately
  flushed to RAM and every read does go back to RAM.
  The JMM then guarantees that A's write Happens-Before any subsequent read by B.
  Once `flag = 1` has been executed, Thread B **always reads `1`**.

## JCStress to the rescue

Writing multithreaded Java programs is hard. Debugging them is even harder.
In 2013, while working on the OpenJDK team at Oracle,
Aleksey Shipilëv created **JCStress**, a combinatorial testing framework dedicated to compliance
with the Java Memory Model.
The principle is as follows: a large array of single-use objects holding the test state is
traversed by **_actors_** running concurrently.
Their observations are recorded and then counted by the framework.
JCStress provides a set of annotations: `@JCStressTest`, `@State` and `@Actor`.
JCStress takes care of maximizing collisions between threads while remaining fast enough
for the results to be reliable.

Setting up JCStress with Maven or Gradle is simple.
Here is a Gradle example taken from [build.gradle.kts](https://github.com/christopher-etancelin/jcstress-devoxx-demo/blob/main/build.gradle.kts):
```kotlin
plugins {
    java
    application
    id("io.github.reyerizo.gradle.jcstress") version "0.9.0"
}

dependencies {
    // ...

    // JCStress (concurrency testing)
    jcstressImplementation("org.openjdk.jcstress:jcstress-core:0.16")
    jcstressAnnotationProcessor("org.openjdk.jcstress:jcstress-core:0.16")

    // Unit testing (JUnit Jupiter)
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.2")

    // Ensure JUnit Platform launcher and Jupiter engine are available at test runtime
    testRuntimeOnly("org.junit.jupiter:junit-jupiter-engine:5.10.2")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher:1.10.2")
}

jcstress {
    // Basic configuration for quick tests
    mode = "quick"
    forks = "1" // Number of JVM forks for each test
    iterations = "5" // Number of iterations per test
    jvmArgs = "-Xmx1g" // Max 1GB heap for test JVMs
    reportDir = layout.buildDirectory.dir("reports/jcstress").get().asFile.absolutePath
}
```

## JCStress verdicts

At the end of each run, JCStress classifies each combination of observations into one of its
three verdicts, declared with the `@Outcome` annotation:

- **`ACCEPTABLE`**: a valid result, expected in a correct concurrent execution.
- **`FORBIDDEN`**: a result that should never occur.
  A single occurrence is enough to confirm a bug, a JMM violation or a flaw in the concurrent code under test.
- **`ACCEPTABLE_INTERESTING`** (shown as `Interesting` in the reports): a valid but unusual result,
  whose appearance depends heavily on the hardware architecture.
  Its appearance reveals a subtle interleaving that deserves in-depth analysis.
  It may never be observed on x86 but appear regularly on ARM.

## Demo application

The [jcstress-devoxx-demo](https://github.com/christopher-etancelin/jcstress-devoxx-demo) application
used in the rest of this Tools in Action is based on Java 17, Gradle and [Javalin](https://javalin.io/).
As the following screenshot shows, it lets you vote for your favorite pizza:

![Web interface of the favorite pizza voting application, used as the JCStress demo](demo-vote-pizza.png)

Two implementations of the vote counter
([PizzaCounter](https://github.com/christopher-etancelin/jcstress-devoxx-demo/blob/main/src/main/java/com/example/demo/counter/core/PizzaCounter.java) interface)
are provided, one in memory
([AppCounter](https://github.com/christopher-etancelin/jcstress-devoxx-demo/blob/main/src/main/java/com/example/demo/counter/jmm/AppCounter.java))
and the other in a PostgreSQL database
([AppDbCounter](https://github.com/christopher-etancelin/jcstress-devoxx-demo/blob/main/src/main/java/com/example/demo/counter/distributed/AppDbCounter.java)).

A look at [AppCounter](https://github.com/christopher-etancelin/jcstress-devoxx-demo/blob/main/src/main/java/com/example/demo/counter/jmm/AppCounter.java):

```java
public final class AppCounter implements PizzaCounter {

    private final HashMap<String, Integer> votes = new HashMap<>();

    @Override
    public int vote(String pizza) {
        Integer v = votes.get(pizza);
        votes.put(pizza, v == null ? 1 : v + 1);
        return votes.get(pizza);
    }

    @Override
    public Map<String, Integer> getVotes() {
        return votes;
    }

    @Override
    public int getVotesFor(String pizza) {
        return votes.getOrDefault(pizza, 0);
    }

    @Override
    public void resetVotes() {
        votes.clear();
    }
}
```

As you will have noticed, this code is **not thread-safe**. We are going to use JCStress to check it.

## JCStress live demo

Creating a JCStress test relies on the annotations mentioned earlier.
A look at the `AppCounterStressTest` JCStress test class:

```java
@JCStressTest
@Description("AppCounter behavior")
@Outcome(id = "1, 2", expect = Expect.ACCEPTABLE, desc = "Correct ordering")
@Outcome(id = "2, 1", expect = Expect.ACCEPTABLE, desc = "Correct ordering")
@Outcome(expect = Expect.FORBIDDEN, desc = "Data race (lost update or data corruption)")
@State
public class AppCounterStressTest {

    private final AppCounter counter = new AppCounter();

    @Actor
    public void actor1(II_Result r) {
        try {
            r.r1 = counter.vote("pizza1");
        } catch (NullPointerException e) {
            r.r1 = -1;
        }
    }

    @Actor
    public void actor2(II_Result r) {
        try {
            r.r2 = counter.vote("pizza1");
        } catch (NullPointerException e) {
            r.r2 = -1;
        }
    }
}
```

This JCStress test checks that the `vote()` method of `AppCounter` is properly thread-safe
when two threads call it simultaneously on the same `"pizza1"` key.
The two actors increment the same counter in parallel and each records the returned value.
The results `(1,2)` and `(2,1)` are declared `ACCEPTABLE`:
they correspond to the two valid sequential execution orders,
in which each thread does get a distinct, successive value.
Any other result, in particular `(1,1)` where both threads would have obtained the same value,
is `FORBIDDEN`.

The JDK's `HashMap` class is not thread-safe.
Two threads modifying the same key simultaneously corrupt the internal state of the map.
The call to `votes.get(pizza)` can therefore return `null`,
hence the possible `NullPointerException` when unboxing from `Integer` to `int`.
We catch this exception in the test methods.

Gradle command line to run the test:

```shell
./gradlew jcstress --no-configuration-cache --tests "domain.AppCounterStressTest"
```

Here is the test report generated on my Mac:

```text
RUN RESULTS:
  Interesting tests: No matches.

  Failed tests: 1 matching test results.

...... [FAILED] com.example.demo.domain.AppCounterStressTest

  Results across all configurations:

  RESULT     SAMPLES     FREQ      EXPECT  DESCRIPTION
   -1, 1      13,716    0.04%   Forbidden  Data race (lost update or data corruption)
   1, -1      13,628    0.03%   Forbidden  Data race (lost update or data corruption)
    1, 1   5,197,433   13.33%   Forbidden  Data race (lost update or data corruption)
    1, 2  17,331,168   44.45%  Acceptable  Correct ordering
    2, 1  16,424,351   42.12%  Acceptable  Correct ordering
    2, 2       9,566    0.02%   Forbidden  Data race (lost update or data corruption)
BUILD FAILED in 5s
```

The majority of results are the 2 expected `Acceptable` ones: `(1,2)` at 44.45% and `(2,1)` at 42.12%.
The non-thread-safe code is easily detected by JCStress with 4 other combinations,
including the `(1,1)` tuple, which appears in 13.33% of cases.

A first fix is to use the `synchronized` keyword:

```java
@Override
public synchronized int vote(String pizza) {
    Integer v = votes.get(pizza);
    votes.put(pizza, v == null ? 1 : v + 1);
    return votes.get(pizza);
}
```

This temporary patch fixes the JCStress failure:

```text
RUN RESULTS:
  Interesting tests: No matches.

  Failed tests: No matches.

  Error tests: No matches.

  All remaining tests: 1 matching test results. Use -v to print them.

BUILD SUCCESSFUL in 5s
```

Let's try to fix the code more cleanly by using a `ConcurrentHashMap`:

```java
private final ConcurrentHashMap<String, Integer> votes = new ConcurrentHashMap<>();
```

On my development machine, I still get a 7.35% failure rate:

```text
RUN RESULTS:
  Interesting tests: No matches.

  Failed tests: 1 matching test results.

...... [FAILED] com.example.demo.domain.AppCounterStressTest

  Results across all configurations:

  RESULT     SAMPLES     FREQ      EXPECT  DESCRIPTION
    1, 1   1,893,855    7.35%   Forbidden  Data race (lost update or data corruption)
    1, 2  12,507,139   48.57%  Acceptable  Correct ordering
    2, 1  11,345,853   44.06%  Acceptable  Correct ordering
    2, 2       2,695    0.01%   Forbidden  Data race (lost update or data corruption)
```

Using `ConcurrentHashMap` fixed the `NullPointerException`s.
The complete fix, validated by JCStress, is to use the `merge` method:

```java
@Override
public int vote(String pizza) {
    return votes.merge(pizza, 1, Integer::sum);
}
```

The `merge()` method of `ConcurrentHashMap` is atomic: it inserts the key with a CAS if its bucket is empty,
otherwise it locks (`synchronized`) the first node of the bucket, thus guaranteeing the absence of data races.

The speakers gave a second demo with the SQL implementation of the vote counter.
With manual stress from the web UI against a PostgreSQL database, 40% of the votes are lost.
Unsurprisingly, JCStress sees many more instruction interleavings and detects a 99% error rate.

## Distributed systems

Before concluding their talk, Riad and Christopher compare what happens inside the JVM
with distributed systems in the cloud.
They take the example of an application with **two JVM instances** and a
**load balancer** in front.
Without a synchronization mechanism (distributed cache or database),
each instance stores an independent vote counter in RAM.
We can draw a parallel with two threads working on their CPU caches without Happens-Before.

The solutions are symmetrical: where the JVM uses `AtomicLong` or `synchronized`,
a distributed application can use a **Redis** counter with
[INCR](https://redis.io/docs/latest/commands/incr/) or **PostgreSQL** for atomicity.
For visibility, it can use **Redis pub/sub** or a **distributed cache**.
Finally, **Kafka** can guarantee message ordering, in a similar way to the JMM,
which guarantees the ordering of memory writes.

![Slide: the same concurrency bugs at cloud scale: parallel between JVM problems and their distributed solutions](systemes-distribues.jpeg)

## Takeaways

- JUnit does not detect race conditions
- JCStress tests as many real CPU interleavings as possible
- Its API is simple: `@Actor`, `@State` and `@Outcome`
- The distributed world: same problems, but different solutions
- JMM: understanding Happens-Before is vital. A golden rule to know.

By way of conclusion, they leave us to reflect on this quote from Kent Beck:

> Make it work, make it right, make it fast (in that order!)

The development methodology proposed by Kent Beck breaks down into 3 ordered steps, which can also be found in TDD:
1. **Make it work**: first, get the code working, make the tests pass and cover the happy path. No perfection at this stage.
   The vote counter implementation with `HashMap` is functional and passes the unit tests, but is buggy.
2. **Make it right**: then refactor the code to improve readability and design.
   **This is where we fix the race condition bugs detected by JCStress**.
   We fix the implementation with the `synchronized` keyword and then the `ConcurrentHashMap.merge()` method.
3. **Make it fast**: only then do we optimize performance. There is no point in optimizing incorrect or unreadable code.

This order is essential: you never optimize first, and you only "make it clean" once it works.
**JCStress** belongs to the **"make it right"** phase.

## References

### JCStress

- [GitHub repo of Christopher Etancelin's jcstress-devoxx-demo](https://github.com/christopher-etancelin/jcstress-devoxx-demo)
- [Official openjdk/jcstress GitHub repo](https://github.com/openjdk/jcstress)
- [JCStress Gradle plugin (reyerizo)](https://github.com/reyerizo/jcstress-gradle-plugin)
- [JCStress workshop by Aleksey Shipilëv (HydraConf, June 2021)](https://shipilev.net/talks/hydraconf-June2021-jcstress-workshop.pdf)

### Java Memory Model

- [Java Language Specification, chapter 17 - Threads and Locks (Java 21)](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)
- [Wikipedia page on the Java Memory Model](https://en.wikipedia.org/wiki/Java_memory_model)
