---
author: Antoine Rey
categories:
  - experience-report
date: "2013-01-19T18:14:11+00:00"
toc: true
thumbnail: /logo/logo-oracle.svg
summary: |-
  I recently came across a **bug** related to using a **version of the** **JDBC driver for Oracle**
  more recent than the version of the Oracle database being queried in SQL through JDBC.

  # The symptoms

  In our application, the date and time of the data read from the database are used to detect version conflicts, in a way similar to Hibernate versioning.
  In practice, this allows us to prevent data processed by a daily batch from overwriting fresher data coming from a third-party system.
  Among other things, this mechanism makes it possible to run a batch without interrupting the service of the associated web application.
  The bug I am about to describe came to light late. Under certain conditions, we noticed that the batch never caught up on some data.
  It was **as if the time was never taken into account** **in the Java code**.
tags:
  - bug
  - jdbc
  - oracle
title: 'Oracle: tell me, what time is it?'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/01/oracle-tell-me-what-time-it-is/

---
![Oracle logo:right](/logo/logo-oracle.svg)I recently came across a **bug** related to using a **version of the** **JDBC driver for Oracle**
more recent than the version of the Oracle database being queried in SQL through JDBC.

## The symptoms

In our application, the date and time of the data read from the database are used to detect version conflicts, in a way similar to Hibernate versioning.
In practice, this allows us to prevent data processed by a daily batch from overwriting fresher data coming from a third-party system.
Among other things, this mechanism makes it possible to run a batch without interrupting the service of the associated web application.
The bug I am about to describe came to light late. Under certain conditions, we noticed that the batch never caught up on some data.
It was **as if the time was never taken into account** **in the Java code**.

## Reading the DATE column

In the Oracle 9i database being queried, the date and time of the data are stored in a column of type DATE.
There was no doubt about a possible problem when inserting the data: Toad confirmed that the time was indeed there.
The hypothesis of a problem when reading the time was confirmed by debugging the batch,
and more specifically the Java code in charge of iterating over the `ResultSet` returned by a SQL query.
Here is the result of the various tests performed:

```java
String type = resultSet.getMetaData().getColumnTypeName(1);  // "DATE"
Object res = resultSet.getObject("lastupdate");      // 2013-01-18
res = resultSet.getDate("lastupdate");               // 2013-01-18
res = resultSet.getTimestamp("lastupdate");          // 2013-01-18 19:35:20.0
```

The SQL standard specifies that the DATE temporal type does not contain any time information. The `java.sql.Date` class reminds us of this.
The TIMESTAMP temporal type, embodied by the `java.sql.Timestamp` class, does make it possible to store date, time and nanoseconds.
By forcing the call to the `getTimestanp()` method, we get the expected result. The time stored in the database is indeed returned when the query is executed.
I would therefore have expected the JDBC metadata to be of type TIMESTAMP instead of DATE,
and the `getObject()` method used in the application code to handle `java.sql.Timestamp` objects.

## The JDBC driver at fault

On the Oracle website, the FAQ
"[What is going on with DATE and TIMESTAMP?](http://www.oracle.com/technetwork/database/enterprise-edition/jdbc-faq-090281.html#08_01)"
describes precisely the problem we encountered and gives several leads for solving it.
To sum up, until version 9.2 of Oracle, the database did not distinguish between the SQL temporal types DATE and TIMESTAMP.
The Oracle DATE type combined both dates and times. Up to that point, the Oracle JDBC driver mapped the DATE type to a `java.sql.Timestamp`.
The implementation of the SQL TIMESTAMP type arrived with version 9.2 of the Oracle database.
To comply with the SQL standard, Oracle recommended migrating DATE columns containing times to a column of type TIMESTAMP.
Logically, the 9.2 JDBC driver now mapped the DATE type to a `java.sql.Date` and the TIMESTAMP type to a `java.sql.Timestamp`.
This overlooked the databases older than version 9.2, or those that had not followed the recommendations because of technical difficulties or costs.
This change in the driver's behavior lasted until its version 10.2. Oracle backtracked with version 11.1 of its JDBC driver.
SQL DATE types were once again mapped to the `java.sql.Timestamp` class.
Our application code used version 10.2.0.3 of the Oracle driver. The Oracle database being queried, for its part, is a 9.2.0.8.0.
It could therefore theoretically use the TIMESTAMP type; but that is not the case.

### Possible fixes

Several solutions make it possible to work around this problem:

1. Migrate the schema to **use the TIMESTAMP type** instead of a DATE.
   In our context, since the database does not belong to us, this solution cannot be applied.
1. Use the `defineColumnType` method of the `OracleStatement` class to **redefine as `Timestamp`** the columns of type DATE.
   Because of the verbosity of the code and the coupling to the `OracleStatement` class of the Oracle driver, this solution was set aside.
   Moreover, as our tests are based on the H2 embedded database, this solution would force us to support both databases.
1. **Force the call to the `getTimestamp` method** of the `ResultSet` instead of a _getObject_.
   Probably the least risky solution. The impacts are identified and under control.
   On the code side, the generic code that makes massive use of the `getObject` method would have to be reworked
   to test, by means of the JDBC metadata, whether the column being read is of type DATE.
1. Use the Oracle 8 compatibility mode by setting the `oracle.jdbc.V8Compatible` property of the JDBC connection to true.
   As we did not have a good grasp of the side effects, and as this compatibility mode is no longer supported from version 11 of the Oracle driver onwards,
   this solution was ruled out.
1. Use **version 11 of the Oracle JDBC driver**, which fixes the problem. This is the solution that was chosen.
   Since a migration of the company's databases to Oracle 11 is planned in the medium term, this solution seems the most future-proof,
   all the more so as our tests did not detect any other changes brought about by this driver upgrade.

### JDBC driver version

Until this problem, I had never paid attention to the version of the JDBC driver for Oracle used at my client's.
Indeed, the choice is in the hands of the operations team, which takes care of installing and upgrading the drivers on the application servers.
The company's application foundation is naturally based on the same version. Moreover, Oracle drivers are unified.
This means that a driver can communicate with databases of lower, or even higher, versions:
"[Which JDBC drivers support which versions of Oracle Database?](http://www.oracle.com/technetwork/database/enterprise-edition/jdbc-faq-090281.html#02_02)"

## Conclusion

In conclusion, as I have shown you, upgrading a JDBC driver is not trivial, especially with Oracle.
Just like the upgrade of a framework, an impact analysis must be carried out based on
the [release notes](http://www.oracle.com/technetwork/database/features/jdbc/index-091264.html "Oracle JDBC Driver Downloads page").
Furthermore, our unit tests on an embedded database were not able to detect this problem.
The moral: even with maximum coverage, integration tests should never be ruled out.
One small consolation: the Java engineers at Oracle ran into the same bug.
The proof is that running a SQL query from the Oracle SQL Developer tool installed on my dev machine does not return the time part of dates.
