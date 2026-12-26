---
author: Antoine Rey
categories:
  - conference
thumbnail: logo/logo-devoxx-france.png
featureImage: devoxx-france-2024-banniere-generative-ai-avec-java.png
featureImageAlt: Devoxx France 2024 banner - generative AI with Java
usePageBundles: true
date: "2024-04-21T14:27:40+00:00"
toc: true
summary: |-
  ## Beyond simple chatbots

  Conference: [Devoxx France 2024](https://www.devoxx.fr/)<br>Date: April 17, 2024<br>Speakers: [Abdellfetah Sghiouar](https://twitter.com/boredabdel) (Google), [Cédrick Lunven](https://twitter.com/clunven) (DataStax)<br>Format: Deep Dive (3h)<br>
  Slides: [https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/main/slides.pdf](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/main/slides.pdf)<br>YouTube video: [https://www.youtube.com/watch?v=6n8JysFyVA8](https://www.youtube.com/watch?v=6n8JysFyVA8)<br>GitHub repo: [https://github.com/datastaxdevs/conference-2024-devoxx-france](https://github.com/datastaxdevs/conference-2024-devoxx-france)

  In this 3-hour Deep Dive (formerly called a University at Devoxx France), Abdellfetah Sghiouar and Cédrick Lunven explain how to integrate
  generative artificial intelligence (the famous GenAI) into our Java applications, and all this without any expertise in machine learning or Python
  (which is rather convenient). After introducing us to Large Language Models (LLMs) and prompting techniques, they teach us how to code in Java with
  **LangChain4J** and **Spring AI** in order to use Google's **Gemini LLM** in our Java projects.

  The **Retrieval Augmented Generation** (RAG) approach is illustrated by its integration with vector databases such as Apache Cassandra,
  in order to generate answers based on our own data. The Developer Advocates from Google and DataStax give us strategies to minimize
  LLM errors and hallucinations. The more advanced multimodal models (LMMs) will also be introduced.

  **Cédrick** is a Developer Advocate at DataStax<br>10 years ago, Cédrick became known to the community by creating the [**ff4j**](https://ff4j.org/) project.<br>
  In recent years, Cédrick has worked extensively on Cassandra, and contributes to the open source projects Langchain4j and Spring AI.
  I met Cédrick personally through the [**Spring Petclinic Reactive**](https://github.com/spring-petclinic/spring-petclinic-reactive) project.

  **Abdel** is a Developer Advocate at Google<br>A Kubernetes expert, Abdel works in particular on deploying AI solutions on k8s.
  ![Devoxx France 2024 banner - generative AI with Java](/2024/04/utiliser-les-ia-generatives-avec-java/devoxx-france-2024-banniere-generative-ai-avec-java.png)
tags:
  - cassandra
  - devoxx
  - embedding
  - gemini
  - gemma
  - genai
  - java
  - langchain4j
  - llm
  - ollama
  - rag
  - spring-ai
  - vector
title: Using generative AI with Java
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2024/04/using-generative-ai-with-java/

---
## Beyond simple chatbots

Conference: [Devoxx France 2024](https://www.devoxx.fr/)  
Date: April 17, 2024  
Speakers: [Abdellfetah Sghiouar](https://twitter.com/boredabdel) (Google), [Cédrick Lunven](https://twitter.com/clunven) (DataStax)  
Format: Deep Dive (3h)  
Slides: [https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/main/slides.pdf](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/main/slides.pdf)  
YouTube video: [https://www.youtube.com/watch?v=6n8JysFyVA8](https://www.youtube.com/watch?v=6n8JysFyVA8)  
GitHub repo: [https://github.com/datastaxdevs/conference-2024-devoxx-france](https://github.com/datastaxdevs/conference-2024-devoxx-france)

In this 3-hour Deep Dive (formerly called a University at Devoxx France), Abdellfetah Sghiouar and Cédrick Lunven explain how to integrate
generative artificial intelligence (the famous GenAI) into our Java applications, and all this without any expertise in machine learning or Python
(which is rather convenient). After introducing us to Large Language Models (LLMs) and prompting techniques, they teach us how to code in Java with
**LangChain4J** and **Spring AI** in order to use Google's **Gemini LLM** in our Java projects.

The **Retrieval Augmented Generation** (RAG) approach is illustrated by its integration with vector databases such as Apache Cassandra,
in order to generate answers based on our own data. The Developer Advocates from Google and DataStax give us strategies to minimize
LLM errors and hallucinations. The more advanced multimodal models (LMMs) will also be introduced.

**Cédrick** is a Developer Advocate at DataStax  
10 years ago, Cédrick became known to the community by creating the [**ff4j**](https://ff4j.org/) project.  
In recent years, Cédrick has worked extensively on Cassandra, and contributes to the open source projects Langchain4j and Spring AI.
I met Cédrick personally through the [**Spring Petclinic Reactive**](https://github.com/spring-petclinic/spring-petclinic-reactive) project.

**Abdel** is a Developer Advocate at Google  
A Kubernetes expert, Abdel works in particular on deploying AI solutions on k8s.
![Cédrick and Abdel presenting generative AI with Java at Devoxx France 2024](word-image-2270-1.png)  

## Introduction

Abdel highlights Google's leading role in the field of generative AI.

- GenAI emerged in 2017 with Google's invention of the **Transformer** model
- In 2018, Google created the BERT language model, which improved performance in natural language processing (NLP).
- In 2019, creation of [AlphaFold](https://en.wikipedia.org/wiki/AlphaFold), which predicts the 3D structure of a protein from its amino acid sequence.
  Where a PhD student spends their entire studies predicting the structure of one protein, AlphaFold did it for every protein on Earth
- 2019: Google open-sources the **text-to-text Transfer Transformer** model.
- 2021: Google introduces **LaMDA**, a language model designed specifically to improve conversational interactions between humans and AI systems
- 2022: release of the **PaLM** language model
- 2023: release of **PaLM 2**
- 2024: launch of the [**Gemini**](https://en.wikipedia.org/wiki/Gemini_(chatbot)) chatbot (formerly known as Bard)

Abdel continues the presentation with a reminder of the terms used in AI.

AI covers the various techniques used to reproduce human reasoning.

**Machine Learning** (ML) includes **Deep Learning**, which in turn includes **Generative AI**.  
ML requires training data and relies on Data Science.  
GenAI includes **Image Gen** and **LLMs**.

**LLMs** are **neural networks** based on the Transformers architecture. They are able to recognize, predict and generate language.

An LLM generates one word at a time. It computes the probability of the next word using a statistical approach.

How LLMs and generative AI work is particularly well illustrated on the **Financial Times** website: [ig.ft.com/generative-ai](https://ig.ft.com/generative-ai/)

The site [https://lifearchitect.ai/models/](https://lifearchitect.ai/models/) lists the size of many LLMs:

![LLMs listed on lifearchitect.ai](word-image-2270-2.png "LLMs listed on lifearchitect.ai")

**PaLM 2** has **340 billion parameters**.  
For its predecessor PaLM, see the article
[Pathways Language Model (PaLM): Scaling to 540 Billion Parameters for Breakthrough Performance](https://research.google/blog/pathways-language-model-palm-scaling-to-540-billion-parameters-for-breakthrough-performance/)

According to Abdel, LLMs have become widely accessible thanks to the availability of cheaper graphics cards
and the possibility of training your model in the cloud.  
Another hypothesis put forward: investors now believe in AI!

LLM use cases in 2024:

- **Language**: writing text, summarizing, text extraction, building a chat, classification, search, ideation
- **Code**: code generation (boilerplate), code completion (companion/assistant), chat, code conversion
- **Speech**: speech-to-speech (translation), text-to-speech
- **Vision**: image generation, editing, captioning, image Q&A, image search, generating video transcripts (as at Devoxx France 2024 ;-)

Google offers many products grouped together in the **Vertex AI portfolio**:

![Google Vertex AI products](word-image-2270-3.png "Google Vertex AI products")

The first Java demo of this Deep Dive starts with using Vertex AI by adding the Maven dependency `com.google.cloud:google-cloud-vertexai`

![Using Vertex AI in Java](word-image-2270-4.png "Using Vertex AI in Java")

The [Demo01\_VertexClientChat](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/main/devoxx-genai-vertexai-client/src/test/java/devoxx/demo/gemini/Demo01_VertexClientChat.java)
class calls Gemini Pro to answer a few questions:

```java
@Test
void testChat() throws Exception {
    try (VertexAI vertexAI = new VertexAI(GCP_PROJECT_ID, GCP_PROJECT_LOCATION)) {
        GenerateContentResponse response;GenerativeModel model = new GenerativeModel("gemini-pro", vertexAI);
        ChatSession chatSession = new ChatSession(model);response = chatSession.sendMessage("Hello.");
        System.out.println(ResponseHandler.getText(response));response = chatSession.sendMessage("What are all the colors in a rainbow?");
        System.out.println(ResponseHandler.getText(response));response = chatSession.sendMessage("Why does it appear when it rains?");
        System.out.println(ResponseHandler.getText(response));
    }
}
```

A second demo asks the multimodal LLM gemini-pro-vision to describe a photo of a sunset.
The code sends the image and the question to the LLM together.
The Java code depends on the Gemini Java client, and therefore on Vertex AI.  
Excerpt from the
[Demo02\_VertexClientVisionPro](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/main/devoxx-genai-vertexai-client/src/test/java/devoxx/demo/gemini/Demo02_VertexClientVisionPro.java)
class:

```java
@Test
void testVision() throws Exception {
  // Load the image
  byte[] imageBytes;// = Files.readAllBytes(Paths.get(imageName));
  String resourcePath = "/img1.png"; // Resource path in the classpath

  try (InputStream is = Demo02_VertexClientVisionPro.class.getResourceAsStream(resourcePath)) {
    assertThat(is).isNotNull();
    imageBytes = is.readAllBytes();
    System.out.println("Image bytes read successfully. Length: " + imageBytes.length);
    try (VertexAI vertexAI = new VertexAI(GCP_PROJECT_ID, GCP_PROJECT_LOCATION)) {
      GenerativeModel model = new GenerativeModel("gemini-pro-vision", vertexAI);
      GenerateContentResponse response = model.generateContent(
          ContentMaker.fromMultiModalData(
              "What is this image about?",
              PartMaker.fromMimeTypeAndData("image/jpg", imageBytes)
          ));System.out.println(ResponseHandler.getText(response));
    }
  } catch (IOException e) {
    System.out.println("Error reading the image file.");
  }
}
```

## Gemini

Gemini is Google DeepMind's most powerful AI model. It is a multimodal model that can process text, images and video.  
A **Nano version** is being built into **Flutter** in order to use the **phone's** graphics card.  
Gemini 1.5 accepts one million tokens as input, i.e. a book of more than 700,000 words.
We have come a long way from the first prompts, limited to a few hundred words.

![Gemini 1.5](word-image-2270-5.png "Gemini 1.5")

There are 3 addresses where you can try Gemini:

1. [https://console.cloud.google.com/vertex-ai/model-garden](https://console.cloud.google.com/vertex-ai/model-garden)
1. [https://ai.google.dev/](https://ai.google.dev/): requires a key
1. [https://ai.google.dev/examples](https://ai.google.dev/examples)

You can also try a demo on [https://gemini.google.com/app](https://gemini.google.com/app) with a simple Google account.
Example: "How tall is the Eiffel Tower?"

![Screenshot of the Gemini demo on https://gemini.google.com/app (in French)](word-image-2270-6.png "Screenshot of the Gemini demo on https://gemini.google.com/app")

## Gemma

**Gemma** is an open source model made available by Google. Based on Gemini, Gemma can be downloaded from
[HuggingFace](https://huggingface.co/docs/transformers/model_doc/gemma). You can deploy it anywhere and use it from Java.

Abdel continues this talk with a demo of the [bed-time-stories.web.app](https://bed-time-stories.web.app/) webapp, created by Guillaume Laforge,
which generates stories for children. The demo uses Vertex AI. Abdel uses Gemma with a few curl commands to generate a story.  
Cédrick then takes over again.

## Langchain4j

The [**ollama**](https://github.com/ollama/ollama) project lets you run LLMs locally on your dev machine.  
Ollama can be installed on Mac, Linux and Windows: [https://ollama.com/download](https://ollama.com/download)  
Ollama comes with a CLI for pulling an LLM such as `gemma:2b` or `gemma:7b`.
Command to run a model:

> ollama run gemma:7b  
No account needed (but maybe an Nvidia card?)

Once the model is started, you can query it with a simple curl command:

```bash
curl http://localhost:11434/api/generate -d '{
"model": "gemma:7b",
"prompt": "Why is the sky blue?"
}'
```

Rather than going through curl or using a RestTemplate in Java, Cédrick suggests using the
[**Langchain4j**](https://github.com/langchain4j/langchain4j) library to make this request.  
Langchain4j is an implementation of [Langchain](https://www.langchain.com/), a popular library from the Python and JavaScript world.  
The following code is taken from the
[\_21\_GemmaChat](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/main/devoxx-genai-langchain4j/src/test/java/devoxx/demo/_2_gemma/_21_GemmaChat.java)
class:

```java
@Test
void talkWithGemma() {
    ChatLanguageModel gemma = OllamaChatModel.builder()
            .baseUrl("http://localhost:11434/api/")
            .modelName("gemma:7b")
            .build();System.out.println(gemma.generate("Present yourself , the name of the model, who trained you ?"));
}
```

The `ChatLanguageModel` interface comes from `langchain4j-core` and the `OllamaChatModel` class comes from `langchain4j-ollama`.

Langchain4j can handle images. The
[\_14\_ImageModel\_GenerateTest](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-langchain4j/src/test/java/devoxx/demo/_1_vertexai/_14_ImageModel_GenerateTest.java#L17)
class shows how to have the Vertex AI LLM generate a photo of a sunset over a Malibu beach.
This time, we use the `langchain4j-vertex-ai` library with the `VertexAiImageModel` builder.  
Other langchain4j abstraction classes exist: `LanguageModel`, `ImageModel`

[Langchain4j](https://github.com/langchain4j/langchain4j) is the leader providing the theoretical model.
All the LLM providers implement the language model, create a Pull Request and submit it to the community.
Particularly strong in AI, the Chinese contribute as well.  
Here are the LLMs supported by Langchain4j:

![LLMs supported by Langchain4j in 2024](word-image-2270-7.png "LLMs supported by Langchain4j in 2024")

Cédrick continues the talk with a demo using `langchain4j-vertex-ai-gemini` with the `StreamingChatLanguageModel` model
and a call to the `VertexAiGeminiStreamingChatModel` builder.  
See the test
[\_10\_LanguageModelSayHello](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-langchain4j-gemini/src/test/java/devoxx/demo/gemini/_1_vertexai/_10_LanguageModelSayHello.java)

## Spring AI

Younger and developed by the Spring team, the [**Spring AI**](https://spring.io/projects/spring-ai) framework is a competitor of Langchain4j.  
Cédrick shows us a Spring Boot HelloWorld based on Gemini:

```java
@SpringBootTest
class _01_LanguageModel_SayHelloTest {@Autowired
    private VertexAiGeminiChatClient client;@Value("classpath:/prompts/system-message.st")
    private Resource systemResource;@Test
    void roleTest() {
        String request = "Tell me about 3 famous pirates from the Golden Age of Piracy and why they did.";
        String name = "Bob";
        String voice = "pirate";
        UserMessage userMessage = new UserMessage(request);
        SystemPromptTemplate systemPromptTemplate = new SystemPromptTemplate(systemResource);
        Message systemMessage = systemPromptTemplate.createMessage(Map.of("name", name, "voice", voice));
        Prompt prompt = new Prompt(List.of(userMessage, systemMessage));
        ChatResponse response = client.call(prompt);
        System.out.println(response.getResult().getOutput().getContent());
    }}
```

The
[\_01\_LanguageModel\_SayHelloTest](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-springai/src/test/java/devoxx/demo/_01_LanguageModel_SayHelloTest.java)
class shows how to use abstraction classes such as `UserMessage`, `Message`, `Prompt` and `ChatResponse`.  
The LLM configuration is centralized in the `application.properties` file:

```properties
spring.ai.vertex.ai.gemini.projectId=devoxxfrance
spring.ai.vertex.ai.gemini.location=us-central1
spring.ai.vertex.ai.gemini.chat.options.model=gemini-pro
spring.ai.vertex.ai.gemini.chat.options.temperature=0.8
spring.ai.vertex.ai.gemini.chat.options.topK=2
spring.ai.vertex.ai.gemini.chat.options.topP=0.9
spring.ai.vertex.ai.gemini.chat.options.maxTokens=100
#spring.ai.vertex.ai.gemini.credentialsUri=
```

## Prompt engineering

The only command sent to an LLM is a line of text, the famous **prompt**.  
We are given a few best practices for interacting with the LLM:

![Prompt engineering best practices](word-image-2270-8.png "Prompt engineering best practices")

As a constraint, it can be useful to ask the LLM not to answer questions it does not know the answer to. This helps limit hallucinations.
Example of context: _"If you are asked questions that fall outside the objectives you have been given, answer that you don't know."_  
With a long enough prompt, you can often get around the LLM's boundaries.

In addition to this sentence, various parameters are sent to the LLM.

![Configuration parameters of an LLM](word-image-2270-9.png "Configuration parameters of an LLM")

**Temperature**, between 0 and 1: the level of expression given to the LLM  
0: more precise, robotic  
1: creative, hallucinations possible  
The choice of temperature depends on the use case. For a document search, for example, a low temperature is used.

**Top P**, which favors diversity and creativity.  
Up to how many words you can put in the answers with a degree of probability  
Specify a low value for less random answers and a higher value for more random answers

**Top K**, similar to Top P, but less dynamic

**Tokens:** size of the response  
The longer the response, the higher the cost and the lower the precision.

Advanced prompt engineering techniques help you write better prompts.

**Few-Shot Learning**  
We send the LLM a few examples so that it better understands what we want to ask it.

![Few-Shot Learning](word-image-2270-10.png "Few-Shot Learning")

**Chain of Thoughts**

Chain of thought: provide a line of reasoning so that the LLM finds the result.

![Chain of Thoughts](word-image-2270-11.png "Chain of Thoughts")

**CoT + Self consistency**  
The LLM uses several lines of reasoning and selects the final answer based on the largest number of similar answers.

![CoT + Self consistency](word-image-2270-12.png "CoT + Self consistency")

## ReAct

LLMs can now call external systems, such as connecting to Bing or calling a weather service.

## Prompt best practices

We are given 10 prompt engineering best practices:

1. One example is worth 100 instructions
2. DARE Determine Appropriate Response
    - Roles, Personas, Audience: your vision
    - Objectives: your mission
    - Scope: if you don't know, tell me!
3. Adapt the temperature to the use case
4. Use detailed natural language to unveil a chain of prompts
5. Structure your prompts. Order matters. Cédrick recommends telling the prompt what the objective is
6. Responsible AI and filters: when you remove the filters from an open source LLM, you can be in for some big surprises
   (e.g. unlocking the instructions for building a bomb).
7. Test, Measure, Improve, Repeat: review by the same LLM or even by other LLMs
8. Be specific, no open questions. Set limits (e.g. 500 characters). Otherwise the context dilutes the question
9. Review from multiple people
10. Detailed algorithms and reasoning problems

## Prompt template

Java lets you use prompt templates. Cédrick compares a template to a box with holes in it, a Word mail merge, a Velocity template or a Mustache template.  
For this purpose, Langchain4j and Spring AI both provide a **PromptTemplate** class  
The
[\_16\_PromptTemplateTest](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-langchain4j/src/test/java/devoxx/demo/_1_vertexai/_16_PromptTemplateTest.java)
class gives an example of its use:

```java
@Test
void prompt() {
    PromptTemplate promptTemplate = PromptTemplate.from("""
        Explain me why a {{profile}} should attend conference {{conference}}.
        The conference is on {{current_date}} at {{current_time}} with {{current_date_time}}
        """);Map<String, Object> variables = new HashMap<>();
    variables.put("profile", "Java Developer");
    variables.put("conference", "Devoxx France");Prompt prompt = promptTemplate.apply(variables);
    Response<String> response = getLanguageModel("text-bison").generate(prompt);
    System.out.println(response.content());
}
protected LanguageModel getLanguageModel(final String modelName) {
    return VertexAiLanguageModel.builder()
            .project(GCP_PROJECT_ID)
            .endpoint(GCP_PROJECT_ENDPOINT)
            .location(GCP_PROJECT_LOCATION)
            .publisher(GCP_PROJECT_PUBLISHER)
            .modelName(modelName)
            .build();
}
```

## Limitations of LLMs

An LLM:

- has a knowledge cutoff date
- does not have access to the company's document base
- can hallucinate if it is not prompted properly
- accepts a limited number of input tokens
- is slow to respond

To use your own knowledge, you need **Retrieval-Augmented Generation** (RAG)

## Vector search

To enrich an LLM's data, you have to store it in a **vector database**.  
Before that, you have to convert it into vectors. This is the moment when you need to dig up your memories of math class.

![Illustration of how data is stored in a vector database](word-image-2270-13.png)  
A vector has a direction and a length.  
It is represented in a multi-dimensional space.  
Depending on the model (video, text, image), the dimension used is not the same.  
The length of a vector is called the norm and is calculated as the square root of the sum of the squared coefficients.  
In a 3D space, the sphere has a norm of \|v\|=1  
The vector that represents a piece of data is called an **Embedding**.

The prompt is also turned into a vector.  
We look for vectors that are close to each other. This requires computing a **similarity** between 2 vectors.  
In math, there are several ways to compute a distance. A slide is worth a thousand words:

![Slide showing the methods for computing the distance between vectors](word-image-2270-14.png)

The best known is the **Euclidean distance**. It is called **L2** and requires a lot of computation.  
Cédrick points out that the dimension of the vectors in a vector database is often a multiple of 384.  
Vector databases more commonly use the distance named "Angular distance" or "**cosine** similarity"

Each database implements its own formula. What matters most is finding the closest vectors.
The simplest approach is to work on the unit sphere. I'll let you enjoy this:

![Mathematical representation of cosine similarity on the unit sphere](word-image-2270-15.png)

These calculations produce a lot of zeros after the decimal point. In practice, vector databases work with `float` values:
this precision is enough to rank vectors by proximity.  
The metric to use depends on the use case.

**k-Nearest Neighbors** (kNN) is a fundamental technique in the field of **Vector Search**.
It finds the k vectors closest to a query vector in a vector space. The speakers invite us to read the article
[K Nearest Neighbor Classification - Animated Explanation for Beginners](https://machinelearningknowledge.ai/k-nearest-neighbor-classification-simple-explanation-beginners/)

The **similarity calculations** used to find the closest vectors take a long time, hence the need to approximate.
**Approximate Nearest Neighbors** (ANN) is a set of techniques that aim to identify the k nearest neighbors of a query vector
in a high-dimensional vector space, but introducing an **approximation** to gain efficiency.

Datasets are partitioned in a proximity graph.  
Each point of the graph is a vector. The edge is the distance (computed when the vector is saved).

Naturally, many vector databases such as [qdrant](https://github.com/qdrant/qdrant) and [milvus](https://milvus.io/) have moved into the embeddings space.
Existing NoSQL and relational databases have also started supporting vectors. Examples include [pgvector](https://github.com/pgvector/pgvector) on PostgreSQL,
Elasticsearch, Neo4j (which was already doing graphs) and also Apache Cassandra.

## Cassandra

Cassandra is an OSS database governed by the Apache Foundation.  
It is a tabular database, which means that you cannot do joins in a select and that you have to think about querying
as soon as you save the data, by denormalizing it.  
Cassandra would make a perfect adjacency matrix.  
The nodes are distributed and hold between 2 and 4 TB of data. Adding a node requires redistributing the data.
Cassandra scales very well. The data is replicated.

Version 5 of Cassandra introduces the new **Vector** type:

```sql
CREATE TABLE IF NOT EXISTS vsearch.products (
  id int PRIMARY KEY,
  name TEXT,
  description TEXT,
  item_vector VECTOR<FLOAT, 5> //5-dimensional embedding
);
```

As well as a new storage-attached index called **StorageAttachedIndex**:

```sql
CREATE CUSTOM INDEX IF NOT EXISTS ann_index
ON vsearch.products(item_vector)
USING 'StorageAttachedIndex';
```

**ANN** is a family of approximate search algorithms.  
The **ANN OF** operator lets you efficiently run ANN searches on your data in a CQL query:

```sql
SELECT * FROM vsearch.products
ORDER BY item_vector ANN OF [0.15, 0.1, 0.1, 0.35, 0.55]
LIMIT 1;
```

The [ann-benchmarks.com](https://ann-benchmarks.com/) site compares the raw performance of approximate nearest neighbor search algorithms.

Today, almost all databases use the **HNSW** technique (which stands for Hierarchical Navigable Small World) with Vector Indexes stored in several layers:
Lucene (Elastic, Solr, OpenSearch, MongoDB), Weaviate, Qdrant, PGVector.

Lucene had already implemented the HNSW algorithm. The Cassandra team used it in Cassandra.
A major problem with using it is that Java consumes a lot of memory,
especially as the dataset and sharding grow. The Cassandra engineers therefore worked on another solution.  
As a first step, Cassandra tested the **DiskANN** algorithm (a paper implemented by Microsoft in C++).
They rewrote it in Java and named it [**jVector**](https://github.com/jbellis/jvector).
The jVector project uses Java 21 and the new Vector API from Project Panama, which makes it possible to take advantage of SIMD instructions.

**Vamana** stores the graph in a single layer and creates more links than necessary. Distances are precomputed at indexing time.
Whole vectors are no longer loaded into memory, but smaller pieces of data, the **centroids**, and this is done through quantization.
Instead of working with a Vector, we use **centroids**.

Most of the time, in business use cases, a vector search is not enough.
You also need to make use of metadata: indexing date, author, taking access rights into account...  
Recommended reading:
[5 Hard Problems in Vector Search, and How Cassandra Solves Them](https://thenewstack.io/5-hard-problems-in-vector-search-and-how-cassandra-solves-them/)

To choose a vector database, Cédrick advises architects to use the [Vector DB Comparison](https://superlinked.com/vector-db-comparison) tool

Let's go back to our favorite IDE to show how to use **Langchain4j** and **Cassandra**.  
Cédrick uses the new abstraction class: `EmbeddingModel`  
You give it text and it outputs a vector.

Code excerpt from the
[\_51\_EmbeddingModel](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-langchain4j/src/test/java/devoxx/demo/_5_vectorsearch/_51_EmbeddingModel.java#L10)
class:

```java
@Test
void testEmbeddingModel() {
    Response<Embedding> embedding = getEmbeddingModelGecko().embed("Hello, World!");
    log.info("Dimension: {}", embedding.content().dimension());
    log.info("Vector: {}", embedding.content().vectorAsList());
}protected EmbeddingModel getEmbeddingModelGecko() {
    return VertexAiEmbeddingModel.builder()
            .project(GCP_PROJECT_ID)
            .endpoint(GCP_PROJECT_ENDPOINT)
            .location(GCP_PROJECT_LOCATION)
            .publisher(GCP_PROJECT_PUBLISHER)
            .modelName("textembedding-gecko@001")
            .build();
}
```

Data modeling with Cassandra is complex. So, to make modeling easier, using [Cassio](https://cassio.org/) is recommended.

Next comes the
[\_54\_CassandraVectorStore](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-langchain4j/src/test/java/devoxx/demo/_5_vectorsearch/_54_CassandraVectorStore.java#L18)
demo, showing how to use tags to filter queries. The **EmbeddingStore** class takes center stage.

```java
@Test
void langchain4jEmbeddingStore() {
    // I have to create a EmbeddingModel
    EmbeddingModel embeddingModel = getEmbeddingModelGecko();// Embed the question
    Embedding questionEmbedding = embeddingModel
            .embed("We struggle all our life for nothing")
            .content();// We need the store
    EmbeddingStore<TextSegment> embeddingStore = new CassandraCassioEmbeddingStore(
            getCassandraSession(), TABLE_NAME, EMBEDDING_DIMENSION);// Query (1)
    log.info("Querying the store");
    embeddingStore
            .findRelevant(questionEmbedding, 3, 0.8d)
            .stream().map(r -> r.embedded().text())
            .forEach(System.out::println);// Query with a filter(2)
    log.info("Querying with filter");
    embeddingStore.search(EmbeddingSearchRequest.builder()
            .queryEmbedding(questionEmbedding)
            .filter(metadataKey("author").isEqualTo("nietzsche"))
            .maxResults(3).minScore(0.8d).build())
            .matches()
            .stream().map(r -> r.embedded().text())
            .forEach(System.out::println);}
```

In production, some features are still missing, for example to refresh the data in the vector database while optimizing the cost.

To date, not all vector databases are able to implement every Langchain4j filter.
The Cloud distribution of Cassandra, named [AstraDB](https://www.datastax.com/products/datastax-astra), adds the missing filters.

## Retrieval Augmented Generation (RAG)

The Retrieval Augmented Generation (RAG) process consists of optimizing the output of an LLM. There are 2 types of RAG: naive and advanced.

A vector of dimension 1000 cannot store an entire document. So the document is split into chunks. There are several chunking techniques.  
Preprocessors start by reading the documents (for example with [Apache Tika](https://tika.apache.org/) and [Apache PDFBox](https://pdfbox.apache.org/)),
remove the tags and normalize the encoding (UTF-8). The aim is to keep only the raw text. Each file extension (e.g. markdown) requires a parser.  
On OpenAI, you can put between 256 and 512 tokens per vector of dimension 1536.  
To preserve the context, the segments must overlap.

![Diagram of the preprocessing pipeline for document vectorization](word-image-2270-16.png)

A tip for saving the segment: add a hash to the document's metadata, which avoids reindexing it for nothing.

Another demo, based on the test
[\_62\_NaiveRag\_RetrievalTest](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-langchain4j/src/test/java/devoxx/demo/_6_rag/_62_NaiveRag_RetrievalTest.java)
and showing how to use langchain4j's **ContentRetriever** and **Assistant** interfaces:

```java
@Test
void shouldRetrieveContent2() {ContentRetriever contentRetriever = EmbeddingStoreContentRetriever.builder()
            .embeddingStore(new AstraDbEmbeddingStore(getCollectionRAG()))
            .embeddingModel(getEmbeddingModelGecko())
            .maxResults(2)
            .minScore(0.5)
            .build();// configuring it to use the components we've created above.
    Assistant ai = AiServices.builder(Assistant.class)
            .contentRetriever(contentRetriever)
            .chatLanguageModel(getChatLanguageModelChatBison())
            .chatMemory(MessageWindowChatMemory.withMaxMessages(10))
            .build();String response = ai.answer("Who is Johnny?");
    System.out.println(response);
}
```

**Advanced RAG** consists of providing a **query router**, useful for example for separating tenants' queries, making use of document confidentiality levels...

During long discussions, you can hit the limits of the LLM. It is then possible to summarize the conversation history.
This relies on Query Transformers and langchain4j's **CompressingQueryTransformer** class.

When there are several results, they have to be aggregated with Query Aggregators. **Reranking** algorithms can use other algorithms.
The star of reranking is called [Cohere](https://cohere.com/rerank).  
The test class
[\_66\_AdvancedRag\_QueryReranking](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-langchain4j/src/test/java/devoxx/demo/_6_rag/_66_AdvancedRag_QueryReranking.java)
gives an example of its use:

```java
@Test
void shouldRerankResult() {// Re Ranking
    ScoringModel scoringModel = CohereScoringModel.withApiKey(System.getenv("COHERE_API_KEY"));ContentAggregator contentAggregator = ReRankingContentAggregator.builder()
            .scoringModel(scoringModel)
            .minScore(0.8)
            .build();RetrievalAugmentor retrievalAugmentor = DefaultRetrievalAugmentor.builder()
            .contentRetriever(createRetriever("/johnny.txt"))
            .contentAggregator(contentAggregator)
            .build();Assistant assistant =  AiServices.builder(Assistant.class)
            .chatLanguageModel(getChatLanguageModelChatBison())
            .retrievalAugmentor(retrievalAugmentor)
            .chatMemory(MessageWindowChatMemory.withMaxMessages(10))
            .build();System.out.println( assistant.answer("Tell me 10 things about Johnny"));
}
```

Note the use of langchain4j's **RetrievalAugmentor** and **ScoringModel** interfaces.

## Function calling and semantic search

This talk ends with a demonstration of langchain4j's concept of a **Tool**.  
To get the weather in Paris, Gemini knows that there is an API for retrieving the weather.  
In Java, you annotate a method with `@Tool`, which allows the LLM to call this tool when it is asked to add two numbers.  
Excerpt from the test class
[\_71\_CallFunctionTest](https://github.com/datastaxdevs/conference-2024-devoxx-france/blob/1a165925c1aca64548d0d86a9ca936653d61680d/devoxx-genai-langchain4j-gemini/src/test/java/devoxx/demo/gemini/_7_functions/_71_CallFunctionTest.java):

```java
static ChatLanguageModel model= VertexAiGeminiChatModel.builder()
        .project(GCP_PROJECT_ID)
        .location(GCP_PROJECT_LOCATION)
        .modelName("gemini-pro")
        .build();static class Calculator {
    @Tool("Adds two given numbers")
    double add(double a, double b) {
        System.out.printf("Called add(%s, %s)%n", a, b);
        return a + b;
    }
}interface Assistant {
    String chat(String userMessage);
}@Test
void testFunctionCalling1() {Calculator calculator = new Calculator();Assistant assistant = AiServices.builder(Assistant.class)
            .chatLanguageModel(model)
            .chatMemory(MessageWindowChatMemory.withMaxMessages(10))
            .tools(calculator)
            .build();String answer = assistant.chat("How much is 754 + 926?");
    System.out.println(answer);
}
```
