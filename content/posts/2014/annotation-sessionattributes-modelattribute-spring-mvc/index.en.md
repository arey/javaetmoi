---
author: Antoine Rey
categories:
  - spring
date: "2014-10-14T04:53:33+00:00"
toc: true
thumbnail: /logo/logo-spring-framework.svg
usePageBundles: true
summary: |-
  Developing web applications requires particular vigilance when it comes to using the **web session**.
  Spring MVC offers mechanisms that free developers from directly handling the `HttpSession` object provided by the web container.
  The 2 annotations `@Scope("session")` and `@SessionAttributes` are among them.
  In this post, I will explain **how the `@SessionAttributes` annotation works**, which is essential to master before using it.
  We will see that it works hand in hand with the `@ModelAttribute` annotation and that it makes it possible to simulate a **conversation scope**.
  We will start this article by recalling what **a model** is, and we will end it by **unit testing** code that uses `@SessionAttributes`.
tags:
  - mvc
  - spring-mvc
  - test
title: Demystifying the Spring MVC @SessionAttributes annotation
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/10/demystifying-spring-mvc-sessionattributes-annotation/

---
![Spring Framework logo:right](/logo/logo-spring-framework.svg)
Developing web applications requires particular vigilance when it comes to using the **web session**.
Spring MVC offers mechanisms that free developers from directly handling the `HttpSession` object provided by the web container.
The 2 annotations `@Scope("session")` and `@SessionAttributes` are among them.
In this post, I will explain **how the `@SessionAttributes` annotation works**, which is essential to master before using it.
We will see that it works hand in hand with the `@ModelAttribute` annotation and that it makes it possible to simulate a **conversation scope**.
We will start this article by recalling what **a model** is, and we will end it by **unit testing** code that uses `@SessionAttributes`.

## The Spring MVC model

As its name suggests, Spring MVC is a presentation framework based on the **M**odel **V**iew **C**ontroller pattern.
A model is made available to the view by the controller, for example to populate drop-down lists when the HTML page is rendered.
A model can also be submitted to the controller by the view (form post); it is then called a **"command object"**.
Data conversion (or binding) between the character strings of the HTTP protocol and the Java representation of the model is handled by the
[`Converter`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-core/src/main/java/org/springframework/core/convert/converter/Converter.java)s
and [`Formatter`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-context/src/main/java/org/springframework/format/Formatter.java)s
configured when the Spring context starts, or via the
[`@InitBinder`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-web/src/main/java/org/springframework/web/bind/annotation/InitBinder.java)
annotation for tailor-made needs.
**Two-way binding** is applied to a model used both for rendering the page and for submitting data (e.g. an edit form).
Spring MVC represents the model as a set of key-value pairs (an associative array). The key is a character string. The value can be of any type.
The [`ModelMap`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-context/src/main/java/org/springframework/ui/ModelMap.java)
class implements this representation. It extends the _java.util.LinkedHashMap_ class.

In Spring MVC controllers, you can work with the `Model` interface to manually add data to the model, either directly or by using the `ModelAndView` class.
Here is an example taken from the Spring Framework reference manual:

```java
@ModelAttribute
public void populateModel(@RequestParam String number, Model model) {
        model.addAttribute(accountManager.findAccount(number));
}
```

As the implementation of the
[`Model`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-context/src/main/java/org/springframework/ui/Model.java)
interface, Spring MVC uses the
[`BindingAwareModelMap`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-context/src/main/java/org/springframework/validation/support/BindingAwareModelMap.java)
class, which indirectly extends
[`ModelMap`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-context/src/main/java/org/springframework/ui/ModelMap.java).
In this example, the instance returned by the call to the `findAccount` method is of type `Account`. The key is computed by naming convention through the
[`org.springframework.core.Conventions`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-core/src/main/java/org/springframework/core/Conventions.java)
class.
It is of course possible to use the `model.addAttribute("account", accountManager.findAccount(number));` method to specify a key.

The model can also be enriched without touching the `Model` interface:

```java
@ModelAttribute
public Account addAccount(@RequestParam String number) {
        return accountManager.findAccount(number);
}
```

In my applications, I favor this second syntax, which is less verbose and lets you split the code into as many methods as there are objects to add to the model.

From a technical point of view, the 2 examples shown above are equivalent. Let's now focus on the role of the `@ModelAttribute` annotation.

## The @ModelAttribute annotation on methods

**The behavior of the**
[`@ModelAttribute`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-web/src/main/java/org/springframework/web/bind/annotation/ModelAttribute.java)
**annotation differs depending on where it is placed**:

1. on controller methods
1. on the parameters of controller methods.

In the previous examples, the `@ModelAttribute` annotation is placed on a controller method.
It tells Spring MVC that the method is responsible for preparing the model.
Note that several methods of the same controller can be annotated with `@ModelAttribute`.
**Spring MVC calls all the `@ModelAttribute` methods before calling the `@RequestMapping` method** (also called the handler),
which is in charge of processing the HTTP request by calling the business services.

**The data added to the model in the `@ModelAttribute` methods is then accessible to the `@RequestMapping` method.**

In the second example, the `addAccount` method returns an `Account` without touching the Model interface.
**Spring MVC implicitly knows that the object returned by a `@ModelAttribute` method must be added to the model.**
For the key, it uses the same naming conventions as the `addAttribute(Object attributeValue)` method.
You can specify the key by using the `@ModelAttribute("account")` syntax.

Once the `@RequestMapping` method has been called, and before the view is rendered, Spring MVC must make the model available to the view.
By default, Spring MVC uses the request attributes. It all happens in the `exposeModelAsRequestAttributes` method of the
[`AbstractView`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-webmvc/src/main/java/org/springframework/web/servlet/view/AbstractView.java)
class. The model objects are added to the request attributes just as you could do with the Servlet API:

```java
request.setAttribute(modelName, modelValue);
```

When debug mode is enabled, the following trace is generated in the logs:

```sh
18:42:41.702 [qtp20079748-21] DEBUG o.s.web.servlet.view.JstlView - Added model object 'account' of type [com.javaetmoi.core.mvc.demo.model.Account] to request in view with name 'accountdetail'
```

Here, the view is a JSP using the JSTL tags.

In the body of the JSP page, you can then use an Expression Language (EL) expression that evaluates the model's properties:

```html
<c:out value="${account.number}" />
```

**Watch out for performance**

The `@ModelAttribute` annotation can cause performance problems if you do not fully understand its call cycle in Spring MVC controllers.

Systematically calling the `@ModelAttribute` methods on every page refresh can degrade an application's performance
when one or more web services and/or DAOs have to be called to build the model.

**Using the `@SessionAttributes` annotation or an application cache helps put a stop to this kind of unpleasant surprise**.

## The @SessionAttributes annotation

The handlers of Spring MVC controllers (annotated with `@RequestMapping`) accept many types of parameters;
the `HttpSession` and `HttpServletRequest` interfaces are among them.
A developer can therefore work directly with `HttpSession` to add to the session any model data they would like to keep across several HTTP requests.

To simplify the code that accesses the web session, and still with the aim of not handling the session directly, **Spring MVC offers the**
[`@SessionAttributes`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-web/src/main/java/org/springframework/web/bind/annotation/SessionAttributes.java)
**annotation**. This annotation is declared at the level of the `@Controller` class.
Its 2 properties `value` and `types` let you list respectively the names of the models (the names of the keys) and/or the type of model
to be transparently saved in the HTTP session.

**Before the view is rendered, Spring MVC copies by reference the model attributes referenced by `@SessionAttributes` into the session**.
The model attributes will then be available both as attributes of the request (`HttpServletRequest`) and of the session (`HttpSession`).
To persist the model data in the session, Spring MVC uses the
[`SessionAttributeStore`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-web/src/main/java/org/springframework/web/bind/support/SessionAttributeStore.java)
abstraction. The default implementation relies on the HTTP session.
But one could very well imagine an implementation using a distributed data cache (such as [Redis](http://redis.io/)
or [GemFire](http://www.vmware.com/products/vfabric-gemfire/overview)) or a NoSQL database. Expected benefits of this approach:

- Session affinity no longer needed
- Improved fault tolerance
- Deployments without service interruption

This extension point may soon be put to use by the [**new spring-session project**](https://github.com/spring-projects/spring-session).

Another convenience brought by the `@SessionAttributes` annotation is that it **saves the developer from having to test whether an object already exists
in the session before instantiating it or retrieving it and then adding it to the session**.
Before invoking the target `@RequestMapping` method, Spring MVC starts by initializing the controller's model
(_RequestMappingHandlerAdapter#invokeHandleMethod_ method).
First, it **restores the model attributes that are in the session** (_ModelFactory#initModel_ method).
Second, it iterates over the methods annotated with `@ModelAttribute` (_ModelFactory#invokeModelAttributeMethods_ method).
**Before calling each `@ModelAttribute` method whose key is specified, it checks whether the returned attribute already exists in the model**
(and therefore already in the session).

The activity diagram below illustrates the complete mechanism:

[![2014-09-spring-mvc-sessionattributes-diagram](2014-09-spring-mvc-sessionattributes-diagram1.png)](2014-09-spring-mvc-sessionattributes-diagram1.png)

## Freeing memory

Now that we have seen how to add data to the session, let's learn how to remove it, still without touching the `HttpSession` interface.
To do so, Spring MVC provides
[the **`SessionStatus` interface**](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-web/src/main/java/org/springframework/web/bind/support/SessionStatus.java).
**The _setComplete()_ method removes from the session all the attributes referenced by the `@SessionAttributes` annotation
of the controller where it is called.**

As shown by the code example taken from the [spring-mvc-toolkit project](https://github.com/arey/spring-mvc-toolkit),
Spring MVC knows how to pass a `SessionStatus` instance to the handler:

```java
@RequestMapping("/endsession")
public String endSessionHandlingMethod(SessionStatus status){
        status.setComplete();
        return "sessionsattributepage";
}
```

When an attribute has been removed from the session ("`myBean1`" in the example below) and you try to initialize the model from the session data
(`@SessionAttributes("myBean1")`) for a handler that has a `@ModelAttribute("myBean1")` parameter, Spring MVC throws an `HttpSessionRequiredException`:

```sh
org.springframework.web.HttpSessionRequiredException: Expected session attribute 'myBean1'
	at org.springframework.web.method.annotation.ModelFactory.initModel(ModelFactory.java:103)
	at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandleMethod(RequestMappingHandlerAdapter.java:726)
```

## Demonstration

The explanations given in this blog are based on tests carried out in the
[SessionAttributes branch](https://github.com/arey/spring-mvc-toolkit/tree/SessionAttributes)
of the [spring-mvc-toolkit](https://github.com/arey/spring-mvc-toolkit) project.
Building on the idea presented in the post
[Understanding Spring MVC Model and SessionAttributes](http://www.intertech.com/Blog/understanding-spring-mvc-model-and-session-attributes/), the 2 controllers
[`MyController`](https://github.com/arey/spring-mvc-toolkit/blob/SessionAttributes/spring-mvc-toolkit-demo/src/main/java/com/javaetmoi/core/mvc/demo/controller/MyController.java)
and [`OtherController`](https://github.com/arey/spring-mvc-toolkit/blob/SessionAttributes/spring-mvc-toolkit-demo/src/main/java/com/javaetmoi/core/mvc/demo/controller/OtherController.java)
trace the method calls and display the content of the model, the request and the session. The
[`sessionsattributepage.jsp`](https://github.com/arey/spring-mvc-toolkit/blob/SessionAttributes/spring-mvc-toolkit-demo/src/main/webapp/WEB-INF/pages/sessionsattributepage.jsp)
page, for its part, displays the content of the request and the session.

Excerpt from the
[`MyController`](https://github.com/arey/spring-mvc-toolkit/blob/SessionAttributes/spring-mvc-toolkit-demo/src/main/java/com/javaetmoi/core/mvc/demo/controller/MyController.java)
class:

```java
@Controller
@SessionAttributes( value="myBean1", types={MyOtherBean.class} )
public class MyController {

    private static final Logger LOG = LoggerFactory.getLogger(MyController.class);

    @ModelAttribute("myBean1")
    public MyBean addMyBean1ToSessionScope() {
        LOG.info("Inside of addMyBean1ToSessionScope");
        return new MyBean("My Bean 1");
    }

    @ModelAttribute("myBean2")
    public MyBean addMyBean2ToRequestScope() {
        LOG.info("Inside of addMyBean2ToRequestScope");
        return new MyBean("My Bean 2");
    }

    @ModelAttribute("myOtherBeanA")
    public MyOtherBean addMyOtherBeanAToSessionScope() {
        LOG.info("Inside of addMyOtherBeanAToSessionScope");
        return new MyOtherBean("My Other Bean A");
    }

    @ModelAttribute("myOtherBeanB")
    public MyOtherBean addMyOtherBeanBToSessionScope() {
        LOG.info("Inside of addMyOtherBeanBToSessionScope");
        return new MyOtherBean("My Other Bean B");
    }

    @RequestMapping("/dosomething")
    public String doSomethingtHandlingMethod(Model model, HttpServletRequest request, HttpSession session) {
        LOG.info("Inside of dosomething handler method");
        printModel(model);
        printRequest(request);
        printSession(session);
        return "sessionsattributepage";
    }

    @RequestMapping("/endsession")
    public String endSessionHandlingMethod(SessionStatus status, Model model, HttpServletRequest request, HttpSession session){
        status.setComplete();
        printModel(model);
        printRequest(request);
        printSession(session);
        return "sessionsattributepage";
    }
}
```

Excerpt from the
[`OtherController`](https://github.com/arey/spring-mvc-toolkit/blob/SessionAttributes/spring-mvc-toolkit-demo/src/main/java/com/javaetmoi/core/mvc/demo/controller/OtherController.java)
class:

```java
@Controller
@SessionAttributes({"myBean1", "myBean3"})
public class OtherController {

    private static final Logger LOG = LoggerFactory.getLogger(OtherController.class);

    @ModelAttribute("myBean3")
    public MyBean addMyBean3ToSessionScope() {
        LOG.info("Inside of addMyBean3ToSessionScope");
        return new MyBean("My Bean 3");
    }

    @RequestMapping("/other")
    public String otherHandlingMethod(Model model, HttpServletRequest request, HttpSession session, @ModelAttribute("myBean1") MyBean myBean) {
        LOG.info("Inside of other handler method");
        LOG.info(myBean.toString());

        printModel(model);
        printRequest(request);
        printSession(session);

        return "sessionsattributepage";
    }
}
```

Here are the steps to follow to run the demo application. The prerequisites are to have Git, Java 6 or later
and Maven 3 or later installed on your machine:

1. `git clone https://github.com/arey/spring-mvc-toolkit.git`
1. `cd spring-mvc-toolkit`
1. `git checkout SessionAttributes`
1. `mvn clean install`
1. `cd spring-mvc-toolkit-demo`
1. `mvn jetty:run-war`
1. Browse to [http://localhost:8080/dosomething](http://localhost:8080/dosomething)

We will now describe the traces displayed and the page content observed while navigating through the links.

### Call to dosomething

Traces observed when calling [http://localhost:8080/dosomething](http://localhost:8080/dosomething):

```default
Inside of addMyBean1ToSessionScope
Inside of addMyBean2ToRequestScope
Inside of addMyOtherBeanAToSessionScope
Inside of addMyOtherBeanBToSessionScope
Inside of dosomething handler method
--- Model data ---
myBean1 -- MyBean [name=My Bean 1]
myBean2 -- MyBean [name=My Bean 2]
myOtherBeanA -- MyOtherBean [name=My Other Bean A]
myOtherBeanB -- MyOtherBean [name=My Other Bean B]
=== Request data ===
*** Session data ***
```

Page displayed in the browser:

[![2014-09-spring-mvc-sessionattributes-screenshot1](2014-09-spring-mvc-sessionattributes-screenshot1.jpg)](2014-09-spring-mvc-sessionattributes-screenshot1.jpg)
Analysis:

- The 4 methods annotated with `@ModelAttribute` are called before the `@RequestMapping` method.
- The beans created by each of these methods are available in the model as soon as the `@RequestMapping` method is called.
- When the `@RequestMapping` method is called, the HTTP request and session do not contain any attributes yet.
- When the page is rendered, the 4 beans are present in the request.
  However, only the 3 beans referenced by the annotation `@SessionAttributes( value="myBean1", types={MyOtherBean.class} )` are present in the session.

### First call to other

Traces observed when clicking the "/other" link:

```default
Inside of addMyBean3ToSessionScope
Inside of other handler method
MyBean [name=My Bean 1]
--- Model data ---
myBean3 -- MyBean [name=My Bean 3]
myBean1 -- MyBean [name=My Bean 1]
=== Request data ===
*** Session data ***
myOtherBeanA -- MyOtherBean [name=My Other Bean A]
myOtherBeanB -- MyOtherBean [name=My Other Bean B]
myBean1 -- MyBean [name=My Bean 1]
```

Page displayed in the browser:

[![2014-09-spring-mvc-sessionattributes-screenshot2](2014-09-spring-mvc-sessionattributes-screenshot2.jpg)](2014-09-spring-mvc-sessionattributes-screenshot2.jpg)
Analysis:

- When the `@RequestMapping` method is called:

  - the 2 beans referenced by the annotation `@SessionAttributes({"myBean1", "myBean3"})` are available in the model,
  - the `myOtherBeanA` and `myOtherBeanB` beans are present in the session but not copied into the model
- When the JSP page is rendered: the _myBean3_ bean created by the controller is added to the session, which now holds 4 beans

### Call to endsession

Trace observed when clicking the "/endsession" link:

```default
Inside of addMyBean2ToRequestScope
--- Model data ---
myOtherBeanA -- MyOtherBean [name=My Other Bean A]
myOtherBeanB -- MyOtherBean [name=My Other Bean B]
myBean1 -- MyBean [name=My Bean 1]
myBean2 -- MyBean [name=My Bean 2]
=== Request data ===
*** Session data ***
myOtherBeanA -- MyOtherBean [name=My Other Bean A]
myOtherBeanB -- MyOtherBean [name=My Other Bean B]
myBean1 -- MyBean [name=My Bean 1]
myBean3 -- MyBean [name=My Bean 3]
```

Page displayed in the browser:

[![2014-09-spring-mvc-sessionattributes-screenshot3](2014-09-spring-mvc-sessionattributes-screenshot3.jpg)](2014-09-spring-mvc-sessionattributes-screenshot3.jpg)
Analysis:

- The /endsession URL is mapped to the `MyController` controller already used during the 1st access to the /dosomething URL
- Only one of the 4 methods annotated with `@ModelAttribute` is called: _addMyBean2ToRequestScope_.
  The 3 other methods are not called because the beans they create are already present in the session.
- Calling the _setComplete();_ method does not instantly remove the beans from the session but acts as a marker.
- The beans referenced by `MyController` are removed from the session before the JSP page is rendered.
  Although removed from the session, they are available in the request scope.

### Second call to other

[![2014-09-spring-mvc-sessionattributes-screenshot4](2014-09-spring-mvc-sessionattributes-screenshot4.jpg)](2014-09-spring-mvc-sessionattributes-screenshot4.jpg)

Injected into the handler, the myBean1 bean is no longer available in the session.

```java
public String otherHandlingMethod(Model model, HttpServletRequest request, HttpSession session, @ModelAttribute("myBean1") MyBean myBean) {
```

## Unit tests

Writing unit tests or integration tests involving one or more controllers annotated with `@SessionAttributes` requires some extra work.
When a controller's handler relies on data that should be present in the session,
you need to use the `sessionAttr` method to pass the expected data to the controller.
Moreover, between 2 handler calls, Spring Test does not, by default, keep the data saved in the session.
During the 2nd call, you therefore more or less have to reinject the data created during the first call. The
[`MvcResult`](https://github.com/spring-projects/spring-framework/blob/v4.1.1.RELEASE/spring-test/src/main/java/org/springframework/test/web/servlet/MvcResult.java)
interface gives access to the result of the 1st call.
The unit test
[`SessionAttributesTest`](https://github.com/arey/spring-mvc-toolkit/blob/SessionAttributes/spring-mvc-toolkit-demo/src/test/java/com/javaetmoi/core/mvc/demo/controller/SessionAttributesTest.java)
shows an example of use:

```java
public class SessionAttributesTest {

    private MockMvc mockMvc;

    @Before
    public void setup() {
        this.mockMvc = MockMvcBuilders.standaloneSetup(new MyController(), new OtherController()).build();
    }

    @Test
    public void reusingSessionBean() throws Exception {
        MvcResult result = mockMvc.perform(get("/dosomething"))
               .andDo(print())
               .andExpect(model().attributeExists("myBean1"))
               .andReturn();
        MyBean myBean1 = (MyBean) result.getModelAndView().getModel().get("myBean1");
        mockMvc.perform(get("/other")
               .sessionAttr("myBean1", myBean1))
               .andDo(print())
               .andExpect(model().attributeExists("myBean3"));
    }
}
```

## Conclusion

Introduced in Spring 2.5, the **`@SessionAttributes` annotation** has few equivalents that are as flexible in other MVC frameworks.
Struts 1, for example, only lets you keep the form of an action in the session (`scope="session"`).
Using it requires understanding how it works and the "magic" that can be attributed to it.
I hope this article has helped you demystify these mechanisms.
The next time you use it, I invite you to refer to the diagram shown in the middle of this post.
Feel free, too, to clone the [spring-mvc-toolkit](https://github.com/arey/spring-mvc-toolkit) project and play with the `SessionAttributes` branch.

References:

1. [Spring MVC framework reference manual](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#mvc)
1. [Understanding Spring MVC Model and SessionAttributes](http://www.intertech.com/Blog/understanding-spring-mvc-model-and-session-attributes/)
1. [Spring Session project](https://github.com/spring-projects/spring-session)
1. [Power of Spring's @ModelAttribute and @SessionAttributes](http://vmustafayev4en.blogspot.fr/2012/10/power-of-springs-modelattribute-and.html)
1. [Spring MVC - Session Attributes handling](http://vard-lokkur.blogspot.fr/2011/01/spring-mvc-session-attributes-handling.html)
