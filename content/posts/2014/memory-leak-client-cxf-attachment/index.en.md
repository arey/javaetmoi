---
author: Antoine Rey
categories:
  - experience-report
date: "2014-02-22T09:28:31+00:00"
toc: true
thumbnail: /logo/logo-apache-software-foundation.svg
usePageBundles: true
summary: |-
  Load testing a new feature recently led me to detect some unexpected behavior in **CXF** that looks very much like a **memory leak**.
  Born from the merger of Celtix and XFire, the [CXF framework](http://cxf.apache.org/) provides a client and server implementation
  of SOAP and REST web services.
  The suspicious behavior concerns the **client** side of a **SOAP web service** with **attachments**.

  The symptoms were observed under the following conditions. A JMeter load test simulates the upload of 4 MB files.
  Thirty simultaneously connected users upload PDF files.
  The functional scenario involving the file upload lasts 5 minutes and is repeated for 3 hours.
  At the end of the run, no technical or functional error is reported.
  The memory footprint analysis, on the other hand, is suspicious: not only did this new feature require more memory than in previous runs,
  but above all, **the memory is never released**, even after the user sessions have expired.

  ![Old Generation memory usage during the load test](/2014/02/memory-leak-client-cxf-attachment/2014-02-cxf-attachments-memory-leak-2.jpg)
tags:
  - cxf
  - jmeter
  - soap
  - spring-framework
title: CXF client memory leak
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/02/cxf-client-memory-leak-with-attachments/

---
![Apache Software Foundation logo:right](/logo/logo-apache-software-foundation.svg)Load testing a new feature recently led me to detect
some unexpected behavior in **CXF** that looks very much like a **memory leak**.
Born from the merger of Celtix and XFire, the [CXF framework](http://cxf.apache.org/) provides a client and server implementation
of SOAP and REST web services.
The suspicious behavior concerns the **client** side of a **SOAP web service** with **attachments**.

The symptoms were observed under the following conditions. A JMeter load test simulates the upload of 4 MB files.
Thirty simultaneously connected users upload PDF files.
The functional scenario involving the file upload lasts 5 minutes and is repeated for 3 hours.
At the end of the run, no technical or functional error is reported.
The memory footprint analysis, on the other hand, is suspicious: not only did this new feature require more memory than in previous runs,
but above all, **the memory is never released**, even after the user sessions have expired.

[![Old Generation memory usage during the load test](2014-02-cxf-attachments-memory-leak-2.jpg)](2014-02-cxf-attachments-memory-leak-2.jpg)

## Origin of the problem

A heap dump of the JVM made it possible to determine the type of objects residing in memory, and also which classes had allocated them.
In my case, nearly 300 MB of byte arrays were sitting in the heap. Most of these arrays took up 5 MB.
The call stack below shows that these arrays are created by the CXF client, and more precisely by the
[`AttachmentSerializer`](http://cxf.apache.org/javadoc/latest/org/apache/cxf/attachment/AttachmentSerializer.html) class,
which is responsible for serializing to MIME multipart format
the [`SoapMessage`](https://cxf.apache.org/javadoc/latest/org/apache/cxf/binding/soap/SoapMessage.html) sent by the CXF client.

[![Heap dump analysis: shortest paths to root of a byte array](2014-02-cxf-attachments-memory-leak-5.jpg)](2014-02-cxf-attachments-memory-leak-5.jpg)

The problem can be reproduced on a development machine, and the Eclipse debugger shows that the 5 MB of byte arrays
correspond to the SOAP message and its attachment in binary format:

[![AttachmentSerializer content in the Eclipse debugger](2014-02-cxf-attachments-memory-leak-7.jpg)](2014-02-cxf-attachments-memory-leak-7.jpg)

Internally, CXF's
[`ClientImpl`](http://grepcode.com/file/repo1.maven.org/maven2/org.apache.cxf/cxf-rt-core/2.4.0/org/apache/cxf/endpoint/ClientImpl.java)
class maintains a `responseContext` `Map` that associates a thread with a SOAP message.
The last messages sent by the CXF client are stored in this `Map`.
In the end, **the higher the number of threads calling the CXF client, the more memory CXF will require**.

## The fix

The fix I put in place was to implement a **CXF interceptor** responsible for dereferencing
the [`AttachmentSerializer`](http://cxf.apache.org/javadoc/latest/org/apache/cxf/attachment/AttachmentSerializer.html) instance
once the SOAP message has been sent. The garbage collector can then free the memory.
The interceptor is positioned on the very last [CXF phase](https://cxf.apache.org/docs/interceptors.html): `SETUP_ENDING`.

```java
/**
 * Fix CXF memory leak by removing attachments once the SOAP message was sent.
 */
public class ClearAttachmentsOutInterceptor extends AbstractSoapInterceptor {

    public ClearAttachmentsOutInterceptor() {
        super(Phase.SETUP_ENDING);
    }

    @Override
    public void handleMessage(SoapMessage message) throws Fault {
        message.getExchange().getOutMessage().setContent(
                org.apache.cxf.attachment.AttachmentSerializer.class, null);
    }
}
```

When declaring a CXF client in Spring, the [`ClearAttachmentsOutInterceptor`](https://gist.github.com/arey/9119018) interceptor
must be placed inside the `<jaxws:outInterceptors>` tag:

```xhtml
<jaxws:client id="myWebServiceClient" serviceClass="MyWebService"
    address="http://localhost:8080/ws/MyWebService">
  <jaxws:outInterceptors>
    <bean class="ClearAttachmentsOutInterceptor"/>
  </jaxws:outInterceptors>
</jaxws:client>
```

## Conclusion

Surprised to discover such a memory issue in such a popular framework, I do not understand why the CXF developers chose
to keep track of a message once it has been sent and its response received.
One hypothesis: to avoid reallocating an object graph on every web service call?
Reassuringly, I am not the only one to have run into these memory problems during load tests.
This problem is indeed described in the Jira of two ESBs: Apache ServiceMix
([SMXCOMP-855](https://issues.apache.org/jira/browse/SMXCOMP-855))
and Mule ESB ([MULE-6434](https://www.mulesoft.org/jira/browse/MULE-6434)). Each of them came up with its own workaround.
