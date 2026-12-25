---
author: Antoine Rey
categories:
  - experience-report
date: "2015-10-01T05:17:30+00:00"
thumbnail: hibernate-icon.svg
usePageBundles: true
summary: |-
  As the reference implementation of [Bean Validation 1.1](http://beanvalidation.org/),
  [Hibernate Validator 5.x requires an implementation of the Unified Expression Language compliant with JSR-341](http://docs.jboss.org/hibernate/validator/5.1/reference/en-US/html/validator-gettingstarted.html#validator-gettingstarted-uel)
  (which corresponds to [**EL 3.0**](https://jcp.org/en/jsr/detail?id=341), although **EL 2.2** is enough).
  Since EL 2.2 arrived with Java EE 6, it is not possible to use Hibernate Validator 5 in a Java EE 5 application server or a Servlet 2.5 container.
  That is why [Hibernate Validator 5 does not work with Tomcat 6](http://hibernate.org/validator/faq/#does-hibernate-validator-5-x-work-with-tomcat-6).

  Try it and you will run into the following exception at runtime:
  `NoSuchMethodError: javax.el.ExpressionFactory.newInstance()Ljavax/el/ExpressionFactory)`

  ![hibernate-validator-logo](/2015/10/hibernate-validator-5-sur-conteneur-servlet-2-5/hibernate-validator-logo.png)
tags:
  - el
  - hibernate-validator
title: Hibernate Validator 5 on a Servlet 2.5 container
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/10/hibernate-validator-5-on-a-servlet-2-5-container/

---
As the reference implementation of [Bean Validation 1.1](http://beanvalidation.org/),
[Hibernate Validator 5.x requires an implementation of the Unified Expression Language compliant with JSR-341](http://docs.jboss.org/hibernate/validator/5.1/reference/en-US/html/validator-gettingstarted.html#validator-gettingstarted-uel)
(which corresponds to [**EL 3.0**](https://jcp.org/en/jsr/detail?id=341), although **EL 2.2** is enough).
Since EL 2.2 arrived with Java EE 6, it is not possible to use Hibernate Validator 5 in a Java EE 5 application server or a Servlet 2.5 container.
That is why [Hibernate Validator 5 does not work with Tomcat 6](http://hibernate.org/validator/faq/#does-hibernate-validator-5-x-work-with-tomcat-6).

[![hibernate-validator-logo](hibernate-validator-logo.png)](hibernate-validator-logo.png)

Try it and you will run into the following exception at runtime:
`NoSuchMethodError: javax.el.ExpressionFactory.newInstance()Ljavax/el/ExpressionFactory)`

As stated in the documentation, bundling EL 2.2 in your WAR does not solve the problem and produces this kind of error at runtime:

```java
java.lang.LinkageError: loader constraint violation: when resolving interface method "javax.servlet.jsp.JspApplicationContext.getExpressionFactory()Ljavax/el/ExpressionFactory;" the class loader (instance of org/apache/jasper/servlet/JasperLoader) of the current class, org/apache/jsp/index_jsp, and the class loader (instance of org/apache/catalina/loader/StandardClassLoader) for resolved class, javax/servlet/jsp/JspApplicationContext, have different Class objects for the type javax/el/ExpressionFactory used in the signature
```

To benefit from the improvements brought by Bean Validation 1.1, such as the
[improved formatting of constraint error messages](http://beanvalidation.org/1.1/changes/), you can choose between:

1. Upgrading Tomcat or JBoss
1. Using another implementation of Bean Validation 1.1 (personally, I don't know of any)
1. **Patching Hibernate Validator**.

It is this 3rd solution that I am going to present.

## Implementation

To be completely accurate, Hibernate Validator is not the only thing to patch.
The **EL 2.2 API and its implementation** will also have to be **patched**.
Indeed, to make EL 2.1 (for the Servlet container) and EL 2.2 (for Hibernate Validator) work side by side,
the package of the EL 2.2 classes must be renamed.
To this end, the `javax.el` package can, for example, be changed to `com.javaetmoi.fork.javax.el`.
Getting the source code of [javax.el 2.2.6](https://github.com/javaee/uel-ri/tree/javax.el-2.2.6)
and [javax.el-api 2.2.5](https://github.com/javaee/uel-ri/tree/javax.el-api-2.2.5) from the java.net SVN is not very difficult,
and neither is building the project with Maven.
Once the projects are imported into your IDE, its refactoring feature will take care of updating the imports automatically.
You will have to edit the pom.xml files and change the groupId or the artifactId so that you can depend on both versions of EL.
Build the projects and deploy them to your local repo or your company repo.

Patching **Hibernate Validator** is hardly more complicated. Start by forking or cloning its
[GitHub repo](https://github.com/hibernate/hibernate-validator).
Then bulk rename all the imports of the javax.el package.

The content of 2 classes will have to be changed manually:

**ResourceBundleMessageInterpolator**

```java
ResourceBundleMessageInterpolator.class.getClassLoader().loadClass( "com.javaetmoi.fork.javax.el.ExpressionFactory" );
```

 **ELIgnoringClassLoader**

```java
private final String EL_PACKAGE_PREFIX = "com.javaetmoi.fork.javax.el";
```

Edit the `pom.xml`. To avoid confusing this fork with the original, change the `groupId`, the `artifactId` and/or the version number
of the `hibernate-validator` module.
Add the dependencies on the patched EL 2.2 API and implementation. Build the JAR and deploy it. And that's it.

## Conclusion

In just under an hour, you will have managed to make Hibernate Validator 5.x compatible with your Servlet 2.5 container
(or your JEE 5 application server).
In themselves, the adaptations are neither complicated nor risky.
The question of having to reapply them will arise when you want to upgrade Hibernate Validator or EL.
A patch file or a fork on GitHub will make updates easier.
When you move to JEE 6 or to a Servlet 3.x compatible container, these customized versions of EL and Hibernate Validator
can be replaced with the originals.
