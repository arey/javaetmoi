---
author: Antoine Rey
categories:
  - test
date: "2013-09-06T16:46:25+00:00"
toc: true
thumbnail: test-database.jpg
usePageBundles: true
summary: |-
  While developing **integration tests**, I recently needed to load a database with datasets.
  To write my first test, I simply started by writing a SQL file.
  With one method call (`JdbcTestUtils::executeSqlScript`) or one line of XML declaration (`<jdbc:script location="" />`), Spring helped me load my data.<br>
  For anyone who has already been through the exercise, maintaining datasets is rather tedious, all the more so in SQL.
  So this solution was not sustainable.

  For about ten years, I have regularly used [DbUnit](http://www.dbunit.org/) to test the persistence layer of the Java applications I work on,
  whether it is developed with JDBC, Hibernate or even JPA.
  This open source library is also very handy for unit testing stored procedures that process data in batches.
  For my need, I could therefore have naturally turned to this proven tool, which I know well.

  But there it is: as I was starting to appreciate the benefits of the Java configuration offered by Spring and the **fluent APIs**
  of the FestAssert and ElasticSearch frameworks used on the application, I rather liked the idea of **writing datasets in Java**.
  And as it happens, some time ago, the arguments of the article [Why use DbSetup?](http://dbsetup.ninja-squad.com/approach.html)
  had not left me indifferent. So this was the opportunity to use this young library developed by
  [the French team at Ninja Squad](http://ninja-squad.fr/team) and which deserves to be better known: **[DbSetup](http://dbsetup.ninja-squad.com/)**.

  Since the [DbSetup user guide](http://dbsetup.ninja-squad.com/user-guide.html) is particularly well designed, the goal of this article is not to
  give you a mere translation of it, but to make you want to try it and to show you how I put it to work.
  My approach does differ somewhat from the one presented in the documentation, the fault of my old DbUnit user reflexes
  and of Spring's blessed **[rollback pattern](http://xunitpatterns.com/Transaction%20Rollback%20Teardown.html)**.<br>

  ![test-database](/2013/09/dbsetup-spring-test-vs-dbunit/test-database.jpg)
tags:
  - database
  - dbsetup
  - dbunit
  - spring-framework
  - test
title: DbSetup, an alternative to DbUnit
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/09/dbsetup-an-alternative-to-dbunit/

---
![test-database](test-database.jpg)

While developing **integration tests**, I recently needed to load a database with datasets.
To write my first test, I simply started by writing a SQL file.
With one method call (`JdbcTestUtils::executeSqlScript`) or one line of XML declaration (`<jdbc:script location="" />`), Spring helped me load my data.  
For anyone who has already been through the exercise, maintaining datasets is rather tedious, all the more so in SQL.
So this solution was not sustainable.

For about ten years, I have regularly used [DbUnit](http://www.dbunit.org/) to test the persistence layer of the Java applications I work on,
whether it is developed with JDBC, Hibernate or even JPA.
This open source library is also very handy for unit testing stored procedures that process data in batches.
For my need, I could therefore have naturally turned to this proven tool, which I know well.

But there it is: as I was starting to appreciate the benefits of the Java configuration offered by Spring and the **fluent APIs**
of the FestAssert and ElasticSearch frameworks used on the application, I rather liked the idea of **writing datasets in Java**.
And as it happens, some time ago, the arguments of the article [Why use DbSetup?](http://dbsetup.ninja-squad.com/approach.html)
had not left me indifferent. So this was the opportunity to use this young library developed by
[the French team at Ninja Squad](http://ninja-squad.fr/team) and which deserves to be better known: **[DbSetup](http://dbsetup.ninja-squad.com/)**.

Since the [DbSetup user guide](http://dbsetup.ninja-squad.com/user-guide.html) is particularly well designed, the goal of this article is not to
give you a mere translation of it, but to make you want to try it and to show you how I put it to work.
My approach does differ somewhat from the one presented in the documentation, the fault of my old DbUnit user reflexes
and of Spring's blessed **[rollback pattern](http://xunitpatterns.com/Transaction%20Rollback%20Teardown.html)**.

## Integrating DbSetup with Spring Test

As stated in the introduction, the Spring framework and DbSetup can work together, each with well-defined roles:

Spring:

- Starting the [H2](http://www.h2database.com/) embedded database
- Creating the application's database schema by running a SQL script containing DDL statements
- Managing the data source and the transactions
- Making assertions easier by running SQL queries through JdbcTemplate

DbSetup:

- Inserting the test data into the database tables

Note: _in the context of my project, each test method needs **its own dataset**.
The data inserted or modified by the previously tested method must therefore be purged.
By choice, this cleanup is not handled by the [DbSetupTracker](http://dbsetup.ninja-squad.com/apidoc/1.0/com/ninja_squad/dbsetup/DbSetupTracker.html) class
provided by DbSetup, but by the transactional support offered by
[Spring Test](http://static.springsource.org/spring/docs/3.2.x/spring-framework-reference/html/testing.html).
A database transaction is opened by Spring before the test method is called, then rolled back once the end of the method is reached.
The data, on the other hand, is inserted by DbSetup at the beginning of the test method.
Because it is sometimes useful to be able to look at the state of the database after a failed test, the
[`@Rollback(false)`](http://static.springsource.org/spring/docs/3.2.x/spring-framework-reference/html/testing.html#integration-testing-annotations) annotation
can be temporarily added to the offending method so that Spring commits the transaction._  
For Spring Test to be able to load the application context and initiate the transactional context, the following 3 annotations decorate the test class:

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration
@Transactional
public class TestSpringDbSetup { … }
```

The complete source code of the [`TestSpringDbSetup.java`](https://gist.github.com/arey/6460147) class can be viewed on GitHub.

The configuration of the Spring context is declared in Java, in a nested class of the test.
Note that this configuration class could be externalized so that it can be used by all the unit test classes.
It declares: a data source, a transaction manager, a `JdbcTemplate` instance that can be used by the assertions, and a DbSetup `Destination`.

```java
@Configuration
static class Config {

    @Bean
    public DataSource dataSource() {
        return new EmbeddedDatabaseBuilder()
                .setType(EmbeddedDatabaseType.H2)
                .addScript("schema.sql")
               .build();
    }

    @Bean
    public PlatformTransactionManager transactionManager() {
        return new DataSourceTransactionManager(dataSource());
    }

    @Bean
    public JdbcTemplate jdbcTemplate() {
        return new JdbcTemplate(dataSource());
    }

    @Bean Destination destination() {
        return new TransactionAwareDestination(dataSource(), transactionManager());
    }
}
```

The _Destination_ interface provided by DbSetup gives it access to a JDBC connection.
Out of the box, DbSetup comes with 2 implementations: one to get a connection from a `DataSource` and another to get it directly from the `DriverManager`.  
Our example uses the specific [`TransactionAwareDestination`](https://gist.github.com/arey/6453086) implementation, whose source code is available as a Gist.
Based on the
[`TransactionAwareDataSourceProxy`](http://static.springsource.org/spring/docs/3.2.4.RELEASE/javadoc-api/org/springframework/jdbc/datasource/TransactionAwareDataSourceProxy.html)
proxy provided by Spring, this destination allows DbSetup to use the transactional context managed by Spring to get and close a connection, commit or roll back.
The [`TransactionAwareDestination`](https://gist.github.com/arey/6453086) class brings an improvement reported in the Jira issue
[SPR-6441](https://jira.springsource.org/browse/SPR-6441).  
So that they can be used in the test methods, the `JdbcTemplate` and `Destination` beans are injected as properties of the `TestSpringDbSetup` class:

```java
@Autowired
private JdbcTemplate jdbcTemplate;

@Autowired
private Destination destination;
```

As simple as can be, the `schema.sql` script contains the creation of one table:

```sql
create table customer(id number primary key, name varchar not null);
```

The configuration of our test class is complete. Apart from a reference to the _Destination_ interface, the code does not make any use of DbSetup yet.
That is precisely the purpose of the next section.

## Using DbSetup

Through 2 test methods, we are going to see what **conveniences DbSetup offers** for writing datasets.
Be aware that the test scenarios proposed have no business value and only serve to illustrate this article.

Our **first test method** inserts into the database 4 customers whose first names share a common root or differ in case:

```java
@Test
public void indexCustomerWithSimilarName() throws SQLException {
    // Prepare
    Operation operation = insertInto("CUSTOMER")
            .withGeneratedValue("ID", ValueGenerators.sequence())
            .columns("NAME")
            .values("Antoine")
            .values("ANTOINE")
            .values("Antoinette")
            .values("Pierre-Antoine")
            .build();
    new DbSetup(destination, operation).launch();

    // Execute test
    // ...

    // Assertions
      assertEquals(4,  jdbcTemplate.queryForObject("select count(*) from customer",
            Integer.class);
    assertEquals(4, count);
}
```

Without even knowing the DbSetup API, the first thing you notice is that **the code is readable** and therefore remains maintainable by any Java developer.

Since the identifier of each customer does not matter in our test scenario, a **sequential value generator** is used through the
[`ValueGenerators`](http://dbsetup.ninja-squad.com/apidoc/1.0/com/ninja_squad/dbsetup/generator/ValueGenerators.html) utility class.
This possibility offered by DbSetup is much appreciated when non-`null` columns must be populated even though their values have no impact on the test.

Had it been longer, the list of names to insert could have been built with a **loop** iterating over a list of values. Thank you, Java.

Once the test method is finished, Spring Test rolls back the insertion of these 4 customers.

Our **second test method** uses 2 other features offered by DbSetup and which DbUnit lacks:

```java
private static final int CUSTOMER_1 = 1;
@Test
public void indexSingleCustomer() {
    Operation operation = insertInto("CUSTOMER")
            .columns("ID", "NAME")
            .values(CUSTOMER_1, "James")
            .build();
    new DbSetup(destination, operation).launch();

    int id = jdbcTemplate.queryForObject(
               "select id from customer where id=?", Integer.class, CUSTOMER_1);
    assertEquals(CUSTOMER_1, id) ;
}
```

Indeed, where DbUnit XML files are limited to simple character strings, DbSetup lets you **use typed values** to write datasets.
In the previous example, an `int` is used to set the value of the "ID" column. DbSetup natively supports many Java types.
The test framework takes care of binding the Java types to SQL types (`java.sql.Types`).
It nevertheless leaves open the possibility of extending this list by implementing the
[`BinderConfiguration`](http://dbsetup.ninja-squad.com/apidoc/1.0/com/ninja_squad/dbsetup/bind/BinderConfiguration.html) interface
and/or by creating your own [`Binder`](http://dbsetup.ninja-squad.com/apidoc/1.0/com/ninja_squad/dbsetup/bind/Binder.html).

Declaring your datasets in Java lets you **use constants**, here `CUSTOMER_1`.
The same constant can be reused for several datasets, used in the assertions or while running the test. The code becomes more readable as a result.
Constants are particularly interesting with foreign keys.  
These 2 examples only put into practice part of the DbSetup features. Default values, running SQL queries and chaining operations are others.

## Pros and cons

After using DbSetup for a few weeks, I am particularly satisfied with it. Here are the pros and cons I take away from it:

**Pros**

- A DbUnit-like tool boosted with contemporary best practices
- Can be integrated with Spring Test
- Quick to get started with
- Makes it possible to factor out datasets
- Quality of the documentation, the Javadoc and the source code
- Available on the Maven Central repository
- Lightweight, no third-party dependency
- Team open to improvements

**Cons**

- Features limited to loading
- No logs for debugging
- What about its long-term future?

For those interested in migrating from DbUnit to DbSetup, here are the features offered by DbUnit but not covered by DbSetup:

1. Loading datasets from the XML and CSV formats (to be qualified, since DbSetup offers an alternative in Java, which is its main appeal)
1. Creating an XSD from the database schema for strict validation of the datasets
1. Exporting data from a source database
1. Asserting the data present in the database after a test has run
1. Retrieving the dependency graph of the tables ([TablesDependencyHelper](http://dbunit.sourceforge.net/apidocs/org/dbunit/database/search/TablesDependencyHelper.html))

## Conclusion

Finding pleasure again in writing datasets was by no means a given. DbSetup wins this challenge hands down.
Is it the appeal of novelty? It is too early for me to say.  
If you would like to contribute to this open source project, its authors are particularly open to any suggestion.
The 2 tickets I opened on GitHub were dealt with within hours, and in a very professional manner.

To finish, I wonder whether it would be possible to extend DbUnit to give it the writing conveniences of DbSetup.
When will we see a _JavaDataSet_ implementation of the _[IDataSet](http://dbunit.sourceforge.net/apidocs/org/dbunit/dataset/IDataSet.html)_ interface?
