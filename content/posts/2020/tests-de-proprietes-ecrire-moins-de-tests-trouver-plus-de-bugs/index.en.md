---
author: Antoine Rey
categories:
  - conference
date: "2020-02-17T16:58:30+00:00"
toc: true
thumbnail: devfest_paris_2020.png
usePageBundles: true
summary: |-
  At the excellent [**DevFest Paris 2020**](https://devfest.gdgparis.com/) conference, held on February 14 at the Palais des Congrès in Issy-les-Moulineaux, I
  discovered a type of test I had never heard of: **property-based tests** ("tests de propriétés" in French).

  For 2 hours, **[Thomas Haessle](https://twitter.com/Oteku)** (CTO of Cutii) and **[Julien Debon](https://twitter.com/sir4ur0n)** (Tech Lead at Decathlon) had us work on a
  **Code lab** available in no fewer than 5 programming languages: JavaScript, Java, OCaml, Haskell and Rust. As you can guess, I took
  the Java lab.

  The few slides of their introduction are available on [Google Docs](https://docs.google.com/presentation/d/1bkdvm96-9tPe-ldCVjziDhccV3lzS_DDeFibCQ_cY54/edit#slide=id.g4f013f4ff4_0_20). The GitHub project of the **Troll of Fame lab**, which
  contains the 5 repos, can be found here: [**trollaklass**](https://github.com/trollaklass)

  With this short post, I wanted to highlight their work and share my enthusiasm. Feel free to follow this lab from home to get
  familiar with property-based tests. The [README.md](https://github.com/trollaklass/troll-of-fame-java/blob/master/README.md) contains the instructions for the 6 steps and explains the related
  concepts. As its name suggests, the [**solution**](https://github.com/trollaklass/troll-of-fame-java/tree/solution) **branch** contains all the solutions.
title: 'Property-based testing: write fewer tests, find more bugs'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2020/02/property-based-testing-write-fewer-tests-find-more-bugs/

---

[![DevFest Paris 2020 logo:left](devfest_paris_2020.png)](devfest_paris_2020.png) At the excellent
[**DevFest Paris 2020**](https://devfest.gdgparis.com/) conference, held on February 14 at the Palais des Congrès in Issy-les-Moulineaux,
I discovered a type of test I had never heard of: **property-based tests** ("tests de propriétés" in French).

For 2 hours, **[Thomas Haessle](https://twitter.com/Oteku)** (CTO of Cutii) and
**[Julien Debon](https://twitter.com/sir4ur0n)** (Tech Lead at Decathlon) had us work on a **Code lab**
available in no fewer than 5 programming languages: JavaScript, Java, OCaml, Haskell and Rust.
As you can guess, I took the Java lab.

The few slides of their introduction are available
on [Google Docs](https://docs.google.com/presentation/d/1bkdvm96-9tPe-ldCVjziDhccV3lzS_DDeFibCQ_cY54/edit#slide=id.g4f013f4ff4_0_20).
The GitHub project of the **Troll of Fame lab**, which contains the 5 repos, can be found here: [**trollaklass**](https://github.com/trollaklass)

With this short post, I wanted to highlight their work and share my enthusiasm.
Feel free to follow this lab from home to get familiar with property-based tests.
The [README.md](https://github.com/trollaklass/troll-of-fame-java/blob/master/README.md) contains the instructions for the 6 steps
and explains the related concepts. As its name suggests,
the [**solution**](https://github.com/trollaklass/troll-of-fame-java/tree/solution) **branch** contains all the solutions.

## The concept

**Property-based tests** come to us from **functional languages** such as Haskell.
Some of these languages even have no other type of test.

To help us understand the difference between our usual unit tests and property-based tests
(even though, from my point of view, property-based tests can be considered unit tests), Julien uses the example of New Year's Eve.

To test whether a calendar day is New Year's Eve, a unit test would include several test scenarios
with different dates: 31/12/2020, 31/01/2019, 30/11/2019... A property-based test would accept any date and check the day and the month.
Indeed, whatever the given date, New Year's Eve always falls on December 31, no matter the year.

[Another example](https://pholser.github.io/junit-quickcheck/site/0.9.1/usage/getting-started.html), borrowed from the JUnit Quickcheck website,
consists in testing an encryption / decryption algorithm that uses a symmetric key:
whatever the key and the text to encrypt, encrypting the text and then decrypting the encrypted text must return the initial text.

Property-based tests do not set the test data in advance. It is randomly generated.

Here is a summary of the differences:

| **Unit tests**                            | **Property-based tests**     |
|-------------------------------------------|------------------------------|
| Fixed data set                            | Random data set              |
| A single execution                        | Many executions              |
| Assertion rules (e.g. true, 42, "foo")    | Assertion rules or behavior  |

## The Troll of Fame lab

The goal of the lab is to add property-based tests to the Troll of Fame software, knowing that all the unit tests are green.
Some property-based tests will reveal implementation bugs that you will have to fix.

Start by cloning the Git repo [https://github.com/trollaklass/troll-of-fame-java](https://github.com/trollaklass/troll-of-fame-java),
then follow the instructions in the [README.md](https://github.com/trollaklass/troll-of-fame-java/blob/master/README.md).

The dependencies pulled in by the build.gradle.kts Gradle build reveal the technical stack:

- [JUnit](https://junit.org/junit5/) for the unit tests
- [AssertJ](https://joel-costigliola.github.io/assertj/) for the assertions
- [JUnit Quickcheck](https://github.com/pholser/junit-quickcheck) for the property-based tests
- [Lombok](https://projectlombok.org/) to reduce boilerplate code
- [Vavr](https://www.vavr.io/) to use immutable structures
- [Google Auto Service](https://github.com/google/auto/tree/master/service) to detect the parameter generators
  (annotated with @AutoService) and make them available to JUnit Quickcheck

The 2 classes [ElfGen](https://github.com/trollaklass/troll-of-fame-java/blob/master/src/test/java/ElfGen.java)
and [TrollGen](https://github.com/trollaklass/troll-of-fame-java/blob/master/src/test/java/TrollGen.java) will be used
by Quickcheck to generate **random data sets.**

By default, property-based tests annotated with @com.pholser.junit.quickcheck.Property are run with 100 different data sets.

When the test fails (here on purpose, by requiring a score of at least 1 instead of 0),
a random seed is generated so that the test case can be reproduced:

```default
TrollProp > invariance FAILED
    java.lang.AssertionError: Property named 'invariance' failed (
    Expecting:
     <0>
    to be greater than or equal to:
     <1> )
    With arguments: [Troll(name=abc, killList=HashMap())]
    Seeds for reproduction: [-8851778975433212269]
        Caused by:
        java.lang.AssertionError:
        Expecting:
         <0>
        to be greater than or equal to:
         <1>

```

When a Jenkins build breaks, you can retrieve the seed.
When doing TDD, you can set the seed so as to use the same data set at first.

## Conclusion

The various exercises of the lab let you implement different property-based tests: **invariance**, **inverse**,
**analogy**, **idempotence**, **metamorphism** and **injection**.

Using random data sets makes it possible to cover more test cases. **Mutation testing** becomes less relevant.
By Julien's own admission, unit tests are still necessary to test **edge cases** (e.g. division by zero).

Finally, using **immutable objects** (via Vavr) makes perfect sense with property-based tests, because you often compare
objects with each other, which requires not modifying the data set passed as a parameter.
