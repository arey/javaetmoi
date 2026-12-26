---
author: Antoine Rey
categories:
  - spring
date: "2014-09-16T06:40:53+00:00"
toc: true
thumbnail: 2014-09-input-spring-mvc-en-html5-logo.png
usePageBundles: true
summary: |-
  This article explains how to **extend Spring MVC to generate the HTML 5 code** **of input fields**
  from the **Bean Validation annotations** (JSR 303) placed on Entities or plain DTOs.

  In a web application, **validating input screens on the client side** gives the user quick feedback.
  Before HTML 5, web developers were rather ill-equipped to implement these surface checks in the Browser.
  Admittedly, HTML 4 made it possible to specify the maximum size of input fields (`maxLength` attribute),
  but not whether they were mandatory (the `required` attribute arrives with HTML 5).
  The other checks performed on the server side were then very often recoded in JavaScript with jQuery, CSS and a few plugins.
  Today, HTML 5 is becoming mainstream and JavaScript validation code should soon shrink drastically.
  Indeed, this specification standardizes the validation of input fields on the client side.
  Developers can now specify the type of a field (e.g. number, date, URL ...), min and max values,
  or even a validation pattern using a regular expression.
tags:
  - bean-validation
  - hibernate
  - html-5
  - jsp
  - spring-mvc
  - tag
title: HTML 5 validation with Spring MVC and Bean Validation
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/09/html5-validation-with-spring-mvc-and-bean-validation/

---
[![HTML 5 logo:right](2014-09-input-spring-mvc-en-html5-logo.png)](2014-09-input-spring-mvc-en-html5-logo.png)
This article explains how to **extend Spring MVC to generate the HTML 5 code** **of input fields**
from the **Bean Validation annotations** (JSR 303) placed on Entities or plain DTOs.

In a web application, **validating input screens on the client side** gives the user quick feedback.
Before HTML 5, web developers were rather ill-equipped to implement these surface checks in the Browser.
Admittedly, HTML 4 made it possible to specify the maximum size of input fields (`maxLength` attribute),
but not whether they were mandatory (the `required` attribute arrives with HTML 5).
The other checks performed on the server side were then very often recoded in JavaScript with jQuery, CSS and a few plugins.
Today, HTML 5 is becoming mainstream and JavaScript validation code should soon shrink drastically.
Indeed, this specification standardizes the validation of input fields on the client side.
Developers can now specify the type of a field (e.g. number, date, URL ...), min and max values,
or even a validation pattern using a regular expression.

## HTML 5 validation

In the example below, which takes advantage of HTML 5 capabilities,
**Google Chrome natively handles the validation of the form and the display of the error message**.
The icons are obtained with a CSS style using the pseudo-classes _input:required:invalid_, _input:focus:invalid_ and _input:required:valid_.

[![HTML 5 form with an email error message](2014-08-input-spring-mvc-en-html5-email-erreur1.png)](2014-08-input-spring-mvc-en-html5-email-erreur1.png)
Here is the HTML representation of this form:

```xhtml
<form id="customer" action="/htmlvalidation" method="post">
	<div>
		<label>First Name</label>
		<input id="firstName" name="firstName" type="text" required="required" />
	</div>
	<div>
		<label>Last Name</label>
		<input id="lastName" name="lastName" type="text" required="required" />
	</div>
	<div>
		<label>Address</label>
		<input id="address" name="address" type="text" maxlength="20" />
	</div>
	<div>
		<label>City</label>
		<input id="city" name="city" type="text" required="required" />
	</div>
	<div>
		<label>Telephone</label>
		<input id="telephone" name="telephone" type="text" maxlength="10" />
	</div>
	<div>
		<label>Email</label>
		<input id="email" name="email" type="email" />
	</div>
	<div>
		<label>Website URL</label>
		<input id="website" name="website" type="url" />
	</div>
	<div>
		<label>Age</label>
		<input id="age" name="age" type="number" max="99" min="18" />
	</div>
	<div>
		<button type="submit">Add Customer</button>
	</div>
</form>
```

In the rest of this article, **we will see how Spring MVC can generate this HTML 5 code.**

Be careful though, each browser implements this standard differently.
For example, in Google Chrome 36, `date` fields are particularly polished, with an input mask and a calendar;
see below the rendering of the HTML line `Birthdate: <input type="date" name="birthdate">`.
On the other hand, neither Internet Explorer 11 nor Firefox 31 provides such a comfortable input experience.

[![HTML 5 date input field in Google Chrome](2014-09-input-spring-mvc-en-html5-date-sous-chrome.png)](2014-09-input-spring-mvc-en-html5-date-sous-chrome.png)

## Bean Validation

In the Java world, the [Bean Validation specification](http://beanvalidation.org/) (JSR-303 and JSR-349) no longer has anything to prove.
It first established itself in the persistence layer.
Its annotations are used by JPA to generate the database structure and to validate data before executing the SQL insert and update statements.
Bean Validation then made its way into the presentation layer: with JSF 2, then in Spring MVC through the _@Valid_ annotation.
Finally, Bean Validation can also be used outside any framework, for example to validate the input data of a web service.

## Generated HTML 5 code

**Spring MVC can bind an input field bidirectionally to the property of a class**.
This class can be a **business entity** as well as a simple **DTO**.
Assuming that Bean Validation is used to validate the data of this class on the server side, we are going to ask Spring to use these annotations
when generating the HTML attributes of the `<input/>` tag, by means of the custom JSP tag `<jem:input />` that we are going to develop.

Here is the HTML 5 code we would like Spring MVC to generate:

| Java code | JSP page | Generated HTML 5 |
|---|---|---|
| `@NotEmpty String firstName;` | `<jem:input path="firstName" />` | `<input id="firstName" type="text" required="required" />` |
| `@NotNull String city;` | `<jem:input path="city" />` | `<input id="city" type="text" required="required" />` |
| `@Size(max=40) String address;` | `<jem:input path="address" />` | `<input id="address" type="text" maxlength="40" />` |
| `@Size(max=40) String address;` | `<jem:input path="address" maxlength="20"/>` | `<input id="address" type="text" maxlength="20" />` |
| `@Min(value = 18) @Max(value=99) Integer age;` | `<jem:input path="age" />` | `<input id="age" type="number" max="99" min="18" />` |
| `@Email String email;` | `<jem:input path="email" />` | `<input id="email" type="email" />` |
| `@URL String website;` | `<jem:input path="website" />` | `<input id="website" type="url" />` |
| `Integer birthYear;` | `<jem:input path="birthYear" />` | `<input id="birthYear" type="number" />` |

Notes:

- The attributes belong to the `Customer` class. On the web controller side, an instance is added to the Spring MVC model of the view.
- The `<jem:` prefix distinguishes our custom tag from Spring MVC's input tag (`<form:input />`)
- The `<jem:input />` tags are placed in the `<form:form modelAttribute="customer">` form

If need be, the `maxlength` attribute can be overridden manually through the `<jem:input />` tag.

## Implementation

The implementation of the [`Html5InputTag`](https://github.com/arey/spring-mvc-toolkit/blob/spring-mvc-toolkit-reactor-0.1/spring-mvc-toolkit/src/main/java/com/javaetmoi/core/mvc/tag/Html5InputTag.java) tag, which interprets the Bean Validation constraints, takes a little less than 200 lines of code.
It specializes Spring MVC's [`org.springframework.web.servlet.tags.form.InputTag`](https://github.com/spring-projects/spring-framework/blob/v4.0.6.RELEASE/spring-webmvc/src/main/java/org/springframework/web/servlet/tags/form/InputTag.java) class.
Three methods are overridden:

1. Before calling the parent method, the `writeTagContent` method analyzes the property to bind,
   looking for constraints expressed as Bean Validation annotations.
   The result is stored in a `Map` and will be used in the 2 other methods.
1. In addition to the `type` and _value_ attributes, the `writeValue` method is in charge of writing the `maxLength`, `min`, `max` and `required` attributes
   from the constraints carried by the property to bind.
1. Finally, the `getType` method determines the value of the `type` attribute depending on the type of the property to bind (e.g. Integer)
   or on the constraints it carries.

For more details, here is the complete source code of the [`Html5InputTag`](https://github.com/arey/spring-mvc-toolkit/blob/spring-mvc-toolkit-reactor-0.1/spring-mvc-toolkit/src/main/java/com/javaetmoi/core/mvc/tag/Html5InputTag.java) class:

```java
package com.javaetmoi.core.mvc.tag;

import java.lang.annotation.Annotation;
import java.util.HashMap;
import java.util.Map;
import java.util.Set;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.jsp.JspException;
import javax.validation.Validator;
import javax.validation.constraints.Max;
import javax.validation.constraints.Min;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;
import javax.validation.metadata.BeanDescriptor;
import javax.validation.metadata.ConstraintDescriptor;
import javax.validation.metadata.PropertyDescriptor;

import org.hibernate.validator.constraints.Email;
import org.hibernate.validator.constraints.NotEmpty;
import org.hibernate.validator.constraints.URL;
import org.springframework.beans.ConfigurablePropertyAccessor;
import org.springframework.beans.PropertyAccessorFactory;
import org.springframework.util.StringUtils;
import org.springframework.web.servlet.tags.form.InputTag;
import org.springframework.web.servlet.tags.form.TagWriter;

/**
 * Add HTML5 form validation to the default Spring MVC input tag by using Bean Validation
 * constraints.
 *
 * <p>
 * Supports {@link Max}, {@link Min}, {@link NotNull} and {@link Size} form the Bean Validation API.<br/>
 * Supports custom {@link Email}, {@link NotEmpty} and {@link URL} annotations from the Hibernate Validator implementation.
 *
 */
public class Html5InputTag extends InputTag {

    public static final String                                        MAX_ATTRIBUTE = "max";

    public static final String                                        MIN_ATTRIBUTE = "min";

    private Map<Class<? extends Annotation>, ConstraintDescriptor<?>> annotations;

    private Class<?> valueType;

    private static final Map<Class<?>, String> javaToHtmlTypes;

    static {
        javaToHtmlTypes = new HashMap<Class<?>, String>();
        javaToHtmlTypes.put(Integer.class, "number");
        javaToHtmlTypes.put(Long.class, "number");
    }

    @Override
    protected int writeTagContent(TagWriter tagWriter) throws JspException {
        PropertyDescriptor propertyDescriptor = getPropertyDescriptor();
        if ((propertyDescriptor != null) && !propertyDescriptor.getConstraintDescriptors().isEmpty()) {
            annotations = constrainteByAnnotationType(propertyDescriptor);
        }
        valueType = getBindStatus().getValueType();
        return super.writeTagContent(tagWriter);
    }

    @Override
    protected void writeValue(TagWriter tagWriter) throws JspException {
        super.writeValue(tagWriter);
        if (annotations != null) {
            writeHtml5Attributes(tagWriter);
        }
    }

    protected void writeHtml5Attributes(TagWriter tagWriter) throws JspException {
        writeMaxLengthAttribute(tagWriter);
        writeRequiredAttribute(tagWriter);
        writeMaxAttribute(tagWriter);
        writeMinAttribute(tagWriter);
    }

    protected void writeMaxLengthAttribute(TagWriter tagWriter) throws JspException {
        if (annotations.containsKey(Size.class)) {
            Size size = getAnnotation(Size.class);
            if ((size.max() != Integer.MAX_VALUE) && StringUtils.isEmpty(getMaxlength())) {
                writeOptionalAttribute(tagWriter, MAXLENGTH_ATTRIBUTE, String.valueOf(size.max()));
            }
        }
    }

    protected void writeRequiredAttribute(TagWriter tagWriter) throws JspException {
        if (annotations.containsKey(NotEmpty.class) || annotations.containsKey(NotNull.class)) {
            writeOptionalAttribute(tagWriter, "required", "required");
        }
    }

    protected void writeMaxAttribute(TagWriter tagWriter) throws JspException {
        if (annotations.containsKey(Max.class)) {
            Max max = getAnnotation(Max.class);
            writeOptionalAttribute(tagWriter, MAX_ATTRIBUTE, String.valueOf(max.value()));
        }
    }

    protected void writeMinAttribute(TagWriter tagWriter) throws JspException {
        if (annotations.containsKey(Min.class)) {
            Min min = getAnnotation(Min.class);
            writeOptionalAttribute(tagWriter, MIN_ATTRIBUTE, String.valueOf(min.value()));
        }
    }

    @Override
    protected String getType()  {
        String type = javaToHtmlTypes.get(valueType);
        if (type != null) {
            return type;
        }
        type = "text";
        if (annotations != null) {
            if (annotations.containsKey(Email.class)) {
                type = "email";
            } else if (annotations.containsKey(URL.class)) {
                type = "url";
            } else if (annotations.containsKey(Max.class) || annotations.containsKey(Min.class)) {
                type = "number";
            }
        }
        return type;
    }

    protected Object getBean(String beanName, Map<String, Object> model) {
        Object bean;
        if (model != null) {
            bean = model.get(beanName);
        } else {
            ConfigurablePropertyAccessor bw = PropertyAccessorFactory.forDirectFieldAccess(getRequestContext());
            HttpServletRequest request = (HttpServletRequest) bw.getPropertyValue("request");
            bean = request.getAttribute(beanName);
        }
        return bean;
    }

    private Map<Class<? extends Annotation>, ConstraintDescriptor<?>> constrainteByAnnotationType(
            PropertyDescriptor propertyDescriptor) {
        Map<Class<? extends Annotation>, ConstraintDescriptor<?>> annotationMap = new HashMap<Class<? extends Annotation>, ConstraintDescriptor<?>>();
        Set<ConstraintDescriptor<?>> constraintDescriptors = propertyDescriptor.getConstraintDescriptors();
        for (ConstraintDescriptor<?> constraintDescriptor : constraintDescriptors) {
            annotationMap.put(constraintDescriptor.getAnnotation().annotationType(), constraintDescriptor);
        }
        return annotationMap;
    }

    /**
     * @return PropertyDescriptor may be null when JavaBean do not have any Bean Validation
     *         annotations.
     */
    private PropertyDescriptor getPropertyDescriptor() throws JspException {
        String path = getBindStatus().getPath();
        int dotPos = path.indexOf('.');
        if (dotPos == -1) {
            return null;
        }
        String beanName = path.substring(0, dotPos);
        String expression = path.substring(dotPos + 1);

        Map<String, Object> model = getRequestContext().getModel();
        Object bean = getBean(beanName, model);

        Validator validator = getRequestContext().getWebApplicationContext().getBean(Validator.class);
        BeanDescriptor constraints = validator.getConstraintsForClass(bean.getClass());
        return constraints.getConstraintsForProperty(expression);
    }

    @SuppressWarnings("unchecked")
    private <T extends Annotation> T getAnnotation(Class<T> annotationClass) {
        return (T) annotations.get(annotationClass).getAnnotation();
    }
}
```

This class can be reused and adapted to your needs.

## Unit tests

The [`TestHtml5InputTag`](https://github.com/arey/spring-mvc-toolkit/blob/spring-mvc-toolkit-reactor-0.1/spring-mvc-toolkit/src/test/java/com/javaetmoi/core/mvc/tag/TestHtml5InputTag.java) class unit tests each of the Bean Validation annotations supported by the tag.
As an example, here is the method testing the HTML generated from the _@Size_ annotation:

```java
@Test
public void writeMaxLengthFromSizeMaxConstraint() throws JspException {
    inputTag.setPath("pet.name");
    Map<String, Object> model = new HashMap<String, Object>();
    Pet pet = new Pet();
    pet.name = "Medor";
    model.put("pet", pet);
    pageContext = createAndPopulatePageContext(model);
    inputTag.setPageContext(pageContext);

    inputTag.doStartTag();

    assertNotNull(writer.toString());
    assertEquals(
            "<input id=\"name\" name=\"name\" type=\"text\" value=\"Medor\" maxlength=\"40\"/>", writer.toString());
}
```

## Manual integration of the tag

To use this class in a Spring MVC application, you need to declare the corresponding tag in a TLD file,
which will be parsed by the web container when it starts.
This descriptor must be located in the _WEB-INF\\tld_ directory (for a WAR) or _META-INF\\tld_ (for a JAR).

The tag description is exactly the same as that of the Spring MVC input tag declared in the [META-INF/spring-form.tld](https://github.com/spring-projects/spring-framework/blob/v4.0.6.RELEASE/spring-webmvc/src/main/resources/META-INF/spring-form.tld) descriptor
of the spring-webmvc module. Only the implementation changes.

## Ready-to-use taglib

To make this tag easier to integrate, the [**spring-mvc-toolkit open source project**](https://github.com/arey/spring-mvc-toolkit/tree/master/spring-mvc-toolkit) provides
a [taglib](https://github.com/arey/spring-mvc-toolkit/blob/spring-mvc-toolkit-reactor-0.1/spring-mvc-toolkit/src/main/resources/META-INF/tld/javaetmoi-mvc.tld). The taglib URI is `http://javaetmoi.com/core/spring-mvc`.

To use it in an existing application, you need to add the following Maven dependency:

```xhtml
<dependency>
     <groupId>com.javaetmoi.core</groupId>
     <artifactId>spring-mvc-toolkit</artifactId>
     <version>0.1</version>
</dependency>
```

When you run `mvn clean install`, the JAR will be downloaded from [Maven Central](https://repo1.maven.org/maven2/com/javaetmoi/core/spring-mvc-toolkit/).

## Demo

The [spring-mvc-toolkit project](https://github.com/arey/spring-mvc-toolkit) comes with a [**demo application**](https://github.com/arey/spring-mvc-toolkit/tree/master/spring-mvc-toolkit-demo)
that puts the various features offered by the project to work.
The [**htmlvalidation.jsp page**](https://github.com/arey/spring-mvc-toolkit/blob/master/spring-mvc-toolkit-demo/src/main/webapp/WEB-INF/pages/htmlvalidation.jsp) shows how to use the `Html5InputTag` tag. Notice that no JavaScript code is used.
To make the behavior consistent across all browsers, 2 CSS styles are applied to the _:valid_ and _:invalid_ pseudo-classes
to display icons on the right of the input field.

In the [pom.xml](https://github.com/arey/spring-mvc-toolkit/blob/spring-mvc-toolkit-reactor-0.1/spring-mvc-toolkit-demo/pom.xml) of this demo web application, the Jetty plugin for Maven is preconfigured.

Here are the steps to follow to test the page:

1. Get the code hosted on GitHub:

   ```sh
   git clone https://github.com/arey/spring-mvc-toolkit.git
   ```
1. Build the project with Maven:

   ```sh
   cd spring-mvc-toolkit
   mvn clean install
   ```
1. Start Jetty

   ```sh
   cd spring-mvc-toolkit-demo
   mvn jetty:run-war
   ```
1. Open the tag's test page from your Browser:
   [http://localhost:8080/htmlvalidation](http://localhost:8080/htmlvalidation)

## Conclusion

This article has shown how to extend the Spring MVC JSP tags to add the client-side validation brought by HTML 5.
The enrichment of the HTML generated by the tags is based on the Bean Validation constraints.

To date, the [`Html5InputTag`](https://github.com/arey/spring-mvc-toolkit/blob/spring-mvc-toolkit-reactor-0.1/spring-mvc-toolkit/src/main/java/com/javaetmoi/core/mvc/tag/Html5InputTag.java) class supports 4 Bean Validation annotations (_@Min, @Max_, _@NotNull_ and _@Size_)
and 3 annotations specific to Hibernate Validator (_@Email_, _@NotEmpty_ and _@URL_).
Support for other annotations could be added. The `@Pattern` annotation, for example, could generate the `pattern` attribute,
which accepts a regular expression. The difficulty lies in adapting a Java regex into a JavaScript regex,
[which the GWT team has done in the opposite direction](https://gwt.googlesource.com/gwt/+/release/2.6/user/src/com/google/gwt/regexp/shared/RegExp.java).
Support for Bean Validation groups could also be added.
Finally, what was applied here to the `InputTag` class can also be applied, on a smaller scale, to the `TextareaTag` class.

References:

1. [HTML5 Form Validation Examples](http://www.the-art-of-web.com/html/html5-form-validation/)
1. [Formulaires HTML5 : placeholder, required, pattern et validation](http://www.alsacreations.com/tuto/lire/1391-formulaire-html5-placeholder-required-pattern.html)
   (HTML5 forms: placeholder, required, pattern and validation)
1. [GWT's RegExp.java class](https://gwt.googlesource.com/gwt/+/release/2.6/user/src/com/google/gwt/regexp/shared/RegExp.java)
