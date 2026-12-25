---
author: Antoine Rey
categories:
  - conference
  - experience-report
  - spring
date: "2025-06-16T06:57:01+00:00"
toc: true
thumbnail: jooq-the-easiest-way-to-write-sql-in-java.png
usePageBundles: true
featureImageAlt: "jOOQ: The easiest way to write SQL in Java"
summary: |-
  At the Devoxx France 2025 conference, I attended a 2-hour hands-on lab called
  [Sortir des ORMs avec jOOQ](https://m.devoxx.com/events/devoxxfr2025/talks/20019/sortir-des-orms-avec-jooq) (Moving away from ORMs with jOOQ).
  Short for "**Java Object Oriented Querying**", **jOOQ** presents itself as an **alternative to JPA**
  that lets you **write SQL queries** in Java through a **fluent API**.
  Led by Sylvain Decout and Samuel Lefebvre, the workshop was about migrating a Spring Boot / JPA application to jOOQ
  with the help of the **Spring Boot starter** for jOOQ.
  If you are curious, the workshop repo is available on GitHub: [jooq-handson](https://github.com/sylvaindecout/jooq-handson).

  Building on this discovery, I took my own turn at the exercise and migrated the Spring Data JPA persistence layer
  of the Spring Petclinic demo application to jOOQ.
  A new fork was born: [**spring-petclinic-jooq**](https://github.com/spring-petclinic/spring-petclinic-jooq).
  Let's welcome it to the Spring Petclinic community.

  Using jOOQ is close to using JdbcTemplate. The developer controls the number of queries sent to the relational database.
  What sets them apart is the syntax: no SQL, but a **fluent** and **type-safe Java API** specific to jOOQ, which you will have to get to grips with.
  Rest assured, this API stays close to SQL. You will find the familiar keywords:
  **select**, **update**, **insertInto**, **where**, **from**, **join**, **on**, **as**...
  On top of these come keywords specific to jOOQ: **fetch**, **fetchInto**, **convertFrom**...
  The jOOQ [**documentation**](https://www.jooq.org/learn/) is very **thorough**.
  It teaches you how to write complex queries based on window functions or Common Table Expressions (CTE),
  and how to use advanced SQL features that few ORM frameworks support natively:
  [JSON functions](https://www.jooq.org/doc/latest/manual/sql-building/column-expressions/json-functions/),
  [PIVOT](https://blog.jooq.org/how-to-use-sql-pivot-to-compare-two-tables-in-your-database/),
  [MERGE](https://www.jooq.org/doc/latest/manual/sql-building/sql-statements/merge-statement/),
  [UNION](https://www.jooq.org/doc/latest/manual/sql-building/sql-statements/select-statement/set-operations/set-operation-union/)...

  This article explains the **steps** I followed to **migrate the Spring Data JPA implementation of the repositories to jOOQ**.
  It comes with before / after code examples.
tags:
  - devoxx
  - jooq
  - jpa
  - spring-data
  - sql
title: From Spring Data JPA to jOOQ
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2025/06/from-spring-data-jpa-to-jooq/

---
![:left](logo-jooq.png)

At the Devoxx France 2025 conference, I attended a 2-hour hands-on lab called
[Sortir des ORMs avec jOOQ](https://m.devoxx.com/events/devoxxfr2025/talks/20019/sortir-des-orms-avec-jooq) (Moving away from ORMs with jOOQ).
Short for "**Java Object Oriented Querying**", **jOOQ** presents itself as an **alternative to JPA**
that lets you **write SQL queries** in Java through a **fluent API**.
Led by Sylvain Decout and Samuel Lefebvre, the workshop was about migrating a Spring Boot / JPA application to jOOQ
with the help of the **Spring Boot starter** for jOOQ.
If you are curious, the workshop repo is available on GitHub: [jooq-handson](https://github.com/sylvaindecout/jooq-handson).

Building on this discovery, I took my own turn at the exercise and migrated the Spring Data JPA persistence layer
of the Spring Petclinic demo application to jOOQ.
A new fork was born: [**spring-petclinic-jooq**](https://github.com/spring-petclinic/spring-petclinic-jooq).
Let's welcome it to the Spring Petclinic community.

Using jOOQ is close to using JdbcTemplate. The developer controls the number of queries sent to the relational database.
What sets them apart is the syntax: no SQL, but a **fluent** and **type-safe Java API** specific to jOOQ, which you will have to get to grips with.
Rest assured, this API stays close to SQL. You will find the familiar keywords:
`select`, `update`, `insertInto`, `where`, `from`, `join`, `on`, `as`...
On top of these come keywords specific to jOOQ: `fetch`, `fetchInto`, `convertFrom`...
The jOOQ [**documentation**](https://www.jooq.org/learn/) is very **thorough**.
It teaches you how to write complex queries based on window functions or Common Table Expressions (CTE),
and how to use advanced SQL features that few ORM frameworks support natively:
[JSON functions](https://www.jooq.org/doc/latest/manual/sql-building/column-expressions/json-functions/),
[PIVOT](https://blog.jooq.org/how-to-use-sql-pivot-to-compare-two-tables-in-your-database/),
[MERGE](https://www.jooq.org/doc/latest/manual/sql-building/sql-statements/merge-statement/),
[UNION](https://www.jooq.org/doc/latest/manual/sql-building/sql-statements/select-statement/set-operations/set-operation-union/)...

This article explains the **steps** I followed to **migrate the Spring Data JPA implementation of the repositories to jOOQ**.
It comes with before / after code examples.

## Build configuration

[Spring Boot natively supports both the commercial and Open Source versions of jOOQ](https://docs.spring.io/spring-boot/reference/data/sql.html#data.sql.jooq).
In the `pom.xml` or the `build.gradle` file, start by declaring the Spring Boot starter for jOOQ, `spring-boot-starter-jooq`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jooq</artifactId>
</dependency>
```

The next step is to generate the Java classes from the database schema.
[jOOQ offers several options](https://www.jooq.org/doc/latest/manual/code-generation/codegen-configuration/):
from the **DDL script** that creates the schema, as in Petclinic, from **Liquibase** scripts,
or from the **metadata** of an existing database.  
You need to configure either the
[**jooq-codegen-maven**](https://www.jooq.org/doc/latest/manual/code-generation/codegen-execution/codegen-maven/)
or the [**jooq-codegen-gradle**](https://www.jooq.org/doc/latest/manual/code-generation/codegen-execution/codegen-gradle/) plugin.  
Here is an example taken from jOOQ Spring Petclinic:

```xml
<plugin>
  <groupId>org.jooq</groupId>
  <artifactId>jooq-codegen-maven</artifactId>
  <executions>
    <execution>
      <goals>
        <goal>generate</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <generator>
      <database>
        <name>org.jooq.meta.extensions.ddl.DDLDatabase</name>
        <properties>
          <property>
            <key>scripts</key>
            <value>src/main/resources/db/h2/schema.sql</value>
          </property>
          <property>
            <key>sort</key>
            <value>semantic</value>
          </property>
          <property>
            <key>unqualifiedSchema</key>
            <value>none</value>
          </property>
          <property>
            <key>defaultNameCase</key>
            <value>as_is</value>
          </property>
        </properties>
      </database>
    </generator>
  </configuration>
  <dependencies>
    <dependency>
      <groupId>org.jooq</groupId>
      <artifactId>jooq-meta-extensions</artifactId>
      <version>${jooq-meta-extensions.version}</version>
    </dependency>
  </dependencies>
</plugin>

```

The org.jooq.meta.extensions.ddl.`DDLDatabase` class, which comes from the
[jooq-meta-extensions](https://www.jooq.org/doc/latest/manual/code-generation/codegen-meta-sources/codegen-ddl/) extension,
allows the jooq-codegen-maven plugin to process the DDL script
src/main/resources/db/h2/[schema.sql](https://github.com/spring-petclinic/spring-petclinic-jooq/blob/v3.4.2/src/main/resources/db/h2/schema.sql),
the one used by default when the application starts with the default Spring profile.

In the org.jooq.generated.tables package, running the jOOQ plugin generates a `Vets` class that extends the `TableImpl<VetsRecord>` class
and models the table of the same name.
The `VetsRecord` class is also generated, in the records subpackage. It represents a row of the vets table.

We will see how they are used when we migrate the PetRepository class.

## Migrating the repositories

**One of jOOQ's strengths is that it can live side by side with JPA**.
You can therefore migrate an application's repositories as you go, and even choose to keep both solutions depending on your needs.
This ability came in handy during the migration work: the repositories were migrated one after the other.
The Petclinic application remained functional the whole time.

First notable change: the nature of the repositories. They go from an interface extending the **Spring Data JPA** `Repository` interface
to a **concrete class** annotated with `@Repository`, whose constructor accepts a `DSLContext` instance.

Before:

```java
public interface VetRepository extends Repository<Vet, Integer> {
```

After:

```java
@Repository
public class VetRepository {

    private final DSLContext dsl;

    public VetRepository(DSLContext dslContext) {
       this.dsl = dslContext;
    }
```

Let's continue by changing the implementation of a first simple SQL query that uses a SELECT.  
JPQL query used by Spring Data JPA:

```java
@Query("SELECT ptype FROM PetType ptype ORDER BY ptype.name")
List<PetType> findPetTypes();
```

Equivalent implementation with jOOQ:

```java
public List<PetType> findPetTypes() {
    return dsl
       .selectFrom(TYPES)
       .orderBy(TYPES.NAME)
       .fetchInto(PetType.class);
}
```

All the elements of the SQL query are there, but with an equivalent jOOQ Java syntax.
The SQL keyword "SELECT" is replaced by the `selectFrom()` method, and "ORDER BY" by the `orderBy()` method.
Note that we do not use strings to name the tables and columns, but the constants generated by the jOOQ plugin.
This way, if the schema changes (e.g. a renamed column), the Java code will no longer compile and will have to be adapted.
With this approach, syntax errors are no longer possible. This is where you really feel the safety that jOOQ's type-safety brings.  
Finally, the `fetchInto()` method maps the rows returned by the database to a list of PetType instances.

Where JPA and Hibernate made it easy to save our JPA entities, jOOQ requires significantly more work.
Indeed, the save() method of Spring Data JPA's CrudRepository interface was just waiting to be called.
The ORM magic worked thanks to the JPA annotations placed on the entities.
With jOOQ, you have to write the 2 corresponding SQL queries and manually bind the Owner properties to the columns.
Example of saving an Owner:

```java
public Integer saveOrUpdateDetails(Owner owner) {
    if (owner.isNew()) {
       return requireNonNull(
          dsl.insertInto(OWNERS)
             .set(mapOwnerToRecord(owner))
             .returningResult(OWNERS.ID)
             .fetchOne())
          .getValue(OWNERS.ID);
    } else {
       dsl.update(OWNERS)
          .set(mapOwnerToRecord(owner))
          .where(OWNERS.ID.eq(owner.getId()))
          .execute();
       return owner.getId();
    }
}

private Map<Field<?>, Object> mapOwnerToRecord(Owner owner) {
    return Map.of(OWNERS.FIRST_NAME, owner.getFirstName(), OWNERS.LAST_NAME, owner.getLastName(), OWNERS.ADDRESS,
       owner.getAddress(), OWNERS.CITY, owner.getCity(), OWNERS.TELEPHONE, owner.getTelephone());
}
```

Nothing complicated, just a bit more verbose.  
One of the main advantages of jOOQ is that you control the number of SQL queries sent to the database.
In this example, one single UPDATE query is sent when updating.  
With the Spring Data JPA implementation, when an Owner is updated,
[as explained in the article Skip Select Before Insert in Spring Data JPA](https://www.baeldung.com/spring-data-jpa-skip-select-insert),
Spring Data JPA calls the `merge()` method of the JPA entity manager which, if the entity is not in the cache,
loads the Owner by executing as many SELECT queries as necessary.

Another notable difference: jOOQ lets you decide which field or fields to update.
In our example, the Pets associated with their Owner will not be updated.
With JPA, we used **cascading** and the cascade attribute of annotations such as @OneToMany.

In the same vein, for SELECT queries, **joins** between tables must always be specified.
For example, loading a pet and its type requires a call to `join()`:

```java
@Transactional(readOnly = true)
public Optional<Pet> findByIdWithoutVisits(Integer petId) {
    return dsl.select()
       .from(PETS)
       .join(PETS.types_())
       .where(PETS.ID.eq(petId))
       .fetchOptional(PetRepository::toPet);
}
```

Note the use of an
[**explicit path join**](https://www.jooq.org/doc/latest/manual/sql-building/sql-statements/select-statement/from-clause/explicit-path-join/)
based on the **foreign key**, which avoids having to add an **ON** clause between the FK of PETS and the PK of TYPES.  
With a **N:1 association**, loading and mapping the pet type presents no difficulty:

```java
private static Pet toPet(org.jooq.Record row) {
    return new Pet(row.get(PETS.ID), row.get(PETS.NAME), row.get(PETS.BIRTH_DATE),
          new PetType(row.get(PETS.TYPE_ID), row.get(TYPES.NAME)));
}
```

Loading **N:N associations** gets more complex.
Using the SQL [**multiset() operator**](https://blog.jooq.org/jooq-3-15s-new-multiset-operator-will-change-how-you-think-about-sql/),
which jOOQ supports, makes it possible to load the Vets and their Specialties in a single query:

```java
public List<Vet> findAll(){
    return dsl.select(VETS.ID, VETS.FIRST_NAME, VETS.LAST_NAME, MULTISET_SPECIALITIES)
       .from(VETS)
       .orderBy(VETS.ID)
       .fetch(VetRepository::toVet);
}

private static final Field<List<Specialty>> MULTISET_SPECIALITIES = multiset(
    select(VET_SPECIALTIES.specialties().ID, VET_SPECIALTIES.specialties().NAME)
       .from(VET_SPECIALTIES)
       .where(VET_SPECIALTIES.VET_ID.eq(VETS.ID)))
    .as("specialties")
    .convertFrom(result -> result.map(it -> new Specialty(it.get(SPECIALTIES.ID), it.get(SPECIALTIES.NAME))));

private static Vet toVet(Record4<Integer, String, String, List<Specialty>> row) {
    return new Vet(row.get(VETS.ID), row.get(VETS.FIRST_NAME), row.get(VETS.LAST_NAME),
       new HashSet<>(row.get(MULTISET_SPECIALITIES)));
}
```

jOOQ lets you nest several multisets in order to load the visits of an owner's pets in a single query.
I refer you to the [OwnerRepository](https://github.com/spring-petclinic/spring-petclinic-jooq/blob/main/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java) class.

Finally, the "Find Owners" and "Veterinarians" screens display paginated results.
jOOQ supports pagination through the
[Seek Method](https://www.jooq.org/doc/latest/manual/sql-building/sql-statements/select-statement/seek-clause/)
(also called [Keyset paging](https://blog.jooq.org/faster-sql-pagination-with-keysets-continued/)) or by
[calculating the pagination metadata in a single SQL query](https://blog.jooq.org/calculating-pagination-metadata-without-extra-roundtrips-in-sql/).
The latter approach, based on `LIMIT` / `OFFSET`, was used in jOOQ Petclinic to keep the **paginated screens** functionally identical.
The most curious among you can look at the implementation of the findAll(Pageable pageable) method of
[VetRepository](https://github.com/spring-petclinic/spring-petclinic-jooq/blob/main/src/main/java/org/springframework/samples/petclinic/vet/VetRepository.java)
and at the paginate() method of
[JooqHelper](https://github.com/spring-petclinic/spring-petclinic-jooq/blob/main/src/main/java/org/springframework/samples/petclinic/system/JooqHelper.java).
Following the same model as Spring Data, `Pageable` and `Page` records were introduced into the code base.  
![Example of pagination with jOOQ (LIMIT / OFFSET) in Spring Petclinic](word-image-2580-2.png)

## Goodbye JPA

Once all the repositories were migrated, the last step was to remove the spring-boot-starter-data-jpa dependency
as well as all the JPA annotations placed on the entities (@Entity, @Table, @ManyToMany...).

Freed from JPA, we can partly revisit the design of the application, which JPA had constrained.
Indeed, [JPA entities cannot be modeled with Java records](https://thorben-janssen.com/java-records-hibernate-jpa).
Following the migration to jOOQ, the entities of the Spring Petclinic business domain are no longer coupled to the persistence layer.
The **immutable classes** could be converted to `record`s. Take the
[Specialty](https://github.com/spring-petclinic/spring-petclinic-jooq/blob/v3.4.2/src/main/java/org/springframework/samples/petclinic/vet/Specialty.java)
value object, for example:

```java
public record Specialty(Integer id, String name) {
}
```

The refactoring of the model could have gone further, but that was not the goal of this version of Petclinic,
which is dedicated to jOOQ and not to Clean Architecture. Perhaps the subject of a future article?

## Conclusion

Through the example of migrating the Spring Petclinic demo application, this article gives an overview of the possibilities offered by jOOQ.
This library is mature, is more than 15 years old (jOOQ version 1.0.0 was [released in 2010](https://www.jooq.org/notes?version=3.4))
and is used by major companies such as Apple, Allianz and Mastercard.  
Note, however, that jOOQ is [dual-licensed](https://www.jooq.org/legal/licensing): commercial and Open Source.
[The commercial distributions of jOOQ maintain versioned support for RDBMSs](https://www.jooq.org/download/support-matrix).
Conversely, the Open Source edition of jOOQ only supports the latest version of Open Source RDBMSs.
As such, using jOOQ with Oracle and SQL Server requires a commercial license.

Diving back into SQL, I realized that I had missed out on some advanced features such as
[MULTISET](https://reintech.io/blog/understanding-sql-multiset-data-type). One to remember.

Finally, I would like to thank Sylvain for reviewing the Spring Petclinic jOOQ code and for the wise advice.
I invite all other jOOQ experts to come and improve the [spring-petclinic-jooq](https://github.com/spring-petclinic/spring-petclinic-jooq) repository
by submitting Issues or opening Pull Requests.
