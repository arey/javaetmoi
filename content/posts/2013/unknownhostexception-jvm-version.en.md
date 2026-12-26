---
author: Antoine Rey
categories:
  - experience-report
date: "2013-01-27T18:29:58+00:00"
toc: true
thumbnail: /logo/logo-java-duke-small.png
summary: |-
  After a previous post recounting a bug related to the version of the Oracle driver being used,
  here is a new post about a **bug** related, this time, to the **version of the JVM being used**.
  This bug came to light very late in the development cycle of the Java application at fault.
  Indeed, with the acceptance test sign-off in the bag, the load tests run with JMeter on the pre-production environment had not revealed anything.
  Only the robustness tests alerted us to a mysterious **_java.net.UnknownHostException_**
  occurring 4 to 5 minutes after the deliberate shutdown of a third-party application.
tags:
  - bug
  - jvm
title: A most mysterious UnknownHostException
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/01/a-mysterious-unknownhostexception/

---
![Java logo:right](/logo/logo-java-duke-small.png)After a previous post recounting a bug related to the version of the Oracle driver being used,
here is a new post about a **bug** related, this time, to the **version of the JVM being used**.
This bug came to light very late in the development cycle of the Java application at fault.
Indeed, with the acceptance test sign-off in the bag, the load tests run with JMeter on the pre-production environment had not revealed anything.
Only the robustness tests alerted us to a mysterious **_java.net.UnknownHostException_**
occurring 4 to 5 minutes after the deliberate shutdown of a third-party application.

## **The symptoms**

Technically, the application under test consumes various SOAP web services. The Apache CXF framework is used as the SOAP client.
Developed in **Java 6**, the application is deployed on a JBoss application server.
When the third-party application exposing the web services is shut down, the client can no longer connect to it.
As expected, a `java.net.SocketException` is thrown. So far, everything is normal.
However, after several minutes of downtime, the `SocketException` turns into an `UnknownHostException`. And that is where our questions begin.
Indeed, an `UnknownHostException` is normally thrown when the IP address of a host could not be resolved.
Yet, until this error, the IP address had been resolved successfully.
Here is the stack trace we observed:

```java
Caused by: java.net.UnknownHostException: www.monappli.fr
at java.net.PlainSocketImpl.connect(PlainSocketImpl.java:177)
at java.net.SocksSocketImpl.connect(SocksSocketImpl.java:366)
at java.net.Socket.connect(Socket.java:525)
at sun.net.NetworkClient.doConnect(NetworkClient.java:158)
at sun.net.www.http.HttpClient.openServer(HttpClient.java:394)
at sun.net.www.http.HttpClient.openServer(HttpClient.java:529)
at sun.net.www.http.HttpClient.<init>(HttpClient.java:233)
at sun.net.www.http.HttpClient.New(HttpClient.java:306)
at sun.net.www.http.HttpClient.New(HttpClient.java:323)
at sun.net.www.protocol.http.HttpURLConnection.getNewHttpClient(HttpURLConnection.java:860)
at sun.net.www.protocol.http.HttpURLConnection.plainConnect(HttpURLConnection.java:801)
at sun.net.www.protocol.http.HttpURLConnection.connect(HttpURLConnection.java:726)
at sun.net.www.protocol.http.HttpURLConnection.getOutputStream(HttpURLConnection.java:904)
at org.apache.cxf.transport.http.HTTPConduit$WrappedOutputStream.handleHeadersTrustCaching(HTTPConduit.java:1375)
at org.apache.cxf.transport.http.HTTPConduit$WrappedOutputStream.onFirstWrite(HTTPConduit.java:1317)
at org.apache.cxf.io.AbstractWrappedOutputStream.write(AbstractWrappedOutputStream.java:42)
at org.apache.cxf.io.AbstractThresholdOutputStream.write(AbstractThresholdOutputStream.java:69)
at org.apache.cxf.transport.http.HTTPConduit$WrappedOutputStream.close(HTTPConduit.java:1395)
... 34 more
```

According to the source code, the exception is thrown by the `PlainSocketImpl` class when the IP address of the host could not be resolved.

Although not understood, this problem could have been acceptable had it been limited to running in degraded mode.
Unfortunately, several weeks after going live ahead of schedule, the problem reappeared at random moments and,
more seriously still, without any service interruption of the third-party application.

## **The investigation**

Several leads were then considered: network outages,
[use of IP V6](http://www.unitask.com/oracledaily/2012/10/04/missing-ipv6-address-for-local-network-interfaces-causes-service-timeout/),
a problem accessing the DNS servers, an overzealous firewall, a DNS cache problem on the server side as well as on the JVM side, an application bug...
Possible DNS or firewall problems were quickly ruled out by the systems engineering team.

Ruling out an application bug, we wrote the Java program below, which allowed us to reproduce the `UnknownHostException` every time.
Basic as it is, this program reads in a loop the 1st line of one of the WSDLs exposed by the third-party application.
Barely two minutes after launching it, `UnknownHostException`s were popping up all over the place.

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.URL;
import java.net.URLConnection;
import java.net.UnknownHostException;

public class TestUrlConnection {

    public static void main(String... args) throws Exception {

        final URL url = new URL("http://www.monappli.fr/ws/MonWebService/v1_0?wsdl");

        for (long i = 0; i < 10000000000L; i++) {
            try {
                URLConnection conn = url.openConnection();
                BufferedReader in = new BufferedReader(new InputStreamReader(conn.getInputStream()));
                in.readLine();
                in.close();
            } catch (UnknownHostException e) {
                e.printStackTrace();
            }
        }
    }
}
```

Adding the IP addresses to the `/etc/hosts` file of the Linux server was the first workaround we found.

## **Solution**

The permanent workaround was to use a **Sun / Oracle 1.6.0\_25 JVM** instead of version **1.6.0\_16**, which was initially installed.
There was no functional regression to fear, since version 1.6.0\_25 was already installed on the integration and acceptance environments.
New load tests validated this version upgrade from a technical standpoint.

Unfortunately, the [JVM release notes](http://www.oracle.com/technetwork/java/javase/releasenotes-136954.html)
did not help us find the problem that was fixed between these 2 JVM versions.
Our hypothesis is that, dating from August 2009, version 1.6.0\_16 of the JRE did not yet support Red Hat 6, from November 2010, on which our application runs.
As for the fact that the exception appeared more consistently during robustness tests, a plausible explanation is that,
when the web service is unavailable, it is called more frequently, which increases the load on the system calls that resolve domain names.
