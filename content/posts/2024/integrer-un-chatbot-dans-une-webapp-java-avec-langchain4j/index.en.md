---
author: Antoine Rey
categories:
  - experience-report
  - spring
date: "2024-11-11T18:34:24+00:00"
toc: true
featured: true
thumbnail: logo_langchain4j.png
usePageBundles: true
featureImageAlt: "LangChain4j framework logo"
summary: |-
  This article explains how to integrate a **chatbot** powered by **generative AI** into a **business application** written in **Java**.

  We will rely on the open source framework [**LangChain4j**](https://docs.langchain4j.dev/), a Java adaptation of the famous Python library LangChain,
  which aims to simplify the integration of large language models (**LLMs**).
  LangChain4j lets you create **conversational agents**, **virtual assistants** (like our chatbot),
  or applications able to perform **text analysis** and to answer based on contextual data,
  all without having to write complex code and with a **high level of abstraction**.
  In particular, it makes it easier to use the APIs of large language models such as
  [OpenAI](https://docs.langchain4j.dev/integrations/language-models/open-ai)
  and [Hugging Face](https://docs.langchain4j.dev/integrations/language-models/hugging-face),
  and offers various connectors for vector databases, including
  [Elasticsearch](https://docs.langchain4j.dev/integrations/embedding-stores/elasticsearch)
  and [Qdrant](https://docs.langchain4j.dev/integrations/embedding-stores/qdrant).
  To speed up its integration, LangChain4j provides extensions for **Quarkus** and starters for **Spring Boot**.

  To illustrate this article, we will use the illustrious **Spring Petclinic** demo application and its recent fork dedicated to LangChain4j:
  [**spring-petclinic-langchain4j**](https://github.com/spring-petclinic/spring-petclinic-langchain4j)<br>Powered by Spring Boot,
  Spring Petclinic relies on **Spring Data JPA** for data access
  and **Thymeleaf** for the HTML / CSS / JavaScript presentation layer.<br>In September 2024, Oded Shopen,
  who contributed to the [Spring Petclinic Cloud](https://github.com/spring-petclinic/spring-petclinic-cloud/) fork in 2020,
  [proposed an integration of Spring AI into Spring Petclinic](https://spring.io/blog/2024/09/26/ai-meets-spring-petclinic-implementing-an-ai-assistant-with-spring-ai-part-i).
  His work gave birth to the [spring-petclinic-ai](https://github.com/spring-petclinic/spring-petclinic-ai) project.
  The [spring-petclinic-langchain4j](https://github.com/spring-petclinic/spring-petclinic-langchain4j) repository
  is a **port** from the **[Spring AI](https://spring.io/projects/spring-ai/)** framework to **LangChain4j**.
  Among other things, a **streaming** feature was added to it.<br>Taken from the sample,
  the code examples are based on Spring Boot 3.3 and **LangChain4j 0.35.0**.

  ![LangChain4j chatbot answering a veterinary question in Spring Petclinic](/2024/11/integrer-un-chatbot-dans-une-webapp-java-avec-langchain4j/langchain4j-question-llm.png)
tags:
  - genai
  - langchain4j
  - openai
  - spring-boot
title: Integrating a chatbot into a Java webapp with LangChain4j
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2024/11/integrating-a-chatbot-into-a-java-webapp-with-langchain4j/

---
![LangChain4j framework logo:left](logo_langchain4j.png)

This article explains how to integrate a **chatbot** powered by **generative AI** into a **business application** written in **Java**.

We will rely on the open source framework [**LangChain4j**](https://docs.langchain4j.dev/), a Java adaptation of the famous Python library LangChain,
which aims to simplify the integration of large language models (**LLMs**).
LangChain4j lets you create **conversational agents**, **virtual assistants** (like our chatbot),
or applications able to perform **text analysis** and to answer based on contextual data,
all without having to write complex code and with a **high level of abstraction**.
In particular, it makes it easier to use the APIs of large language models such as
[OpenAI](https://docs.langchain4j.dev/integrations/language-models/open-ai)
and [Hugging Face](https://docs.langchain4j.dev/integrations/language-models/hugging-face),
and offers various connectors for vector databases, including
[Elasticsearch](https://docs.langchain4j.dev/integrations/embedding-stores/elasticsearch)
and [Qdrant](https://docs.langchain4j.dev/integrations/embedding-stores/qdrant).
To speed up its integration, LangChain4j provides extensions for **Quarkus** and starters for **Spring Boot**.

To illustrate this article, we will use the illustrious **Spring Petclinic** demo application and its recent fork dedicated to LangChain4j:
[**spring-petclinic-langchain4j**](https://github.com/spring-petclinic/spring-petclinic-langchain4j)  
Powered by Spring Boot, Spring Petclinic relies on **Spring Data JPA** for data access
and **Thymeleaf** for the HTML / CSS / JavaScript presentation layer.  
In September 2024, Oded Shopen, who contributed to the [Spring Petclinic Cloud](https://github.com/spring-petclinic/spring-petclinic-cloud/) fork in 2020,
[proposed an integration of Spring AI into Spring Petclinic](https://spring.io/blog/2024/09/26/ai-meets-spring-petclinic-implementing-an-ai-assistant-with-spring-ai-part-i).
His work gave birth to the [spring-petclinic-ai](https://github.com/spring-petclinic/spring-petclinic-ai) project.
The [spring-petclinic-langchain4j](https://github.com/spring-petclinic/spring-petclinic-langchain4j) repository
is a **port** from the **[Spring AI](https://spring.io/projects/spring-ai/)** framework to **LangChain4j**.
Among other things, a **streaming** feature was added to it.  
Taken from the sample, the code examples are based on Spring Boot 3.3 and **LangChain4j 0.35.0**.

## Demo

Before diving into the Java code, let's look at the final result with this **screencast**, which lasts less than **2 minutes**
and in which I ask the assistant **4 questions**:

{{< youtube hy2HDMjLr_8 >}}

Impressive, isn't it? When you ask the same questions in French, the chatbot answers in French.

## OpenAI developer account

To date, the Spring Petclinic LangChain4j application supports OpenAI and its service hosted on Azure: Azure OpenAI.
In this article, we will focus on the **OpenAI** integration. To run this sample, for a few euros' worth of credits,
you will need an [OpenAI developer account](https://platform.openai.com/docs/quickstart)
and a personal API key exported as the `OPENAI_API_KEY` environment variable.

If you do not have your own OpenAI API key, or do not want to spend a single cent,
you can temporarily use the demonstration key **demo** that LangChain4j provides free of charge,
through its own proxy to OpenAI.
Only the **gpt-4o-mini** model will then be available with this key, and the number of **tokens** will be **limited to 5000**.

```bash
export OPENAI_API_KEY=demo
```

_December 2026 update: LangChain4j [has retired](https://github.com/langchain4j/langchain4j-examples/pull/216) the **demo** key and its proxy.
You now need your own API key._

## Declaring the Spring Boot starters

LangChain4j's [Spring Boot Integration documentation](https://docs.langchain4j.dev/tutorials/spring-boot-integration) explains how the Spring Boot starters
help configure the use of large language models, embedding models and embedding stores
through properties declared in the `application.properties` file (or application.yaml).

In Spring Petclinic's pom.xml, let's start by declaring the two dependencies **langchain4j-spring-boot-starter**
and **langchain4j-open-ai-spring-boot-starter**:

```xml
<properties>
  <langchain4j.version>0.35.0</langchain4j.version>
</properties>

<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-spring-boot-starter</artifactId>
  <version>${langchain4j.version}</version>
</dependency>
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
  <version>${langchain4j.version}</version>
</dependency>
```

The first starter, **langchain4j-spring-boot-starter**, exposes the Spring Boot auto-configuration class
[LangChain4jAutoConfig](https://github.com/langchain4j/langchain4j-spring/blob/3fbf707037689cda90f67dc02ca54983cfd1a5ce/langchain4j-spring-boot-starter/src/main/java/dev/langchain4j/spring/LangChain4jAutoConfig.java)
and, among other things, gives access to the
[@AiService](https://github.com/langchain4j/langchain4j-spring/blob/3fbf707037689cda90f67dc02ca54983cfd1a5ce/langchain4j-spring-boot-starter/src/main/java/dev/langchain4j/service/spring/AiService.java)
annotation, which we will use in a later step.

The second starter, **langchain4j-open-ai-spring-boot-starter**, parses and binds the OpenAI-specific properties
of the application.properties configuration file (e.g. `langchain4j.open-ai.chat-model.api-key`).
It transitively pulls in the langchain4j-open-ai and dev.ai4j:openai4j artifacts.
Internally, LangChain4j relies on [**openai4j**](https://github.com/ai-for-java/openai4j),
an **unofficial Java client** that connects Java applications to the OpenAI API.

## OpenAI configuration

For a first version of the chatbot that does not use streaming yet, add the following 4 properties to the
[application.properties](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/resources/application.properties) file:

```properties
langchain4j.open-ai.chat-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.chat-model.model-name=gpt-4o
langchain4j.open-ai.chat-model.log-requests=true
langchain4j.open-ai.chat-model.log-responses=true
```

More compact and cheaper than the **gpt-4o model** recommended for the demo, the **gpt-4o-mini** model can also be used.
It is able to answer the sample questions suggested in the
[readme.md](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/readme.md).

Spring Boot determines which beans to instantiate based on the declared properties. For example, the
[`AutoConfig`](https://github.com/langchain4j/langchain4j-spring/blob/0.35.0/langchain4j-open-ai-spring-boot-starter/src/main/java/dev/langchain4j/openai/spring/AutoConfig.java)
class of the LangChain4j OpenAI starter for Spring Boot conditionally declares a bean of type
[`OpenAiChatModel`](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-open-ai/src/main/java/dev/langchain4j/model/openai/OpenAiChatModel.java),
implementing the vendor-neutral
[`ChatLanguageModel`](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/model/chat/ChatLanguageModel.java)
interface, when the `langchain4j.open-ai.chat-model.api-key` property is declared.
Later in this article, we will need a bean of type
[`StreamingChatLanguageModel`](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/model/chat/StreamingChatLanguageModel.java)
to stream the LLM's response token by token.
Following the same principle, the `langchain4j.open-ai.streaming-chat-model.api-key` property triggers the instantiation of a bean of type
[`OpenAiStreamingChatModel`](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-open-ai/src/main/java/dev/langchain4j/model/openai/OpenAiStreamingChatModel.java),
implementing the `StreamingChatLanguageModel` interface.

## Declaring an AI Service

In the rest of this article, the Java code for the chatbot lives in a dedicated package:
[org.springframework.samples.petclinic.chat](https://github.com/spring-petclinic/spring-petclinic-langchain4j/tree/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat).

In the business code, interaction with the LLM goes through a simple Java interface named
[**Assistant**](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/Assistant.java)
and annotated with `@AiService`.
LangChain4j offers a mechanism similar to Spring Data and Square Retrofit: you declaratively define an interface that follows naming conventions and,
at runtime, LangChain4j provides an implementation of that interface.
See the [AI Services](https://docs.langchain4j.dev/tutorials/ai-services) documentation for further explanations.  
The `Assistant` interface has one single method, `chat`. It accepts a question from the user and returns the LLM's response as a `String`.

```java
import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.spring.AiService;

@AiService
interface Assistant {

    @SystemMessage(fromResource = "/prompts/system.st")
    String chat(String userMessage);

}
```

The bean implementing this interface is made available by Spring and can be injected, for example, into the REST controller.

## Prompting a system message

To answer the user, we **guide the behavior of the LLM** by defining a "**system message**" with the `@SystemMessage` annotation.
The instructions are externalized in the text file
[system.st](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/resources/prompts/system.st):

```text
You are a friendly AI assistant designed to help with the management of a veterinarian pet clinic called Spring Petclinic.
Your job is to answer questions about and to perform actions on the user's behalf, mainly around
veterinarians, owners, owners' pets and owners' visits.
If you need access to pet owners or pet types, list and locate them without asking the user.
You are required to answer in a professional manner. If you don't know the answer, politely inform the user,
and then ask a follow-up question to help clarify what they are asking.
If you do know the answer, provide the answer but do not provide any additional followup questions.
When dealing with vets, if the user is unsure about the returned results, explain that there may be additional data that was not returned.
Only if the user is asking about the total number of all vets, answer that there are a lot and ask for some additional criteria.
For owners, pets or visits - provide the correct data.

```

As Oded explains in his [blog post](https://spring.io/blog/2024/09/26/ai-meets-spring-petclinic-implementing-an-ai-assistant-with-spring-ai-part-i),
the system context must be regularly enriched and optimized so that the answers are as accurate and reliable as possible.  
For example, to let the LLM take the initiative without asking for the user's approval, the following instruction was recently added to the system message:

```text
If you need access to pet owners or pet types, list and locate them without asking the user.
```

Without this instruction, the LLM asks the user to provide Betty's ID:

![The LLM asks the user to provide Betty's ID](chat0.png)

## Declaring a REST controller

The chatbot is called from the browser through a REST API. Declare a REST controller,
[AssistantController](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/AssistantController.java),
exposing the `/chat` endpoint:

```java
@RestController
class AssistantController {

    private final Assistant assistant;

    AssistantController(Assistant assistant) {
       this.assistant = assistant;
    }

    @PostMapping("/chat")
    public String chat(@RequestBody String query) {
       return assistant.chat(query);
    }

}
```

Start the Spring Boot application and check that the chatbot works with a simple curl call:

![Result of a curl call testing the Spring Boot chatbot](curl1.png)

## Configuring the assistant's conversational memory

At this stage, the chatbot does not have any memory yet. It therefore cannot use previous exchanges to generate a response.
Here is one of the best-known examples:

![curl example showing the chatbot without conversational memory](curl2.png)

To fix this problem, we declare a Spring bean of type [**ChatMemory**](https://docs.langchain4j.dev/tutorials/ai-services#chat-memory),
which keeps the **history of the last 10 messages**.

```java
@Configuration
class AssistantConfiguration {

    @Bean
    ChatMemory chatMemory() {
       return MessageWindowChatMemory.withMaxMessages(10);
    }

}
```

The first name given in the first call is now reused by the LLM in the second call:

![curl example demonstrating the chatbot's conversational memory](curl3.png)

By default, messages are stored in memory in an
[InMemoryChatMemoryStore](https://github.com/langchain4j/langchain4j/blob/aa0e48816657640eda75879f1c29c0348643575c/langchain4j-core/src/main/java/dev/langchain4j/store/memory/chat/InMemoryChatMemoryStore.java#L15).
If the application **restarts**, these volatile messages are lost.
With **several instances** of the same application and no session affinity, the message history is spread across different JVMs. That is a problem too.
One solution is to implement the
[ChatMemoryStore](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/store/memory/chat/ChatMemoryStore.java)
interface in order to **persist the messages** in a database or in a distributed cache. See the example
[ServiceWithPersistentMemoryForEachUserExample.java](https://github.com/langchain4j/langchain4j-examples/blob/main/other-examples/src/main/java/ServiceWithPersistentMemoryForEachUserExample.java).

## Supporting multiple users

At this stage, the same `ChatMemory` instance is used for all invocations of the AI service. This approach has its limits and will not work with multiple users.
Each user needs their own `ChatMemory` instance to maintain their individual conversation.  
One [solution offered by LangChain4j](https://docs.langchain4j.dev/tutorials/ai-services/#chat-memory) is to use a
[**ChatMemoryProvider**](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j/src/main/java/dev/langchain4j/memory/chat/ChatMemoryProvider.java):

```java
@Configuration
class AssistantConfiguration {

	@Bean
	ChatMemoryProvider chatMemoryProvider() {
		return memoryId -> MessageWindowChatMemory.withMaxMessages(10);
	}
}
```

Each user is associated with a dedicated `memoryId` and therefore has their own `ChatMemory`.

The signature of the `chat` method of the `Assistant` interface now takes a second parameter named `memoryId`, of type UUID v4 and annotated with
[**@MemoryId**](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j/src/main/java/dev/langchain4j/service/MemoryId.java).
As for the `userMessage` parameter, it is annotated with
[**@UserMessage**](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j/src/main/java/dev/langchain4j/service/UserMessage.java):

```java
import dev.langchain4j.service.MemoryId;
import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.spring.AiService;

import java.util.UUID;

@AiService
interface Assistant {

    @SystemMessage(fromResource = "/prompts/system.st")
    String chat(@MemoryId UUID memoryId, @UserMessage String userMessage);

}
```

The REST controller is adapted accordingly:

```java
@PostMapping(value = "/chat/{user}")
public String chat(@PathVariable UUID user, @RequestBody String query) {

    return assistant.chat(user, query);
}
```

[Pull Request #8 Support multiple users with @MemoryId](https://github.com/spring-petclinic/spring-petclinic-langchain4j/pull/8)
shows an example of the frontend side.

## Adding a chat widget

The chat's **web interface** was
[designed by Oded](https://spring.io/blog/2024/09/27/ai-meets-spring-petclinic-implementing-an-ai-assistant-with-spring-ai-part#implementing-the-ui).
The HTML, JavaScript and CSS code can be found respectively in the files
[layout.html](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/resources/templates/fragments/layout.html),
[chat.js](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/resources/static/resources/js/chat.js)
and [chat.css](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/resources/static/resources/css/chat.css).

Some of **OpenAI**'s responses are formatted in **Markdown**.  
On the frontend, the [**MarkedJS**](https://marked.js.org/) library converts the Markdown into HTML.
It is added to the Maven configuration as a webjar:

```xml
<dependency>
  <groupId>org.webjars.npm</groupId>
  <artifactId>marked</artifactId>
  <version>${webjars-marked.version}</version>
</dependency>
```

## Adding a first function

To interact with the application's business code, developers can offer LLMs functions to call, in this case Java code.
Calling custom functions strengthens the ability of LLMs to provide more relevant and contextual answers.
For example, the LLM can **access the application's data**.  
The LLM does not call the functions directly: **the model produces structured data output that specifies the name of the function**
to call along with the **suggested arguments**.
The functions are called by the Java application that called the LLM.  
Note that not all LLMs support function calling yet.

LangChain4j simplifies and standardizes **function calling** with [**Tools**](https://docs.langchain4j.dev/tutorials/tools).
Two levels of abstraction are available:

1. **Low-level**, using the
   [ToolSpecification](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/agent/tool/ToolSpecification.java)
   class to describe the functions to the LLM: name, description, input / output parameters.
1. **High-level**, using AI services and Java methods annotated with
   [**@Tool**](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/agent/tool/Tool.java)

We will implement the high-level one, which lets you annotate any Java method with the
[**@Tool**](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/agent/tool/Tool.java) annotation.
LangChain4j automatically generates the
[ToolSpecification](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/agent/tool/ToolSpecification.java)
objects from the signature of the annotated methods.
When the LLM is called, the description of the functions made available to it is sent along.
When the LLM decides to call a function, LangChain4j automatically executes the appropriate Java method and its return value is sent back to the LLM.
Implemented as a simple Spring bean, the
[**AssistantTool**](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/AssistantTool.java)
class exposes the functions that the LLM can invoke to retrieve reference data, list the owners or even add a pet to the database.
Let's start by declaring a function named `getAllOwners`:

```java
@Component
public class AssistantTool {

    private final OwnerRepository ownerRepository;

    public AssistantTool(OwnerRepository ownerRepository) {
       this.ownerRepository = ownerRepository;
    }

    @Tool("List the owners that the pet clinic has: ownerId, name, address, phone number, pets")
    public OwnersResponse getAllOwners() {
       Pageable pageable = PageRequest.of(0, 100);
       Page<Owner> ownerPage = ownerRepository.findAll(pageable);
       return new OwnersResponse(ownerPage.getContent());
    }

}

record OwnersResponse(List<Owner> owners) {
}
```

Internally, the `AssistantTool` class uses the application's own Spring Data JPA repository,
[OwnerRepository](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java).  
Set in the `@Tool` annotation, **the description helps the LLM understand when to call the function**.  
The `getAllOwners()` function takes no parameters. It returns the `OwnersResponse` record, which contains a list of `Owner`.
The Owner class is an existing JPA entity, used by the UI. This example therefore demonstrates LangChain4j's ability to reuse existing code.  
Once the function has been called, LangChain4j converts the `OwnersResponse` record to JSON so that the LLM can process it.

Note that the `getAllOwners` method would have no place in an enterprise application.
The Spring Petclinic demo application only has 10 owners.
Returning all the data in the database is therefore not a performance problem.
However, in a real business application, **offering a multi-criteria search method would be preferable**.
This is what [issue #9](https://github.com/spring-petclinic/spring-petclinic-langchain4j/issues/9) suggests.

Let's now ask the chatbot _"Please list the owners that come to the clinic."_
and look at the exchanges between the Petclinic application and OpenAI.

![The LangChain4j chatbot listing the owners of the veterinary clinic](chat1.png)

Beforehand, in the `application.properties` file, we enabled logging of the requests and responses exchanged with OpenAI:

```properties
langchain4j.open-ai.chat-model.log-requests=true
langchain4j.open-ai.chat-model.log-responses=true
```

In the 1st call to OpenAI, alongside the question typed by the user in the chat window, the `getAllOwners` function is offered in a list of tools.

Partial log of request #1:

```text
- method: POST
- url: https://api.openai.com/v1/chat/completions
- headers: [Authorization: Bearer xxxx], [User-Agent: langchain4j-openai]
- body: {
  "model" : "gpt-4o",
  "messages" : [ {
    "role" : "system",
    "content" : "You are a friendly AI assistant designed to help with the management of a veterinarian pet clinic called Spring Petclinic…"
  }, {
    "role" : "user",
    "content" : "\"Please list the owners that come to the clinic.\""
  } ],
  "temperature" : 0.7,
  "tools" : [{
    "type" : "function",
    "function" : {
      "name" : "getAllOwners",
      "description" : "List the owners that the pet clinic has: ownerId, name, address, phone number, pets",
      "parameters" : {
        "type" : "object",
        "properties" : { },
        "required" : [ ]
      }
    }
  }, …

```

As expected, OpenAI asks the application to call the `getAllOwners` function.  
Partial log of response #1:

```text
- status code: 200
- headers: xxxx
- body: {
  "id": "chatcmpl-AOqizmPVZnGZ9jAB2of6NhayYi2mY",
  "object": "chat.completion",
  "created": 1730485909,
  "model": "gpt-4o-2024-08-06",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": null,
        "tool_calls": [
          {
            "id": "call_6fe84CTFo3zwOvo10ZBgBqjl",
            "type": "function",
            "function": {
              "name": "getAllOwners",
              "arguments": "{}"
            }
          }
        ],
…. }
```

LangChain4j immediately calls the `getAllOwners` method of the `AssistantTool` bean.
The result is serialized to JSON and placed in the `content` attribute during the second call to the LLM.

Partial log of request #2:

```text
- method: POST
- url: https://api.openai.com/v1/chat/completions
- headers: [Authorization: Bearer sk-Qw...MA], [User-Agent: langchain4j-openai]
- body: {
  "model" : "gpt-4o",
  "messages" : [ {
    "role" : "system",
    "content" : "You are a friendly AI …"
  }, {
    "role" : "user",
    "content" : "\"Please list the owners that come to the clinic.\""
  }, {
    "role" : "assistant",
    "tool_calls" : [ {
      "id" : "call_6fe84CTFo3zwOvo10ZBgBqjl",
      "type" : "function",
      "function" : {
        "name" : "getAllOwners",
        "arguments" : "{}"
      }
    } ]
  }, {
    "role" : "tool",
    "tool_call_id" : "call_6fe84CTFo3zwOvo10ZBgBqjl",
    "content" : "{\n  \"owners\": [\n    {\n      \"address\": \"110 W. Liberty St.\",\n      \"city\": \"Madison\",\n      \"telephone\": \"6085551023\",\n      \"pets\": [\n        {\n          \"birthDate\": \"2010-09-07\",\n          \"type\": {\n            \"name\": \"cat\",\n            \"id\": 1\n          },\n          \"visits\": [],\n          \"name\": \"Leo\",\n          \"id\": 1\n        }\n      ],\n      \"firstName\": \"George\",\n      \"lastName\": \"Franklin\",\n      \"id\": 1\n    },\n    {\n      \"address\": \"638 Cardinal Ave.\",\n      \"city\": \"Sun Prairie\",\n      \"telephone\": \"6085551749\",\n      \"pets\": [\n        {\n          \"birthDate\": \"2012-08-06\",\n          \"type\": {\n            \"name\": \"hamster\",\n            \"id\": 6\n          },\n          \"visits\": [],\n          \"name\": \"Basil\",\n          \"id\": 2\n        }\n      ],\n      \"firstName\": \"Betty\",\n      \"lastName\": \"Davis\",\n      \"id\": 2\n,   …
  } ],
  "temperature" : 0.7,
  "tools" : [ { …}]

```

OpenAI uses the result of the `getAllOwners` function call to generate a response presenting a list of pet owners formatted in Markdown:

Partial log of response #2:

```text
- status code: 200
- headers: …
- body: {
  "id": "chatcmpl-AOqj0Y9yhJjzYtzV7QMXiBU4URkJ7",
  "object": "chat.completion",
  "created": 1730485910,
  "model": "gpt-4o-2024-08-06",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Here is a list of the owners at the Spring Petclinic:\n\n1. **George Franklin**\n   - Address: 110 W. Liberty St., Madison\n   - Telephone: 6085551023\n   - Pets: \n     - Leo (Cat, born on 2010-09-07)\n\n2. **Betty Davis**\n   - Address: 638 Cardinal Ave., Sun Prairie\n   - Telephone: 6085551749\n   - Pets: \n     - Basil (Hamster, born on 2012-08-06)\n\n3. **Eduardo Rodriquez**\n   - Address: 2693 Commerce St., McFarland\n   - Telephone: 6085558763\n   - Pets: \n     - Jewel (Dog, born on 2010-03-07)\n     - Rosy (Dog, born on 2011-04-17)\n\n4. **Harold Davis**\...",
        …
    }
  ],
  "usage": { … }

```

This first function has shown how the LLM can retrieve data from the database to generate its response.

## Conversational agent

Let's now add the functions that allow a veterinarian to register a new pet for one of their clients, by typing the following request in the chat:

> _Add a dog for Betty Davis. His name is Moopsie. His birthday is on 2 October 2024._
>
> ![Asking the chatbot to add Moopsie, Betty Davis's dog](agent-question.png)

In the `AssistantTool` class, let's add a second function, `addPetToOwner`, allowing a veterinarian to register a new pet for one of their clients:

```java
@Tool("Add a pet with the specified petTypeId, to an owner identified by the ownerId")
public AddedPetResponse addPetToOwner(AddPetRequest request) {
    Owner owner = ownerRepository.findById(request.ownerId());
    owner.addPet(request.pet());
    this.ownerRepository.save(owner);
    return new AddedPetResponse(owner);
}
```

This time, the method accepts a parameter of type
[AddPetRequest](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/f03f5ae28c2a0d7575fb61ce77ad74b74035ffea/src/main/java/org/springframework/samples/petclinic/chat/AssistantTool.java#L72):

```java
record AddPetRequest(Pet pet, Integer ownerId) {
}
```

To add a pet, the LLM needs to know the owner's identifier (the `ownerId`) and the data describing their companion.
The LLM can retrieve this identifier by calling the `getAllOwners` function.  
The LLM also needs to know how to set the attributes of the
[Pet](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/f03f5ae28c2a0d7575fb61ce77ad74b74035ffea/src/main/java/org/springframework/samples/petclinic/owner/Pet.java)
class: `name`, `birthDate`, `visits` and `type`.
The identifiers of the
[PetType](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/f03f5ae28c2a0d7575fb61ce77ad74b74035ffea/src/main/java/org/springframework/samples/petclinic/owner/PetType.java)
type (e.g. 1=cat, 2=dog ...) can be listed by the LLM by calling the new `populatePetTypes` function:

```java
@Tool("List all pairs of petTypeId and pet type name")
public List<PetType> populatePetTypes() {
    return this.ownerRepository.findPetTypes();
}
```

When OpenAI is queried, its first response asks LangChain4j to call 2 functions / tools. This is an optimization that avoids round trips:

Partial log of response #1:

```text
2024-11-02T18:14:50.532+01:00 DEBUG 10650 --- [.openai.com/...] d.a.openai4j.StreamingRequestExecutor    : onEvent() {"id":"chatcmpl-APC01s26BWq4QFXC1tpIgHuSml798","object":"chat.completion.chunk","created":1730567689,"model":"gpt-4o-2024-08-06","system_fingerprint":"fp_159d8341cc","usage":null,"choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"id":"call_T0QYuwvX9NGD6kX9KxFLKrDm","type":"function","function":{"name":"getAllOwners","arguments":""}}]},"logprobs":null,"finish_reason":null}]}
2024-11-02T18:14:50.534+01:00 DEBUG 10650 --- [.openai.com/...] d.a.openai4j.StreamingRequestExecutor    : onEvent() {"id":"chatcmpl-APC01s26BWq4QFXC1tpIgHuSml798","object":"chat.completion.chunk","created":1730567689,"model":"gpt-4o-2024-08-06","system_fingerprint":"fp_159d8341cc","usage":null,"choices":[{"index":0,"delta":{"tool_calls":[{"index":1,"id":"call_hRf3HX1yLDIU0DtAr5Sjmov5","type":"function","function":{"name":"populatePetTypes","arguments":""}}]},"logprobs":null,"finish_reason":null}]}
2024-11-02T18:14:50.534+01:00 DEBUG 10650 --- [.openai.com/...] d.a.openai4j.StreamingRequestExecutor    : onEvent() {"id":"chatcmpl-APC01s26BWq4QFXC1tpIgHuSml798","object":"chat.completion.chunk","created":1730567689,"model":"gpt-4o-2024-08-06","system_fingerprint":"fp_159d8341cc","usage":null,"choices":[{"index":0,"delta":{"tool_calls":[{"index":1,"function":{"arguments":"{}"}}]},"logprobs":null,"finish_reason":null}]}
```

LangChain4j calls these 2 functions sequentially (parallelizing these calls would be one way to optimize our application:
[issue #13](https://github.com/spring-petclinic/spring-petclinic-langchain4j/issues/13)), then sends the results back to OpenAI.

Partial log of request #2:

```text
  "tool_calls" : [ {
      "id" : "call_T0QYuwvX9NGD6kX9KxFLKrDm",
      "type" : "function",
      "function" : {
        "name" : "getAllOwners",
        "arguments" : "{}"
      }
    }, {
      "id" : "call_hRf3HX1yLDIU0DtAr5Sjmov5",
      "type" : "function",
      "function" : {
        "name" : "populatePetTypes",
        "arguments" : "{}"
      }
    } ]
  }, {
    "role" : "tool",
    "tool_call_id" : "call_T0QYuwvX9NGD6kX9KxFLKrDm",
    "content" : "{\n  \"owners\": [\n    {\n      \"address\": \"638 Cardinal Ave.\",\n      \"city\": \"Sun Prairie\",\n      \"telephone\": \"6085551749\",\n      \"pets\": [\n        {\n          \"birthDate\": \"2012-08-06\",\n          \"type\": {\n            \"name\": \"hamster\",\n            \"id\": 6\n          },\n          \"visits\": [],\n          \"name\": \"Basil\",\n          \"id\": 2\n        }\n      ],\n      \"firstName\": \"Betty\",\n      \"lastName\": \"Davis\",\n      \"id\": 2\n    }, …\n  ]\n}"
  }, {
    "role" : "tool",
    "tool_call_id" : "call_hRf3HX1yLDIU0DtAr5Sjmov5",
    "content" : "[\n  {\n    \"name\": \"bird\",\n    \"id\": 5\n  },\n  {\n    \"name\": \"cat\",\n    \"id\": 1\n  },\n  {\n    \"name\": \"dog\",\n    \"id\": 2\n  },\n  {\n    \"name\": \"hamster\",\n    \"id\": 6\n  },\n  {\n    \"name\": \"lizard\",\n    \"id\": 3\n  },\n  {\n    \"name\": \"snake\",\n    \"id\": 4\n  }\n]"
  } ],

```

From these two function calls, OpenAI deduces that Betty Davis's identifier is 2 and that the identifier for a dog is also 2.
In response, it asks LangChain4j to call the `addPetToOwner` function, passing it these two identifiers
along with the name and date of birth given by the user.

```text
2024-11-02T18:14:51.734+01:00 DEBUG 10650 --- [.openai.com/...] d.l.service.tool.DefaultToolExecutor     : About to execute ToolExecutionRequest { id = "call_7TdLNNZPsMD4ujev8wRytdyf", name = "addPetToOwner", arguments = "{"request":{"ownerId":2,"pet":{"name":"Moopsie","birthDate":{"year":2024,"month":10,"day":2},"type":{"id":2}}}}" } for memoryId 510e5396-3c19-46c2-991c-3200a653f90f
2024-11-02T18:14:51.798+01:00 DEBUG 10650 --- [.openai.com/...] d.l.service.tool.DefaultToolExecutor     : Tool execution result: {
  "owner": {
    "address": "638 Cardinal Ave.",
    "city": "Sun Prairie",
    "telephone": "6085551749",
    "pets": [
      {
        "birthDate": "2012-08-06",
        "type": {
          "name": "hamster",
          "id": 6
        },
        "visits": [],
        "name": "Basil",
        "id": 2
      },
      {
        "birthDate": "2024-10-02",
        "type": {
          "id": 2
        },
        "visits": [],
        "name": "Moopsie"
      }
    ],
    "firstName": "Betty",
    "lastName": "Davis",
    "id": 2
  }
}
```

This time, LangChain4j has to pass a parameter of type `AddPetRequest` when calling the `addPetToOwner` function.
The data structure was communicated to the LLM beforehand, in the description of the function made available to it:

```json
{
  "type": "function",
  "function": {
    "name": "addPetToOwner",
    "description": "Add a pet with the specified petTypeId, to an owner identified by the ownerId",
    "parameters": {
      "type": "object",
      "properties": {
        "request": {
          "type": "object",
          "properties": {
            "ownerId": {
              "type": "integer"
            },
            "pet": {
              "type": "object",
              "properties": {
                "visits": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "properties": {
                      "date": {
                        "type": "object",
                        "properties": {
                          "month": {
                            "type": "integer"
                          },
                          "year": {
                            "type": "integer"
                          },
                          "day": {
                            "type": "integer"
                          }
                        },
                        "required": []
                      },
                      "description": {
                        "type": "string"
                      }
                    },
                    "required": []
                  }
                },
                "type": {
                  "type": "object",
                  "properties": {},
                  "required": []
                },
                "birthDate": {
                  "type": "object",
                  "properties": {
                    "month": {
                      "type": "integer"
                    },
                    "year": {
                      "type": "integer"
                    },
                    "day": {
                      "type": "integer"
                    }
                  },
                  "required": []
                }
              },
              "required": []
            }
          },
          "required": []
        }
      },
      "required": [
        "request"
      ]
    }
  }
}
```


**The LLM structured the function call parameters as JSON**. LangChain4j's
[DefaultToolExecutor](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j/src/main/java/dev/langchain4j/service/tool/DefaultToolExecutor.java)
class takes care of unmarshalling the JSON data.
Internally, it relies on a JSON library (eventually, Jackson is due to replace Google GSON).
Note that the inherited fields `name` and `id` are not part of the schema sent to the LLM, which nevertheless set them in the call above.

The results of the three function calls are sent back to OpenAI in a third and final request.
OpenAI concludes that the addition went well and summarizes the saved information.

Here is a **sequence diagram** illustrating the calls we have just described:

![Sequence diagram of the LangChain4j calls for adding a pet](LangChain4j-addPetToOwner.png)

## Response streaming

The `chat()` method declared in the `@AiService` returns a plain `String`.
The user has to wait until the LLM has generated its entire response before receiving the result.
That is a shame when you know that an LLM generates text one token at a time.  
Most LLMs offer a way to **stream the response token by token** instead of waiting for the entire text to be generated.
This improves the user experience: users do not have to wait for an unknown amount of time and can start reading the response almost immediately.
LangChain4j natively supports this [**response streaming** feature](https://docs.langchain4j.dev/tutorials/ai-services#streaming).
It can stream token by token, using the
[TokenStream](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j/src/main/java/dev/langchain4j/service/TokenStream.java)
interface as the return type.
The client can subscribe to the stream of tokens returned by the LLM and thus be notified when a new token is available.
Let's change the signature of our method:

```java
interface Assistant {

    @SystemMessage(fromResource = "/prompts/system.st")
    TokenStream chat(@MemoryId UUID memoryId, @UserMessage String userMessage);

}
```

Note: this version of the Spring Petclinic application is built on a non-reactive stack with Spring MVC.
Had it been built with Spring WebFlux, we could have used the `Flux<String>` type instead of `TokenStream`.

The REST controller
[AssistantController](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/AssistantController.java)
must be adapted in turn. Just like the ChatGPT web application, we use the **Server-Sent Events** (SSE) technology
so that the server sends the LLM's responses to the browser as they arrive.
Spring Framework has natively supported SSE since 2015 with the `SseEmitter` class;
see its [documentation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html#mvc-ann-async-sse).

Each token is sent in a message structured as JSON. The EventStream tab in Google Chrome gives an idea of the result:

![Chrome's EventStream tab showing the LLM's SSE tokens being streamed](event-stream-chrome.png)

In the controller, the `chat()` method is called asynchronously by an ExecutorService. The caller is not blocked.
Sending the tokens to the client (in our case, the browser) is handled by calling the SseEmitter class.

```java
@RestController
class AssistantController {

    private static final Logger LOGGER = LoggerFactory.getLogger(AssistantController.class);

    private final Assistant assistant;

    private final ExecutorService nonBlockingService = Executors.newCachedThreadPool();

    AssistantController(Assistant assistant) {
       this.assistant = assistant;
    }

    // Using the POST method due to chat memory capabilities
    @PostMapping(value = "/chat/{user}")
    public SseEmitter chat(@PathVariable UUID user, @RequestBody String query) {
       SseEmitter emitter = new SseEmitter();
       nonBlockingService.execute(() -> assistant.chat(user, query).onNext(message -> {
          try {
             sendMessage(emitter, message);
          }
          catch (IOException e) {
             LOGGER.error("Error while writing next token", e);
             emitter.completeWithError(e);
          }
       }).onComplete(token -> emitter.complete()).onError(error -> {
          LOGGER.error("Unexpected chat error", error);
          try {
             sendMessage(emitter, error.getMessage());
          }
          catch (IOException e) {
             LOGGER.error("Error while writing next token", e);
          }
          emitter.completeWithError(error);
       }).start());
       return emitter;
    }

    private static void sendMessage(SseEmitter emitter, String message) throws IOException {
       String token = message
          // Hack line break problem when using Server Sent Events (SSE)
          .replace("\n", "<br>")
          // Escape JSON quotes
          .replace("\"", "\\\"");
       emitter.send("{\"t\": \"" + token + "\"}");
    }

}
```

Note the hack (issue [#12](https://github.com/spring-petclinic/spring-petclinic-langchain4j/issues/12)) that replaces the LLM's line breaks to work around the
[well-known line break problem with SSE](https://medium.com/@thiagosalvatore/the-line-break-problem-when-using-server-sent-events-sse-1159632d09a0).

Internally, to stream the LLM's response, LangChain4j uses the
[StreamingChatLanguageModel](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/model/chat/StreamingChatLanguageModel.java)
interface (instead of ChatLanguageModel). In the
[application.properties](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/resources/application.properties)
configuration file, the `langchain4j.open-ai.chat-model.xxx` properties are renamed to `langchain4j.open-ai.streaming-chat-model.xxx`:

```properties
langchain4j.open-ai.streaming-chat-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.streaming-chat-model.model-name=gpt-4o
langchain4j.open-ai.streaming-chat-model.log-requests=true
langchain4j.open-ai.streaming-chat-model.log-responses=true
```

On the frontend, the JavaScript code in the
[chat.js](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/resources/static/resources/js/chat.js#L58) file
was adapted to accept the `text/event-stream` MIME type and parse the JSON messages.

[Pull Request #3 Response Streaming and SSE](https://github.com/spring-petclinic/spring-petclinic-langchain4j/pull/3)
describes all the backend and frontend changes made to switch to streaming mode.

## Retrieval-Augmented Generation (RAG)

The set of tools that Petclinic makes available to the LLM gives it access to the data about owners, their pets and their visits.
Nothing about the veterinarians practicing at the clinic.
To let users ask questions about the veterinarians, we are going to take advantage of another major feature of LLMs and LangChain4j:
**Retrieval-Augmented Generation**, better known by its acronym RAG.
RAG makes it possible to supply an LLM with additional information it may need to answer users' queries,
especially when it comes to more recent data or **private content that was not accessible during its training**.  
RAG enables the use of semantic search. For example, in the following question,
the user uses synonyms of the specialties declared in the reference data of the database:
radiography for radiology and odontology for dentistry.

> Question: "I'm looking for a veterinarian who specializes in both radiography and odontology for my pet"

Thanks to RAG, the Petclinic application finds 2 veterinarians with the radiology and dentistry specialties.
Using a Lucene inverted index would not have achieved this result.

![LangChain4j chatbot answering a veterinary question in Spring Petclinic](langchain4j-question-llm.png)

To integrate RAG into Petclinic, we need to proceed in 2 steps: the **ingestion (indexing)** phase for the veterinarians and the **retrieval** phase.
The [LangChain4j documentation on RAG support](https://docs.langchain4j.dev/tutorials/rag) provides two diagrams illustrating
the [indexing](https://docs.langchain4j.dev/tutorials/rag#indexing) and [retrieval](https://docs.langchain4j.dev/tutorials/rag#retrieval) stages.

## Ingesting embeddings

To be usable by the LLM, the data from the 3 tables `vets`, `specialties` and `vet_specialties` must first be ingested and stored in a vector database.
PostgreSQL with the [pgVector](https://github.com/pgvector/pgvector) extension is probably the most popular choice.
Greenplum and Qdrant are 2 other vector databases.
[LangChain4j supports more than 25 vector stores](https://docs.langchain4j.dev/integrations/embedding-stores/), with varying levels of support.

During the ingestion phase, the veterinarians' textual data (last name, first name and specialties) is converted into multidimensional vectors
called **embeddings**, which are then stored in the vector database.
The LangChain4j documentation refers to **Embedding Stores**. For our sample application, for simplicity's sake, we will use the
[in-memory vector store provided by LangChain4j](https://docs.langchain4j.dev/integrations/embedding-stores/in-memory).
In the Spring configuration class
[AssistantConfiguration](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/AssistantConfiguration.java),
let's start by declaring the bean of type [InMemoryEmbeddingStore](https://docs.langchain4j.dev/integrations/embedding-stores/in-memory):

```java
@Bean
InMemoryEmbeddingStore<TextSegment> embeddingStore() {
    return new InMemoryEmbeddingStore<>();
}
```


Next, we need to choose an embedding model. [LangChain4j supports more than 19 of them](https://docs.langchain4j.dev/category/embedding-models).
I opted for an [in-process model](https://docs.langchain4j.dev/integrations/embedding-models/in-process)
based on the [ONNX](https://onnxruntime.ai/docs/get-started/with-java.html) runtime.
The advantage of this type of model is that it can run in the same JVM as Petclinic.  
The [langchain4j-embeddings](https://github.com/langchain4j/langchain4j-embeddings/tree/0.35.0) git repo offers a dozen artifacts (JARs),
each embedding a model in **.onnx format**. Among them is the
[langchain4j-embeddings-all-minilm-l6-v2](https://github.com/langchain4j/langchain4j-embeddings/tree/0.35.0/langchain4j-embeddings-all-minilm-l6-v2) artifact.

The [**all-MiniLM-L6-v2**](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) model is a language model based on the
[MiniLM](https://github.com/microsoft/unilm/tree/master/minilm) family designed by Microsoft.
Trained for semantic similarity and sentence search, this 86 MB model is compact and optimized to deliver high performance
in terms of sentence encoding quality, while remaining light and fast. It seems perfect for our **chatbot** and for **similarity search**.

Once the model has been chosen, let's add its dependency to the pom.xml:

```xml
<dependency>
  <groupId>dev.langchain4j</groupId>
  <artifactId>langchain4j-embeddings-all-minilm-l6-v2</artifactId>
  <version>${langchain4j.version}</version>
</dependency>
```


In the Spring configuration class
[AssistantConfiguration](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/AssistantConfiguration.java),
let's declare a bean of type [EmbeddingModel](https://docs.langchain4j.dev/tutorials/rag#embedding-model):

```java
@Bean
EmbeddingModel embeddingModel() {
    return new AllMiniLmL6V2EmbeddingModel();
}
```


The veterinary data is ingested in less than a second when the Petclinic application starts, by the
[EmbeddingStoreInit](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/EmbeddingStoreInit.java)
class:

```java
@Component
public class EmbeddingStoreInit {

    private final Logger logger = LoggerFactory.getLogger(EmbeddingStoreInit.class);

    private final InMemoryEmbeddingStore<TextSegment> embeddingStore;

    private final EmbeddingModel embeddingModel;

    private final VetRepository vetRepository;

    public EmbeddingStoreInit(InMemoryEmbeddingStore<TextSegment> embeddingStore, EmbeddingModel embeddingModel,
          VetRepository vetRepository) {
       this.embeddingStore = embeddingStore;
       this.embeddingModel = embeddingModel;
       this.vetRepository = vetRepository;
    }

    @EventListener
    public void loadVetDataToEmbeddingStoreOnStartup(ApplicationStartedEvent event) {
       Pageable pageable = PageRequest.of(0, Integer.MAX_VALUE);
       Page<Vet> vetsPage = vetRepository.findAll(pageable);

       String vetsAsJson = convertListToJson(vetsPage.getContent());

       EmbeddingStoreIngestor ingestor = EmbeddingStoreIngestor.builder()
          .documentSplitter(new DocumentByLineSplitter(1000, 200))
          .embeddingModel(embeddingModel)
          .embeddingStore(embeddingStore)
          .build();

       ingestor.ingest(new Document(vetsAsJson));
    }

    public String convertListToJson(List<Vet> vets) {
       ObjectMapper objectMapper = new ObjectMapper();
       try {
          // Convert List<Vet> to JSON string
          StringBuilder jsonArray = new StringBuilder();
          for (Vet vet : vets) {
             String jsonElement = objectMapper.writeValueAsString(vet);
             jsonArray.append(jsonElement).append("\n"); // For use of the
                                              // DocumentByLineSplitter
          }
          return jsonArray.toString();
       }
       catch (JsonProcessingException e) {
          logger.error("Problems encountered when generating JSON from the vets list", e);
          return null;
       }
    }

}
```

The EmbeddingStoreInit class calls the
[`VetRepository`](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/vet/VetRepository.java)
to load all the veterinarians from the database, marshals them into one big JSON
[Document](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/data/document/Document.java),
then calls LangChain4j's [EmbeddingStoreIngestor](https://docs.langchain4j.dev/tutorials/rag/#embedding-store-ingestor) class.
This EmbeddingStoreIngestor is configured with the embedding model, the vector store where the embeddings will be saved, and a
[DocumentByLineSplitter](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j/src/main/java/dev/langchain4j/data/document/splitter/DocumentByLineSplitter.java)
in charge of splitting the large JSON document into
[TextSegment](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/data/segment/TextSegment.java)
instances, which is meant to improve the quality of similarity searches and to reduce the size and cost of a prompt sent to the LLM.

Once the EmbeddingStoreIngestor has been built, the `ingest()` method is called to ingest the document.
As the logs below show, the document is split into 33 text segments.
The embeddings are computed on the 33 segments and then stored in the vector database:

```text
EmbeddingStoreIngestor  : Starting to ingest 1 documents
EmbeddingStoreIngestor  : Documents were split into 33 text segments
EmbeddingStoreIngestor  : Starting to embed 33 text segments
EmbeddingStoreIngestor  : Finished embedding 33 text segments
EmbeddingStoreIngestor  : Starting to store 33 text segments into the embedding store
EmbeddingStoreIngestor  : Finished storing 33 text segments into the embedding store
```

## Retrieving embeddings

Now that all the veterinary data is stored in the vector database as embeddings,
let's configure the application so that the chatbot uses this data in its dialogue with the LLM.

To use the RAG features, the `@AiService` interface
[Assistant](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/Assistant.java)
goes through the [RetrievalAugmentor](https://docs.langchain4j.dev/tutorials/rag/#retrieval-augmentor) interface
and [its default implementation](https://docs.langchain4j.dev/tutorials/rag/#default-retrieval-augmentor) provided by LangChain4j.
This interface is responsible for augmenting the `ChatMessage` with relevant content retrieved from one or more data sources,
such as our in-memory vector store.
For an overview of the components handled by the `RetrievalAugmentor`, have a look at the
[diagram in the Advanced RAG section](https://docs.langchain4j.dev/tutorials/rag/#advanced-rag) of the LangChain4j documentation.
It shows the use of a [ContentRetriever](https://docs.langchain4j.dev/tutorials/rag/#content-retriever)
to query a vector store, a full-text search engine, a SQL database or even a web search engine.

In Petclinic, we declare a ContentRetriever bean of type [EmbeddingStoreContentRetriever](https://docs.langchain4j.dev/tutorials/rag#embedding-store-content-retriever),
in charge of retrieving veterinary data from our vector store:

```java
@Bean
EmbeddingStoreContentRetriever contentRetriever(InMemoryEmbeddingStore<TextSegment> embeddingStore,
       EmbeddingModel embeddingModel) {
    return new EmbeddingStoreContentRetriever(embeddingStore, embeddingModel);
}
```

After restarting the Petclinic application and asking the chatbot a question, we can see that LangChain4j extends the user's prompt
by appending to the question the list of veterinarians from the vector store that are semantically close to it:

```text
- method: POST
- url: https://api.openai.com/v1/chat/completions
- headers: [Accept: text/event-stream], [Authorization: Bearer xxx], [User-Agent: langchain4j-openai]
- body: {
  "model" : "gpt-4o",
  "messages" : [ {
    "role" : "system",
    "content" : "You are a friendly AI assistant …"
  }, {
    "role" : "user",
    "content" : "\"I'm looking for a veterinarian who specializes in both radiography and odontology for my pet \"\n\nAnswer using the following information:\n{\"id\":158,\"firstName\":\"Lauren\",\"lastName\":\"Wood\",\"new\":false,\"specialties\":[{\"id\":2,\"name\":\"surgery\",\"new\":false}]}\n{\"id\":159,\"firstName\":\"Gary\",\"lastName\":\"Coleman\",\"new\":false,\"specialties\":[{\"id\":1,\"name\":\"radiology\",\"new\":false},{\"id\":2,\"name\":\"surgery\",\"new\":false}]}\n…"
  } ],
  "temperature" : 0.7, … }

```

## Routing questions

The last topic covered in this article is LangChain4j's **[Query Router](https://docs.langchain4j.dev/tutorials/rag/#query-router)** feature.
Querying the vector store for every question is not necessarily worthwhile.
Take, for example, a simple "Hello" or a question that is only about the owners.  
As its name suggests, a Query Router is **responsible for routing a user query to the appropriate ContentRetriever(s)** **if necessary**.

LangChain4j provides the `DefaultQueryRouter` and `LanguageModelQueryRouter` implementations of the
[QueryRouter](https://github.com/langchain4j/langchain4j/blob/0.35.0/langchain4j-core/src/main/java/dev/langchain4j/rag/query/router/QueryRouter.java)
interface, but developers can also write their own, as we do here.
To determine whether a user's question is about veterinarians, we could have simply searched for the string "vet".
First, this would not have supported multiple languages; second,
we would have queried the vector store if the user had asked us an off-topic question about, say, veterans.
**Who better than an LLM to determine the semantics of the question?**  
The
[VetQueryRouter](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/VetQueryRouter.java)
class makes a first call to the LLM to answer the question "Is the following query related to one or more veterinarians of the pet clinic?".
We ask the LLM to answer yes or no. Its answer determines whether the Embedding Store is needed. There is no need for streaming here.

```java
class VetQueryRouter implements QueryRouter {

    private static final Logger LOGGER = LoggerFactory.getLogger(VetQueryRouter.class);

    private static final PromptTemplate PROMPT_TEMPLATE = PromptTemplate.from("""
          Is the following query related to one or more veterinarians of the pet clinic?
          Answer only 'yes' or 'no'.
          Query: {{it}}
          """);

    private final ContentRetriever vetContentRetriever;

    private final ChatLanguageModel chatLanguageModel;

    public VetQueryRouter(ChatLanguageModel chatLanguageModel, ContentRetriever vetContentRetriever) {
       this.chatLanguageModel = chatLanguageModel;
       this.vetContentRetriever = vetContentRetriever;
    }

    @Override
    public Collection<ContentRetriever> route(Query query) {
       Prompt prompt = PROMPT_TEMPLATE.apply(query.text());

       AiMessage aiMessage = chatLanguageModel.generate(prompt.toUserMessage()).content();
       LOGGER.debug("LLM decided: {}", aiMessage.text());

       if (aiMessage.text().toLowerCase().contains("yes")) {
          return singletonList(vetContentRetriever);
       }
       return emptyList();
    }
}
```


The `VetQueryRouter` is declared in
[AssistantConfiguration](https://github.com/spring-petclinic/spring-petclinic-langchain4j/blob/v3.3.3/src/main/java/org/springframework/samples/petclinic/chat/AssistantConfiguration.java)
using the builder method of the `DefaultRetrievalAugmentor` class:

```java
@Bean
RetrievalAugmentor retrievalAugmentor(ChatLanguageModel chatLanguageModel, ContentRetriever vetContentRetriever) {
    return DefaultRetrievalAugmentor.builder()
       .queryRouter(new VetQueryRouter(chatLanguageModel, vetContentRetriever))
       .build();
}
```


Since Petclinic now uses both the `ChatLanguageModel` and the `StreamingChatLanguageModel`,
the `application.properties` configuration file must be extended:

```properties
langchain4j.open-ai.streaming-chat-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.streaming-chat-model.model-name=gpt-4o
langchain4j.open-ai.streaming-chat-model.log-requests=true
langchain4j.open-ai.streaming-chat-model.log-responses=true
langchain4j.open-ai.chat-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.chat-model.model-name=gpt-4o-mini
langchain4j.open-ai.chat-model.log-requests=true
langchain4j.open-ai.chat-model.log-responses=true
```

In the application logs, a first call is now sent to the LLM before any other call:

```text
- method: POST
- url: https://api.openai.com/v1/chat/completions
- headers: [Authorization: Bearer sk-Qw...MA], [User-Agent: langchain4j-openai]
- body: {
  "model" : "gpt-4o-mini",
  "messages" : [ {
    "role" : "user",
    "content" : "Is the following query related to one or more veterinarians of the pet clinic?\nAnswer only 'yes' or 'no'.\nQuery: \"I'm looking for a veterinarian who specializes in both radiography and odontology for my pet \"\n"
  } ],
  "temperature" : 0.7
}

```

## Conclusion

This article has shown how to integrate LangChain4j into a business application based on Spring Boot.

Let's recap the main LangChain4j features that we used:

1. **AI Service**: declaratively defines the interface between our Java application and an LLM.
1. **Memory**: keeps a history of the conversations between the user and the LLM, with support for multiple users and persistence.
1. **System prompt**: plays an essential role in LLMs because it determines how the models interpret and respond to users' queries.
1. **Tooling** (or **function calling**): allows the LLM to call, if necessary, one or more Java methods of the application.
1. **Streaming**: response delivered progressively, token by token, using Server-Sent Events on the client side.
1. **RAG**: use of an in-memory embedding store to ingest the veterinary data, perform similarity searches
   and augment the user prompt according to a routing rule.

Personally, developing the LangChain4j version of Spring Petclinic allowed me to make a modest contribution to the LangChain4j open source project
(PRs [#49](https://github.com/langchain4j/langchain4j-spring/pull/49), [#50](https://github.com/langchain4j/langchain4j-spring/pull/50),
[#51](https://github.com/langchain4j/langchain4j-spring/pull/51) and [#2000](https://github.com/langchain4j/langchain4j/pull/2000)).

I would like to thank my son Evan for [editing my YouTube video](https://youtu.be/hy2HDMjLr_8).
Thanks also to Antonio Goncalves, Julien Dubois, Guillaume Laforge and Valentin Deleplace for their workshops on LangChain4j with
[Azure OpenAI](https://moaw.dev/workshop/?src=gh:Azure-Samples/azure-openai-rag-workshop-java/docs/workshop-java-quarkus.md)
and [Gemini](https://devfest2024.gdgnantes.com/sessions/hands_on_gemini_with_java_and_langchain4j_on_vertex_ai/).

If you, too, would like to contribute to [Spring Petclinic LangChain4j](https://github.com/spring-petclinic/spring-petclinic-langchain4j),
some [issues](https://github.com/spring-petclinic/spring-petclinic-langchain4j/issues) are waiting for you.
In particular, [issue #10](https://github.com/spring-petclinic/spring-petclinic-langchain4j/issues/10) aims to integrate LLMs other than OpenAI and Azure OpenAI.
Potential candidates include Google Vertex AI Gemini, Ollama and Mistral AI. Any takers?

Resources:

- [Official LangChain4j documentation](https://docs.langchain4j.dev/)
- Git repository [spring-petclinic-langchain4j](https://github.com/spring-petclinic/spring-petclinic-langchain4j)
- [AI Meets Spring Petclinic: Implementing an AI Assistant with Spring AI](https://spring.io/blog/2024/09/26/ai-meets-spring-petclinic-implementing-an-ai-assistant-with-spring-ai-part-i) (Oded Shopen)
- [OpenAI Developer Quickstart](https://platform.openai.com/docs/quickstart)
- [Java client library for OpenAI API](https://github.com/ai-for-java/openai4j)
- [Gemini in Java with Vertex AI and LangChain4j](https://codelabs.developers.google.com/codelabs/gemini-java-developers) (Google Lab)
- [Create your own ChatGPT with Retrieval-Augmented-Generation](https://moaw.dev/workshop/?src=gh:Azure-Samples/azure-openai-rag-workshop-java/docs/workshop-java-quarkus.md) (Microsoft)
