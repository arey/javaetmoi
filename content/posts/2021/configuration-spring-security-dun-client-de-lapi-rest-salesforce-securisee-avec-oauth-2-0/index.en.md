---
author: Antoine Rey
categories:
  - experience-report
  - spring
date: "2021-11-06T16:53:05+00:00"
toc: true
thumbnail: oauth2_logo.png
usePageBundles: true
summary: |-
  Nowadays, it is common to have to **consume** a **REST API secured** with the **OAuth 2.0** standard
  or with **OpenID Connect** (OIDC), the layer built on top of it. <br>
  Put simply, the consumer generates an opaque or JWT **token** by calling an authorization server
  then, on each REST API call, sends it as a bearer token via the **Authorization** **HTTP header**.
  This token often has a **lifetime**, which the authorization server provides via the **expires\_in** property.
  
  OAuth 2.0 offers four flows, the most common being the Authorization Code Flow.
  When the REST API is called from a web application, you will commonly see the Client Credentials Flow
  or the **[Resource](https://www.oreilly.com/library/view/getting-started-with/9781449317843/ch04.html)**
  **[Owner Password Credentials Flow](https://www.oreilly.com/library/view/getting-started-with/9781449317843/ch04.html)** being used.
  
  I recently had to **consume the REST API of the** **Salesforce CRM** **from a Spring Boot application**.
  This API was secured with the Resource Owner Password Credentials Flow.
  Salesforce plays the role of both the Authorization Server and the Resource Server.
  The client (the Spring Boot application) sends its **credentials** (login and password) to the Authorization Server to obtain an **Access Token**. <br>
  The goal of this article is to show you the **Spring Security configuration** put in place to call this API.
  The code excerpts come from the [**arey/spring-security-oauth2-salesforce-sample**](https://github.com/arey/spring-security-oauth2-salesforce-sample)
  GitHub repository.
tags:
  - oauth-2.0
  - salesforce
  - spring-security
title: Spring Security configuration of a client for the Salesforce REST API secured with OAuth 2.0
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2021/11/spring-security-configuration-of-a-client-for-the-salesforce-rest-api-secured-with-oauth-2-0/

---
## Context

![OAuth 2.0 logo:left](oauth2_logo.png)

Nowadays, it is common to have to **consume** a **REST API secured** with the **OAuth 2.0** standard
or with **OpenID Connect** (OIDC), the layer built on top of it.  
Put simply, the consumer generates an opaque or JWT **token** by calling an authorization server
then, on each REST API call, sends it as a bearer token via the **Authorization** **HTTP header**.
This token often has a **lifetime**, which the authorization server provides via the **expires\_in** property.

OAuth 2.0 offers four flows, the most common being the Authorization Code Flow.
When the REST API is called from a web application, you will commonly see the Client Credentials Flow
or the **[Resource](https://www.oreilly.com/library/view/getting-started-with/9781449317843/ch04.html)**
**[Owner Password Credentials Flow](https://www.oreilly.com/library/view/getting-started-with/9781449317843/ch04.html)** being used.

![Salesforce logo:right](logo-salesforce.png)
I recently had to **consume the REST API of the** **Salesforce CRM** **from a Spring Boot application**.
This API was secured with the Resource Owner Password Credentials Flow.
Salesforce plays the role of both the Authorization Server and the Resource Server.
The client (the Spring Boot application) sends its **credentials** (login and password) to the Authorization Server to obtain an **Access Token**.  
The goal of this article is to show you the **Spring Security configuration** put in place to call this API.
The code excerpts come from the [**arey/spring-security-oauth2-salesforce-sample**](https://github.com/arey/spring-security-oauth2-salesforce-sample)
GitHub repository.

## Technical stack

Calling an API secured with OAuth 2.0 from a Java application based on Spring Boot can be implemented in several ways:
home-made authentication using good old Apache HttpClient or Spring RestTemplate, a third-party library
(e.g. [MITREid](https://github.com/mitreid-connect/OpenID-Connect-Java-Spring-Server/tree/master/openid-connect-client)
or [Nimbus](https://connect2id.com/products/nimbus-oauth-openid-connect-sdk)), or **Spring Security**.
Spring Security was the natural choice because it integrates perfectly with the existing technical stack
and was already used in the application to secure its own APIs.

[Since version 5, Spring Security has made it possible to integrate services secured with OAuth 2.0](https://spring.io/blog/2018/03/06/using-spring-security-5-to-integrate-with-oauth-2-secured-services-such-as-facebook-and-github).
There is no longer any need for the [Spring Security OAuth](https://spring.io/projects/spring-security-oauth) project, which has been deprecated.  
The [**spring-security-oauth2-client**](https://docs.spring.io/spring-security/site/docs/current/reference/html5/#spring-security-oauth2-client)
module contains the client code that supports OAuth 2.0 and OIDC. Its root package is _org.springframework.security.oauth2.client_.  
Spring Boot comes with a starter that makes it easier to integrate this module: **spring-boot-starter-oauth2-client**.

In short, this example is based on **Spring Boot 2.5** and **Spring Security 5.5**.

## Maven dependencies

To call a REST API secured with OAuth 2.0,
[the Spring Security reference documentation encourages the use of Spring **WebClient**](https://docs.spring.io/spring-security/site/docs/5.2.1.RELEASE/reference/htmlsingle/#oauth2client)
from the **spring-webflux module**. Many examples found on the Net follow this approach. The use of RestTemplate goes unmentioned.
According to Stackoverflow, for those who prefer it, it nevertheless seems possible to keep using RestTemplate, provided you create the
[OAuthClientCredentialsRestTemplateInterceptor](https://stackoverflow.com/questions/58982286/spring-security-5-replacement-for-oauth2resttemplate)
interceptor.  
For a (non-reactive) Spring MVC application that uses WebClient with blocking calls, here are the Spring Boot modules to declare in the Maven
[pom.xml](https://github.com/arey/spring-security-oauth2-salesforce-sample/blob/main/pom.xml):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

Note: since the Salesforce token is opaque, there is no need to add the `spring-security-oauth2-jose` dependency.

## Spring Boot configuration

In the **[application.yml](https://github.com/arey/spring-security-oauth2-salesforce-sample/blob/main/src/main/resources/application.yml)** Spring Boot configuration file,
we declare a client named salesforce and a provider with the same name
(remember, Salesforce plays the role of both the Authorization Server and the Resource Server).
The **authorization-grant-type** is of type **password**
(see the [AuthorizationGrantType](https://github.com/spring-projects/spring-security/blob/5.5.3/oauth2/oauth2-core/src/main/java/org/springframework/security/oauth2/core/AuthorizationGrantType.java)
class for an exhaustive list of constants)
and the **client-authentication-method** is set to **client\_secret\_post**
(see the [ClientAuthenticationMethod](https://github.com/spring-projects/spring-security/blob/5.5.3/oauth2/oauth2-core/src/main/java/org/springframework/security/oauth2/core/ClientAuthenticationMethod.java) class).

```yaml
# Configuration of the Salesforce CRM
myapp:
  salesforce:
    host: https://${SALESFORCE_SUBDOMAIN}.salesforce.com
    # Change vXX.X version if required
    base-path: ${myapp.salesforce.host}/services/data/v53.0
    # Replace the your-resource-path placeholder by your own resource path
    resource-path: /sobjects/${SALESFORCE_RESOURCE_PATH}/{id}

spring:
  security:
    oauth2:
      client:
        registration:
          salesforce:
            provider: salesforce
            client-authentication-method: client_secret_post
            authorization-grant-type: password
            client-id: ${CLIENT_ID}
            client-secret: ${CLIENT_SECRET}
            username: ${USERNAME}
            password: ${PASSWORD}
        provider:
          salesforce:
            token-uri: ${myapp.salesforce.host}/services/oauth2/token
```

The uppercase variables can be changed / hard-coded as you wish, or passed as environment variables.
Most of them depend on the environment in which the application is deployed.

The [OAuth2ClientProperties](https://github.com/spring-projects/spring-boot/blob/v2.5.6/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/security/oauth2/client/OAuth2ClientProperties.java)
class loads all the clients defined in the application.yml or application.properties file.
The clients must be prefixed with: `spring.security.oauth2.client`.

The [Resource Owner Password](https://www.oreilly.com/library/view/getting-started-with/9781449317843/ch04.html) flow
is not (yet?) fully supported by Spring Boot 2.5, insofar as the `username` and `password` properties are not directly mapped in Spring Boot's
[OAuth2ClientProperties](https://github.com/spring-projects/spring-boot/blob/v2.5.6/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/security/oauth2/client/OAuth2ClientProperties.java) class.
In our example, we reuse the `spring.security.oauth2.client` prefix to declare them at the same level as the `client-id` and the `client-secret`.

## Declaring the salesforceWebClient bean

The **[OAuth2ClientConfig](https://github.com/arey/spring-security-oauth2-salesforce-sample/blob/main/src/main/java/com/javametmoi/sample/salesforce/OAuth2ClientConfig.java)** Spring configuration class
declares the **salesforceWebClient** bean of type WebClient. If needed, other clients could be added to it.  
The [ServletOAuth2AuthorizedClientExchangeFilterFunction](https://github.com/spring-projects/spring-security/blob/5.5.3/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/web/reactive/function/client/ServletOAuth2AuthorizedClientExchangeFilterFunction.java)
filter is used when building the WebClient via the WebClient.Builder.

The **authorizedClientManager** bean builds an [OAuth2AuthorizedClientProvider](https://github.com/spring-projects/spring-security/blob/5.5.3/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/OAuth2AuthorizedClientProvider.java)
that supports **grant\_type=password**. One specific feature is that it tests the client name (here `salesforce`)
to dynamically add `username` and password to the [OAuth2AuthorizationContext](https://github.com/spring-projects/spring-security/blob/5.5.3/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/OAuth2AuthorizationContext.java) authorization context.

```java
@Configuration
public class OAuth2ClientConfig {

    private static final String SALESFORCE_CLIENT_NAME = "salesforce";

    private static final String CLIENT_PROPERTY_KEY = "spring.security.oauth2.client.registration.";

    @Autowired
    private Environment env;

    @Bean
    public OAuth2AuthorizedClientManager authorizedClientManager(
            ClientRegistrationRepository clientRegistrationRepository,
            OAuth2AuthorizedClientService authorizedClientService) {
        OAuth2AuthorizedClientProvider authorizedClientProvider =
                OAuth2AuthorizedClientProviderBuilder.builder()
                        .password()
                        .build();

        // Using AuthorizedClientServiceOAuth2AuthorizedClientManager instead of the DefaultOAuth2AuthorizedClientManager
        // to support asynchronous execution through the @Async annotation
        AuthorizedClientServiceOAuth2AuthorizedClientManager authorizedClientManager =
                new AuthorizedClientServiceOAuth2AuthorizedClientManager(
                        clientRegistrationRepository, authorizedClientService);
        authorizedClientManager.setAuthorizedClientProvider(authorizedClientProvider);
        authorizedClientManager.setContextAttributesMapper(oAuth2AuthorizeRequest -> {
                    if (SALESFORCE_CLIENT_NAME.equals(oAuth2AuthorizeRequest.getClientRegistrationId())) {
                        HashMap<String, Object> map = new HashMap<>();
                        map.put(OAuth2AuthorizationContext.USERNAME_ATTRIBUTE_NAME, getProperty(SALESFORCE_CLIENT_NAME, "username"));
                        map.put(OAuth2AuthorizationContext.PASSWORD_ATTRIBUTE_NAME, getProperty(SALESFORCE_CLIENT_NAME, "password"));
                        return map;
                    }
                    return null;
                }
        );

        return authorizedClientManager;
    }

    @Bean
    public WebClient salesforceWebClient(OAuth2AuthorizedClientManager authorizedClientManager) {
        // May use a ServerOAuth2AuthorizedClientExchangeFilterFunction in a reactive stack
        ServletOAuth2AuthorizedClientExchangeFilterFunction oauth2Client =
                new ServletOAuth2AuthorizedClientExchangeFilterFunction(authorizedClientManager);
        oauth2Client.setDefaultClientRegistrationId(SALESFORCE_CLIENT_NAME);
        return WebClient.builder()
                .baseUrl(env.getProperty("myapp.salesforce.base-path"))
                .apply(oauth2Client.oauth2Configuration())
                .build();
    }

    private String getProperty(String client, String property) {
        return env.getProperty(CLIENT_PROPERTY_KEY + client + "." + property);
    }
}
```

## Using the salesforceWebClient bean

Once configured, the salesforceWebClient bean can be used like any WebClient, without worrying about the authentication mechanism.  
Example:

```java
@Component
public class SalesforceClient {

    private static final Logger LOG = LoggerFactory.getLogger(SalesforceClient.class);

    @Autowired
    private WebClient salesforceWebClient;

    @Value("${myapp.salesforce.resource-path}")
    private String resourcePath;

    public String upsertResource(String resourceId, String jsonRequest) {
        Mono<String> response = salesforceWebClient
                .patch()
                .uri(uriBuilder -> uriBuilder
                        .path(resourcePath)
                        .build(resourceId))
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(jsonRequest)
                .retrieve()
                .onStatus(HttpStatus::isError, errorResponse -> {
                    logErrorBody(errorResponse);
                    return Mono.error(new RuntimeException(String.format("Salesforce request on error status=%s, headers=%s",
                            errorResponse.statusCode(), errorResponse.headers().asHttpHeaders())));
                })
                .bodyToMono(String.class);

        return response.block();
    }

    public static void logErrorBody(ClientResponse response) {
        if (LOG.isErrorEnabled()) {
            response.bodyToMono(String.class)
                    .publishOn(Schedulers.boundedElastic())
                    .subscribe(body -> LOG.error("Body of the #Salesforce error response: {}", body));
        }
    }
}
```

When `response.block()` is called, the `ServletOAuth2AuthorizedClientExchangeFilterFunction::filter` method is invoked.
On the first call, it delegates OAuth 2.0 authentication to the
[DefaultPasswordTokenResponseClient](https://github.com/spring-projects/spring-security/blob/5.5.3/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/endpoint/DefaultPasswordTokenResponseClient.java) class.
Behind the scenes, a `RestTemplate` is used to make the HTTP POST call and retrieve the access token:

```http
POST https://<your_subdomain>.salesforce.com/services/oauth2/token
Content-Type: application/x-www-form-urlencoded

grant_type=password
&username=...
&password=...
&client_id=…
&client_secret=…

```

The [**SalesforceClientIntegrationTest**](https://github.com/arey/spring-security-oauth2-salesforce-sample/blob/main/src/test/java/com/javametmoi/sample/salesforce/SalesforceClientIntegrationTest.java)
**integration test** lets you check that everything works.

## Going further

In this article, through code examples taken from the
[spring-security-oauth2-salesforce-sample](https://github.com/arey/spring-security-oauth2-salesforce-sample) GitHub repo,
we have seen how to implement the OAuth 2.0 Resource Owner Password Credentials flow in a Spring Boot 2.5 application with Spring Security 5.5.

This implementation is not perfect in the sense that Salesforce unfortunately does not return the `expires_in` property
recommended by [RFC-6749](https://datatracker.ietf.org/doc/html/rfc6749#section-5.1),
which specifies how long the access token is valid (usually 2 hours, but with no guarantee).
When it is missing, the `getExpiresAt()` method of Spring Security's
[OAuth2AccessTokenResponse](https://github.com/spring-projects/spring-security/blob/main/oauth2/oauth2-core/src/main/java/org/springframework/security/oauth2/core/endpoint/OAuth2AccessTokenResponse.java)
class computes it by adding one second to the `issued_at` timestamp.
As you will have gathered, OAuth 2.0 authentication will take place on almost every request.
In my business case, this was not too much of a concern because the Salesforce calls were infrequent and asynchronous.
I will let you think about whether that holds for you.
According to the [Xkit website](https://xkit.co/post/when-do-salesforce-access-tokens-expire), Salesforce apparently exposes an
[**OAuth 2.0 introspection API**](https://help.salesforce.com/s/articleView?id=sf.remoteaccess_oidc_token_introspection_endpoint.htm&type=5)
that tells you the state of the token and therefore whether it is valid. It would remain to be seen how to plug this call into Spring Security.

**Resources**:

- [OAuth 2 Resource Owner Password Credentials Flow](https://guide-api-rest.marmicode.fr/securite-des-apis-rest/oauth-2/oauth-2-authorization-code-flow) (Marmicode)
- [Getting Started with OAuth 2.0 by Ryan Boyd - Chapter 4. Resource Owner Password Flow](https://www.oreilly.com/library/view/getting-started-with/9781449317843/ch04.html)
  (O'Reilly library)
- [Using Spring Security 5 to integrate with OAuth 2-secured services such as Facebook and GitHub](https://spring.io/blog/2018/03/06/using-spring-security-5-to-integrate-with-oauth-2-secured-services-such-as-facebook-and-github)
  (Spring Blog)
- [Spring Security OAuth 5.2 Migration Sample](https://github.com/jgrandja/spring-security-oauth-5-2-migrate) (GitHub)
- [Spring Security 5 Replacement for OAuth2RestTemplate](https://stackoverflow.com/questions/58982286/spring-security-5-replacement-for-oauth2resttemplate)
  (StackOverflow)
- [Spring Security OAuth 2.0 client configuration for Salesforce](https://github.com/arey/spring-security-oauth2-salesforce-sample) (GitHub)
- [OAuth 2.0 Username-Password Flow for Special Scenarios](https://help.salesforce.com/s/articleView?id=sf.remoteaccess_oauth_username_password_flow.htm&type=5)
  (Salesforce documentation)
- [REST API Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/intro_rest.htm) (Salesforce documentation)
- [When do Salesforce access tokens expire?](https://xkit.co/post/when-do-salesforce-access-tokens-expire) (Xkit)

**Postscript (December 2026)**: this flow is now outdated.
Salesforce [blocks the Username-Password Flow by default](https://trailhead.salesforce.com/content/learn/modules/salesforce-architect-certification-maintenance-winter-24/maintain-your-identity-and-access-architect-certification-for-winter-24)
in orgs created in Summer '23 or later, and [Spring Security 7](https://docs.spring.io/spring-security/reference/7.0/whats-new.html) no longer supports the password grant.
For a new project, prefer the Client Credentials Flow or the JWT Bearer Flow.
