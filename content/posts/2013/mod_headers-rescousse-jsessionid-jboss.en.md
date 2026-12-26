---
author: Antoine Rey
categories:
  - experience-report
date: "2013-05-23T18:45:16+00:00"
toc: true
thumbnail: /logo/logo-jboss.svg
summary: |-
  While migrating some fifty web applications from Websphere to **JBoss 5.1 EAP**, we ran into a security problem
  brought to light by the pre-production infrastructure: the firewall systematically blocked any request containing a **jsessionid** in the **URL**.
  Changing the firewall rules to let this type of request through would have introduced a security hole exploitable by web session hijacking.
  This vulnerability was in fact also revealed to us, in parallel, by the security audit tool [IBM AppScan](http://www-03.ibm.com/software/products/us/en/appscan/).
  This post recalls the origin of the problem and describes the solution we used to fix it as quickly as possible.
tags:
  - apache
  - jboss
  - servlet
  - tomcat
title: Mod_headers to the rescue of the jsessionid
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/05/mod-headers-to-the-rescue-of-the-jsessionid/

---
![JBoss logo:right](/logo/logo-jboss.svg)While migrating some fifty web applications from Websphere to **JBoss 5.1 EAP**, we ran into a security problem
brought to light by the pre-production infrastructure: the firewall systematically blocked any request containing a `jsessionid` in the URL.
Changing the firewall rules to let this type of request through would have introduced a security hole exploitable by web session hijacking.
This vulnerability was in fact also revealed to us, in parallel, by the security audit tool [IBM AppScan](http://www-03.ibm.com/software/products/us/en/appscan/).
This post recalls the origin of the problem and describes the solution we used to fix it as quickly as possible.

## Description of the problem

The HTTP requests blocked by the firewall at the entrance to the DMZ have the following format:

```apache
GET http://www.monappli.com/index.faces;jsessionid=4A3D4C11876FC7B22F98B0E14287BC8E.monappliServer01
```

These requests are sent back by the browser the first time a user tries to access one of the pages of a web application,
that is, when no web session has been created yet.

A closer analysis shows that these requests are issued by the browser following a 302 redirect requested by the security framework used on the application side.
The initial request that triggered the redirect looks like this:

```apache
POST http://www.monappli.com/index.faces + single-use authentication token
```

And here is an example of the web server's response:

```apache
HTTP/1.1 302 Found
Date: Wed, 22 May 2013 19:32:24 GMT
X-Powered-By: Servlet 2.5; JBoss-5.0/JBossWeb-2.1
Location: http://www.monappli.com/index.faces;jsessionid=4A3D4C11876FC7B22F98B0E14287BC8E.monappliServer01
Content-Type: text/plain
```

## The origins

Adding the ```;jsessionid=xxx``` is an initiative of the web container, taken when the `HttpServletResponse::encodeRedirectURL` method is called.
Although it may look like a bug, this behavior is an integral part of the **Servlet API**.
Indeed, when a new session is created, the server does not know whether the client supports cookies and has enabled them.
It therefore generates a `JSESSIONID` cookie specifying the `jsessionid` and rewrites this `jsessionid` into the URL.
When the client issues a second request, the server checks whether the cookie is present. Two scenarios are then possible:

1. When the server detects the JSESSIONID cookie in the request, it disables URL rewriting with `jsessionid`s.
1. When the `JSESSIONID` cookie is not sent but the request URL contains a `jsessionid`, the server keeps rewriting every URL by appending the `jsessionid`.
   This behavior applies throughout the whole browsing session.

Although it started out with good intentions, at a time when not all browsers supported cookies, this session tracking mechanism
now causes more problems than it solves: search engine indexing, URLs stored in proxy caches, unbalanced clusters...
As it had become useless, IBM has disabled it by default since at least version 5 of its Websphere application server.
That is why we had never encountered this problem until then.
Redhat JBoss took longer to become aware of this jsessionid issue, [referenced in its bug tracker](https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2012-4529).

## Solutions

To counter this problem, [several solutions exist](http://fr.softuses.com/125807).
Some of them do not fit the constraints of our environments:

- As JBossWeb 2.1 is based on version 6.0.15 of Tomcat, it is not possible to use
  the [disableURLRewriting attribute of context.xml](http://tomcat.apache.org/tomcat-6.0-doc/config/context.html#Common_Attributes) introduced in Tomcat 6.0.30
- Forcing the [`SessionTrackingMode`](http://docs.oracle.com/javaee/6/api/javax/servlet/SessionTrackingMode.html) to `COOKIE`
  in the `web.xml` is only possible on a Servlet 3.0 container (e.g. JBoss 6 EAP).

Other solutions require modifying, releasing and then redelivering all of the web applications:

- The [solution proposed by RedHat](https://access.redhat.com/knowledge/solutions/16169), which consists of writing a JEE servlet filter
  similar to the [JsessionIdRemoveFilter of the Seam framework](https://jira.jboss.org/jira/browse/JBSEAM-3018), and whose source code is given on
  [page 44 of the JBoss EAP 5 administration guide](https://access.redhat.com/site/documentation/en-US/JBoss_Enterprise_Application_Platform/5/pdf/Administration_And_Configuration_Guide/JBoss_Enterprise_Application_Platform-5-Administration_And_Configuration_Guide-en-US.pdf).
- Setting up the [Tuckey UrlRewriterFilter](http://www.tuckey.org/urlrewrite/) in the `web.xml` and configuring the associated `urlrewrite.xml` file

The solution we finally chose consists of using the [mod\_headers](http://httpd.apache.org/docs/2.2/mod/mod_headers.html) module
of the **Apache 2.2** **server** sitting in front of the JBoss servers.
Whereas [mod\_rewrite](http://httpd.apache.org/docs/2.2/fr/mod/mod_rewrite.html) can only act on HTTP requests,
mod\_headers can **modify the headers of HTTP responses**.
All Location headers containing a `;jsessionid=` are rewritten without the `;jsessionid=`

To do this, the mod\_headers module was enabled in the Apache configuration file `httpd.conf`:

```apache
LoadModule headers_module modules/mod_headers.so
```

The following line was then added to the virtual host configuration file `vhost.conf`:

```apache
Header edit Location ^(.*);jsessionid=[^?#]*(.*)$ $1$2
```

Once re-encoded by mod\_headers, the previous response becomes:

```apache
HTTP/1.1 302 Found
Date: Wed, 22 May 2013 19:35:38 GMT
X-Powered-By: Servlet 2.5; JBoss-5.0/JBossWeb-2.1
Location: http://www.monappli.com/index.faces
Content-Type: text/plain
```

The redirect GET http://www.monappli.com/index.faces is no longer blocked by the firewall.

## Conclusion

Quick to deploy, this workaround took care of most of the applications.
For a handful of them, adding the servlet filter was necessary because no redirect was performed on the first access to the application.
The HTML page rendered on the server side directly contained links including the infamous jsessionid,
as the `HttpServletResponse::encodeUrl` method was called by the various tags placed on the page.
