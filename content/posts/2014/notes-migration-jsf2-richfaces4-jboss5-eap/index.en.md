---
author: Antoine Rey
categories:
  - experience-report
date: "2014-06-28T16:19:58+00:00"
toc: true
thumbnail: 2014-07-jsf2-richfaces4-dans-jboss5-richfaces-logo.png
usePageBundles: true
summary: |-
  In early 2014, I studied the technical feasibility of a **migration** from **JSF 1.2** **\+ Richfaces 3.3** **to JSF 2.1 + Richfaces 4.3**
  without changing application servers.
  As our [JBoss 5.1 EAP](https://access.redhat.com/site/articles/112673#EAP_5) server is **Java EE 5** certified, the first difficulty was
  to **uninstall the [Mojarra](https://javaserverfaces.java.net/) implementation of JSF 1.2 embedded in JBoss**.
  This operation is the prerequisite for installing the JSF version of your choice.
  The only constraint on that version will then be compatibility with the **Servlet 2.5** engine on which JBoss Web is based.
  More conventionally, the second difficulty was to **upgrade the JSF and Richfaces versions** of an existing application.
  I stopped my study after migrating the first screen of this application.
  Having kept a few notes, I thought they might interest some of you.
  This post starts by explaining how to **uninstall JSF 1.2**, continues with the deployment of the **Richfaces 4.3.5 Showcase** in JBoss 5.1 EAP
  and ends by sharing my **migration notes**.
tags:
  - jboss
  - jsf
  - richfaces
title: Notes on migrating to JSF 2 and Richfaces 4
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/06/notes-on-migrating-to-jsf-2-and-richfaces-4/

---
[![JBoss Richfaces Logo:right](2014-07-jsf2-richfaces4-dans-jboss5-richfaces-logo.png)](2014-07-jsf2-richfaces4-dans-jboss5-richfaces-logo.png)
In early 2014, I studied the technical feasibility of a **migration** from **JSF 1.2** **\+ Richfaces 3.3** **to JSF 2.1 + Richfaces 4.3**
without changing application servers.
As our [JBoss 5.1 EAP](https://access.redhat.com/site/articles/112673#EAP_5) server is **Java EE 5** certified, the first difficulty was
to **uninstall the [Mojarra](https://javaserverfaces.java.net/) implementation of JSF 1.2 embedded in JBoss**.
This operation is the prerequisite for installing the JSF version of your choice.
The only constraint on that version will then be compatibility with the **Servlet 2.5** engine on which JBoss Web is based.
More conventionally, the second difficulty was to **upgrade the JSF and Richfaces versions** of an existing application.
I stopped my study after migrating the first screen of this application.
Having kept a few notes, I thought they might interest some of you.
This post starts by explaining how to **uninstall JSF 1.2**, continues with the deployment of the **Richfaces 4.3.5 Showcase** in JBoss 5.1 EAP
and ends by sharing my **migration notes**.

## Uninstalling JSF 1.2

The [RedHat knowledge base](https://access.redhat.com/site/solutions/17236) describes the procedure to follow.
It warns that RedHat support does not apply to JSF versions added outside an EAP distribution.

1. **Remove the JSF JARs**

Remove the _jsf-impl.jar_, _jsf-api.jar_ and _jboss-faces.jar_ JARs from the _deploy/jbossweb.sar/jsf-libs_ directory.

2. **Remove the JSF configuration from JBoss**

Disabling JSF in JBoss involves removing the following 4 blocks of XML lines from the _deployers/jbossweb.deployer/web.xml_ file:

```xhtml
<context-param>
     <param-name>com.sun.faces.injectionProvider</param-name>
     <param-value>org.jboss.web.jsf.integration.injection.JBossDelegatingInjectionProvider</param-value>
</context-param>
```

```xhtml
<listener>
    <listener-class>org.jboss.web.jsf.integration.config.JBossJSFConfigureListener</listener-class>
</listener>
```

```xhtml
<listener>
    <listener-class>com.sun.faces.application.WebappLifecycleListener</listener-class>
</listener>
```

```xhtml
<init-param>
         <description>JSF standard tlds</description>
         <param-name>tagLibJar0</param-name>
         <param-value>jsf-libs/jsf-impl.jar</param-value>
</init-param>
```

The last operation consists of removing the following line from the _deploy/jbossweb.sar/META-INF/jboss-structure.xml_ file:
`<path name="jsf-libs" suffixes=".jar" />`

To guard against any syntax error, start JBoss with nothing deployed.

## Deploying a JSF 2 application

To validate the deployment of a JSF 2 / Richfaces 4 application, the natural candidate was
[**JBoss's Richfaces Showcase demo application**](http://showcase.richfaces.org/).
Only the few components using the asynchronous features of Servlet 3.0 will not be available. The version used is 4.3.5, released in early 2014.
Freely available on the JBoss website, the
[richfaces-4.3.5.Final.zip](http://downloads.jboss.org/richfaces/releases/4.3.X/4.3.5.Final/richfaces-4.3.5.Final.zip) archive
gives access to the source code of Richfaces and its Showcase.
Located in the _examples\\richfaces-showcase_ subdirectory, the WAR of the web application can be built with maven.
Several maven profiles are configured in the _pom.xml_. Some of them let you choose the JSF implementation (Myfaces or Sun RI/Mojarra).
Others build the WAR for the target application server: Tomcat 6, JBoss AS 7 and 7.1, or a Java EE 6 certified server.
The last ones let you deploy it on the OpenShift and Google App Engine PaaS platforms.
There is no profile for JBoss 5.1 EAP. The profile closest to our JBoss 5.1 EAP is the one for Tomcat 6.
This profile is the one activated by default when running _mvn clean install_.

A few adaptations to the _pom.xml_ are necessary so that the WAR generated by maven can be deployed in JBoss 5.1 EAP:

**1\. Remove the dependencies on Hibernate**

The following 4 dependencies can be removed because JBoss ships its own versions of Hibernate 3.3.
Note that the showcase is backward compatible with Hibernate 3.3 and JPA 1:

- hibernate-commons-annotations-4.0.1.Final.jar
- hibernate-core-4.0.0.Final.jar
- hibernate-entitymanager-4.0.0.Final.jar
- hibernate-jpa-2.0-api-1.0.1.Final.jar

In the _src/main/resources-tomcat/META-INF/persistence.xml_ file, the following declaration must be removed:
`<provider>org.hibernate.ejb.HibernatePersistence</provider>`

**2\. Adapt the deployment descriptors to JBoss 5**

The tomcat6 deployment descriptors were adapted, in particular the _src/main/webapp-tomcat/WEB-INF/web.xml_ file.
First change: its namespace references the Servlet 2.5 API:

```xhtml
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"  xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" id="richfaces-showcase"  version="2.5">
```

As for the asynchronous request feature, the `<async-supported>` tag of the `PushFilter` filter must be removed.

Since JSF is now embedded in the lib directory of the war, adding the `ConfigureListener` is necessary:

```xhtml
<listener>
        <listener-class>com.sun.faces.config.ConfigureListener</listener-class>
</listener>
```

Finally, since CDI is not managed by the JEE container, the `BeanManager` resource must be removed.

Once deployed in JBoss, the RichFaces showcase is available at this URL:
[http://localhost:8080/richfaces-showcase-tomcat6/](http://localhost:8080/richfaces-showcase-tomcat6/)
[![Richfaces Showcase Screenshot](2014-07-jsf2-richfaces4-dans-jboss5-screenshot.png)](2014-07-jsf2-richfaces4-dans-jboss5-screenshot.png)

The startup logs of the JBoss server and of the application clearly show that JSF 2 and Richfaces 4 are used:

```apache
20:51:53,781 INFO  [ServerImpl] Starting JBoss (Microcontainer)...
20:51:53,782 INFO  [ServerImpl] Release ID: JBoss [EAP] 5.1.1 (build: SVNTag=JBPAPP_5_1_1 date=201105171607)
20:51:53,782 INFO  [ServerImpl] Home Dir: D:\jboss-eap-5.1\jboss-as
20:51:56,080 INFO  [ServerInfo] Java version: 1.6.0_31,Sun Microsystems Inc.
20:51:56,081 INFO  [ServerInfo] Java Runtime: Java(TM) SE Runtime Environment (build 1.6.0_31-b05)
20:51:56,081 INFO  [ServerInfo] Java VM: Java HotSpot(TM) 64-Bit Server VM 20.6-b01,Sun Microsystems Inc.
20:51:56,081 INFO  [ServerInfo] VM arguments: -Dprogram.name=JBossTools: JBoss EAP 5.x Runtime -Xms256m -Xmx768m -XX:MaxPermSize=256m -Dsun.rmi.dgc.client.gcInterval=3600000 -Dsun.rmi.dgc.server.gcInterval=3600000 -Djava.endorsed.dirs=D:\jboss-eap-5.1\jboss-as\lib\endorsed -Dfile.encoding=ISO-8859-1
20:52:15,315 INFO  [AjpProtocol] Initializing Coyote AJP/1.3 on ajp-localhost%2F127.0.0.1-8009
20:52:15,332 INFO  [StandardService] Démarrage du service jboss.web
20:52:15,334 INFO  [StandardEngine] Starting Servlet Engine: JBoss Web/2.1.11.GA
20:52:15,377 INFO  [Catalina] Server startup in 62 ms
20:52:18,375 INFO  [PersistenceUnitDeployment] Starting persistence unit persistence.unit:unitName=#richfaces-showcase
20:52:18,455 INFO  [Version] Hibernate Annotations 3.4.0.GA_CP01
20:52:18,466 INFO  [Environment] Hibernate 3.3.2.GA_CP04
20:52:18,593 INFO  [Version] Hibernate EntityManager [WORKING]
20:52:18,620 INFO  [Ejb3Configuration] Processing PersistenceUnitInfo [name: richfaces-showcase ...]
20:52:18,688 WARN  [Ejb3Configuration] Persistence provider caller does not implement the EJB3 spec correctly. PersistenceUnitInfo.getNewTempClassLoader() is null.
20:52:18,755 INFO  [AnnotationBinder] Binding entity from annotated class: org.richfaces.demo.arrangeablemodel.Person
20:52:18,950 INFO  [SettingsFactory] JDBC driver: HSQL Database Engine Driver, version: 1.8.0
20:52:18,979 INFO  [Dialect] Using dialect: org.hibernate.dialect.HSQLDialect
20:52:19,030 INFO  [Version] Hibernate Validator 3.1.0.GA
20:52:19,270 INFO  [TomcatDeployment] deploy, ctxPath=/richfaces-showcase
20:52:19,440 INFO  [Version] WELD-000900 1.1.4 (Final)
20:52:19,534 INFO  [config] Initialisation de Mojarra 2.1.19 ( 20130213-1512 https://svn.java.net/svn/mojarra~svn/tags/2.1.19@11614) pour le contexte «/richfaces-showcase»
20:52:24,347 INFO  [application] JSF1048 : Présence d?annotations PostConstruct/PreDestroy  Les méthodes de beans gérés marquées avec ces annotations auront des annotations dites traitées.
20:52:30,174 INFO  [Application] RichFaces Core Implementation by JBoss by Red Hat, version 4.3.5.Final
20:52:30,217 INFO  [Application] Startup initialization of PushContext
20:52:30,232 WARNING [Application] JMS API was found on the classpath; if you want to enable RichFaces Push JMS integration, set context-param 'org.richfaces.push.jms.enabled' in web.xml
20:52:30,292 INFO  [AnnotationBinder] Binding entity from annotated class: org.richfaces.demo.arrangeablemodel.Person
20:52:30,292 INFO  [EntityBinder] Bind entity org.richfaces.demo.arrangeablemodel.Person on table Person
20:52:30,298 INFO  [HibernateSearchEventListenerRegister] Unable to find org.hibernate.search.event.FullTextIndexEventListener on the classpath. Hibernate Search is not enabled.
20:52:30,299 INFO  [NamingHelper] JNDI InitialContext properties:{}
20:52:30,517 INFO  [Bootstrap] WELD-000101 Transactional services not available. Injection of @Inject UserTransaction not available. Transactional observers will be invoked synchronously.
20:52:30,855 INFO  [Tomcat6Container] Tomcat 6 detected, CDI injection will be available in Servlets and Filters. Injection into Listeners is not supported
20:52:31,392 WARNING [Webapp] PushFilter has been deprecated, you should use PushServlet instead
20:52:31,446 INFO  [ProfileServiceBootstrap] Loading profile: ProfileKey@1b83ee9a[domain=default, server=default, name=jsf2]
20:52:31,454 INFO  [Http11Protocol] D?marrage de Coyote HTTP/1.1 sur http-localhost%2F127.0.0.1-8080
20:52:31,478 INFO  [AjpProtocol] Starting Coyote AJP/1.3 on ajp-localhost%2F127.0.0.1-8009
20:52:31,487 INFO  [ServerImpl] JBoss (Microcontainer) [5.1.1 (build: SVNTag=JBPAPP_5_1_1 date=201105171607)] Started in 37s:701ms

```

## Migrating to JSF 2 and Richfaces 4

Migrating an application developed with Richfaces 3 to Richfaces 4 is far from painless.
Besides the JSF version upgrade, it is the move to Richfaces 4 that takes the most effort.
Indeed, this major version is not backward compatible with the previous one. Many changes were made:

- Reduction of the **Ajax4Jsf** code in favor of the Ajax support introduced in JSF 2
- **Renaming** of classes, packages, tags and parameters
- **Removal of Richfaces tags**

To make the developer's work easier, JBoss provides a
[Migration guide from Richfaces 3 to Richfaces 4](https://community.jboss.org/wiki/RichFacesMigrationGuide33x-4xMigration).
And to complement it, here are my working notes:

**Richfaces migration**

1. Removing the _org.ajax4jsf.VIEW\_HANDLERS_ context parameter requires reimplementing the `ParameterizedFaceletViewHandler` class
1. The _org.richfaces.renderkit.html.HtmlRichMessageRenderer_ class is renamed to `HtmlMessageRenderer`
1. [A4JSF's `AjaxContext` class has disappeared](https://community.jboss.org/wiki/ProgrammaticControlOfPartialProcessingInRichFaces4).
   You need to use the JSF2 API `context.getPartialViewContext().isAjaxRequest()` to find out whether the http request is an Ajax request.
   The code `ajaxContext.getAjaxSingleClientId()` is migrated to `context.getPartialViewContext().getExecuteIds().size() == 1`
1. [Remove the declaration of the _org.ajax4jsf.Filter_ filter from the _web.xml_, as it is no longer needed in RichFaces 4.](http://stackoverflow.com/questions/8448427/configuring-for-richfaces-java-lang-classnotfoundexception-org-ajax4jsf-filter)
1. [InternetResourceBuilder and InternetResource classes not found](http://stackoverflow.com/questions/20218396/richfaces-3-to-4-migration-internetresourcebuilder/):
   DEFAULT\_EXPIRE constant redefined to 1 day.
1. [The `<a4j:loadScript>` and `<a4j:loadStyle>` components were removed from RichFaces 4](http://stackoverflow.com/questions/8154232/richfaces-4-replacement-for-a4jloadscript).
   The native JSF 2 tags h:outputStylesheet and h:outputScript must be used
1. [Replace the `<a4j:loadBundle>` tag with `<f:loadBundle>`](https://community.jboss.org/thread/166111?tstart=0)
1. To avoid a _javax.faces.FacesException: No enum const class org.richfaces.component.JQueryTiming.onload_,
   the declaration `<rich:jQuery timing="onload" selector="document" query="loadMyCombo()"/>` must be corrected with the _timing="domready"_ attribute.
1. [Rename the Richfaces JavaScript object to RichFaces.](http://stackoverflow.com/questions/10403889/richfaces-is-not-defined-javascript-error)

**Migration of the RichFaces components**

1. Read the [component migration guide](https://community.jboss.org/wiki/RichFacesMigrationGuide33x-4xMigration-ComponentsMigration-RichPanelOutputComponents).
1. Migrate `<rich:modalPanel>` to `<rich:popupPanel>`
1. `<rich:spacer>` tag removed. No equivalent.
   [A custom tag has to be created](https://community.jboss.org/wiki/SpacerImplementationForJSF2OrRichFaces4).
1. Migrate the `<rich:simpleTogglePanel>` tag to `<rich:collapsiblePanel>`
1. `<a4j:include>` tag replaced by `<ui:include>` \+ `viewId` parameter changed to `src`
1. `<a4j:form>` tag replaced by `<h:form>`
1. `<a4j:support>` tag replaced by `<a4j:ajax>`
1. `<rich:toolTip>` tag replaced by `<rich:tooltip>`
1. [`<rich:suggestionbox>` tag of the snippets to be migrated to autocomplete](https://community.jboss.org/message/568610).
1. JavaScript event names to be renamed. Example of the error message if you forget:
   _`<a4j:ajax>` onclickevent is not supported for the HtmlSelectOneRadio_
    1. `HtmlSelectOneRadio`: event="onclick" to be changed to "click"
    1. `HtmlSelectOneMenu`: event="onchange" to be changed to "change"
    1. `HtmlInputText`: event="onchange" to be changed to "change"
    1. `UICalendar`: event="onchanged" to be changed to "change"

**Facelets migration**

1. Facelets is now included in the JSF 2 API and in the JSF RI Mojarra 2 implementation
   (_jsf-impl-2.1.19-jbossorg-1.jar_ and _jboss-jsf-api\_2.1\_spec-2.1.19.1.Final.jar_)
1. _com.sun.facelets_ package split in 2: _javax.faces.view.facelets_ for the API and _com.sun.faces.facelets_ for the implementation
1. _com.sun.facelets.impl.ResourceResolver_ class relocated to _javax.faces.view.facelets.ResourceResolver_
1. Remove the `<param-name>org.ajax4jsf.VIEW_HANDLERS</param-name>` parameter from the _web.xml_
1. Rename the following variables in the _web.xml_:

   1. facelets.SKIP\_COMMENTS to javax.faces.FACELETS\_SKIP\_COMMENTS
   1. facelets.LIBRARIES to javax.faces.FACELETS\_LIBRARIES

**Apache Tomahawk migration**

1. Use the MyFaces Tomahawk 1.1.14 for JSF 2.0 version.
1. The tomahawk artifact changes to tomahawk20

   ```xml
   <dependency>
     <groupId>org.apache.myfaces.tomahawk</groupId>
     <artifactId>tomahawk20</artifactId>
     <version>1.1.14</version>
   </dependency>
   ```

**JSF 2 migration**

1. The .jspx extension of pages no longer works => handled by Tomcat's JSP engine. Switch to xhtml + removal of the JSF conf
1. JSF 1's _com.sun.faces.application.ConfigNavigationCase_ class to be replaced:

   1. Use of the _javax.faces.application.NavigationCase_ class introduced in JSF 2.
   1. The constructor takes 3 new parameters: `condition`, `includeViewParams` and `parameters`
   1. The `getToViewId` method now takes a `FacesContext` as a parameter => requires calling `FacesContext.getCurrentInstance()`
1. [Replace the HTML `<head>` with JSF 2's `<h:head>`](http://forum.primefaces.org/viewtopic.php?f=3&t=1721),
   otherwise you get the JSF error stating that one or more resources have the target of "body",
   but no "body" component has been defined within the view.

## Conclusion

In the space of 2 days, I managed to start my application and then partially migrate a first screen, all without changing application servers.
I estimated that migrating an entire application with about twenty screens would take 30 days of development.
For applications with many screens, in order to reduce costs and human errors,
**automating the recurring migration tasks could be worthwhile**. It is a pity that JBoss does not offer such a tool.

References:

- [RichFaces Migration Guide. 3.3.x - 4.x Migration](https://community.jboss.org/wiki/RichFacesMigrationGuide33x-4xMigration)
- [RichFaces 3.3 - > 4.x migration guide. Unleashed](https://community.jboss.org/wiki/RichFaces33-4xMigrationGuideUnleashed)
- [Write a JSF 2 custom EL resolver](http://www.java-tutorial.ch/java-server-faces/write-a-jsf-2-custom-el-resolver)
- [For JSF 2.0, How to Enable EL 2.2 on Tomcat 6](http://www.javaplex.com/for-jsf-2-how-to-enable-el-2-2-on-tomcat-6/)
- [JSF 2 Configuration parameters](http://www.java-tutorial.ch/java-server-faces/jsf-2-configuration-parameters)
- [What's New in JSF 2?](http://andyschwartz.wordpress.com/2009/07/31/whats-new-in-jsf-2/)
- [Richfaces 4.X Sandbox Components](https://community.jboss.org/wiki/4XSandboxComponents)
