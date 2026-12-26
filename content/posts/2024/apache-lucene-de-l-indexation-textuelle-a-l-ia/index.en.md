---
author: Antoine Rey
categories:
  - conference
date: "2024-04-21T15:26:06+00:00"
toc: true
thumbnail: logo/logo-apache-lucene.svg
featureImage: Lucian_at_DevoxxFr2024.jpeg
usePageBundles: true
summary: |-
  Conference: [Devoxx France 2024](https://www.devoxx.fr/)<br>
  Date: April 19, 2024<br>
  Speaker: [Lucian Precup](https://twitter.com/lucianprecup) ([Adelean](https://www.adelean.com/))<br>
  Format: Tools in action (30 min)

  At this 12th edition of Devoxx France, I had the pleasant surprise of seeing 4 former colleagues give a talk:
  [Guillaume Darmont](https://www.devoxx.fr/schedule/talk/?id=20254) on Java Flight Recorder and Java Mission Control,
  [Florian Boulay](https://www.devoxx.fr/schedule/speaker-details/?id=38855) on emacs,
  [Stéphane Landelle](https://www.devoxx.fr/schedule/speaker-details/?id=44309) on Netty
  and [Lucian Precup](https://www.devoxx.fr/schedule/talk/?id=29378) on Lucene.
  With Lucian, I worked on implementing Elasticsearch in a business application at the heart of a large company's information system.
  That was more than 10 years ago. I still remember Lucian, a search engine expert, explaining to me what an inverted index is.

  Lucian starts by polling the audience. Notably, nobody in the room uses a search engine that is not based on
  [**Apache Lucene**](https://lucene.apache.org/), the technology behind thousands of search engines.
  Lucian is going to take us through its history.

  Part of the Apache Foundation since 2001, Apache Lucene is now more than 22 years old.
  It is an Open Source project of the Apache Foundation, still maintained and even very active.
  That is quite rare in the OSS world, where many projects come and go.

  ![Lucian presenting Apache Lucene at Devoxx France 2024](/2024/04/apache-lucene-de-l-indexation-textuelle-a-l-ia/Lucian_at_DevoxxFr2024.jpeg)
tags:
  - devoxx
  - ia
  - lucene
  - rag
title: 'Apache Lucene: from text indexing to AI'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2024/04/apache-lucene-from-text-indexing-to-ai/

---
Conference: [Devoxx France 2024](https://www.devoxx.fr/)  
Date: April 19, 2024  
Speaker: [Lucian Precup](https://twitter.com/lucianprecup) ([Adelean](https://www.adelean.com/))  
Format: Tools in action (30 min)

At this 12th edition of Devoxx France, I had the pleasant surprise of seeing four former colleagues give a talk:
[Guillaume Darmont](https://www.devoxx.fr/schedule/talk/?id=20254) on Java Flight Recorder and Java Mission Control,
[Florian Boulay](https://www.devoxx.fr/schedule/speaker-details/?id=38855) on emacs,
[Stéphane Landelle](https://www.devoxx.fr/schedule/speaker-details/?id=44309) on Netty
and [Lucian Precup](https://www.devoxx.fr/schedule/talk/?id=29378) on Lucene.
With Lucian, I worked on implementing Elasticsearch in a business application at the heart of a large company's information system.
That was more than 10 years ago. I still remember Lucian, a search engine expert, explaining to me what an inverted index is.

Lucian starts by polling the audience. Notably, nobody in the room uses a search engine that is not based on
[**Apache Lucene**](https://lucene.apache.org/), the technology behind thousands of search engines.
Lucian is going to take us through its history.

Part of the Apache Foundation since 2001, Apache Lucene is now more than 22 years old.
It is an Open Source project of the Apache Foundation, still maintained and even very active.
That is quite rare in the OSS world, where many projects come and go.

Lucian explains the reasons for the longevity of Lucene, which is developed in Java:

1. It brings together a community of enthusiasts
2. It makes many business use cases possible

On X / Twitter, Lucian has been following the Lucene contributors since 2010 and regularly sees very impressive improvements being announced.  
![Tweets from Apache Lucene contributors followed by Lucian since 2010](word-image-2298-2.jpeg)

For a long time, Lucene was the OSS project that uncovered the most bugs in the JVM.
The latest notable improvement in Lucene is that it takes advantage of the [Vector API](https://www.baeldung.com/java-vector-api)
to improve performance by using the SIMD instructions of processors.

Lucian regularly attends the global conference on search: [Berlin Buzzwords](https://2024.berlinbuzzwords.de/).

Every year, Uwe Schindler or a colleague announces what is new in Lucene.  
Lucian bets that in 2031 there will still be a talk on Apache Lucene. It's a date!

Lucene has powered:

- **Apache Nutch**: laid the foundations of Hadoop
- **Apache Solr**: enterprise search server
- **Elasticsearch**: search engine
- **MongoDB Atlas Search**: cloud-native enterprise search engine based on MongoDB
- **OpenSearch**: fork of Elasticsearch 7 created by Amazon
- The Adelean solutions **a2** and **all.site**

Lucian continues by presenting the fundamental concepts of Lucene.

## Inverted index

The inverted index is the founding concept of Lucene.
Lucian takes the example of 3 documents to index:

- **D1**: "all economic sectors, from retail to the automotive sector and the energy sector, are affected."
- **D2**: "New car registrations in France rose by 0.9% in raw figures in July."
- **D3**: "They rely on technologies that France masters industrially and economically."

These sentences are tokenized into terms, then stored in a so-called inverted index.
This index looks like a Map whose keys are the terms and whose values are all the items referencing the token.

![Diagram of the Lucene inverted index: terms and referenced documents](word-image-2298-3.jpeg)

Refinements are possible: removing uppercase letters, stemming (handling singular and plural), stopwords (such as articles)...

![Illustration of the refinements in the Lucene analysis pipeline: ASCII folding and lowercasing](word-image-2298-4.jpeg)

An inverted index is extremely efficient, and boolean searches are very fast.  
This very first version of Lucene would be a good exercise for a job candidate, a student or even ChatGPT.

Lucene kept evolving to support **autocompletion** with **nGram**.
An index is specially created with all the steps of an autocompletion (this index could be large, so it is compressed).

![Illustration of nGram autocompletion in Apache Lucene](word-image-2298-5.jpeg)

Funnily enough, the first versions of Lucene did not support numbers.
You had to use pseudo-numbers with padding and compare strings. Example: "00001" < "00004"

This feature was added in response to the needs of e-commerce sites.

New features followed, such as facets, nested facets, facets with ranges...
**Lucene 4**: introduction of columnar storage with **DocValues**  
This gives excellent performance for sorting and aggregations, which are very popular use cases in monitoring and observability tools.
Lucene can therefore store data in columns.

Then came the need to search spatial data.
This is a complex subject if you want to be fast. It requires special structures: Geo Point type, Geo Shape...

![Illustration of spatial search in Lucene (GeoPoint, GeoShape)](word-image-2298-6.jpeg)  
Lucene has become a spatial database, perhaps one of the best-performing ones according to Lucian?

Lucene has offered **vector search** since version 9.0, released in late 2021.
The arrival of **Generative AI** put it in the spotlight. Vectorization represents documents as numbers in a mathematical space,
which makes them easier for algorithms to analyze and process. Each element in this vector represents a characteristic of the document.  
Lucene can classify documents (text or images) in a vector database.  
![Illustration of vector search in Lucene for generative AI](word-image-2298-7.jpeg)

![Vectorization of animals in a 3-dimensional space: size, friendliness, intelligence](word-image-2298-8.jpeg)

Lucene supports several hundred dimensions. Vector Search is now possible thanks to the vector representation of a text.
The words "clementine" and "mandarin" can then be positioned in the same place (no more need for synonyms).

There are **2 types of** **vectors**: **sparse** and **dense**.  
Sparse vectors are cheaper.
The vector is added to the transformed document, and a similarity algorithm is used to find the most relevant document.

Example of "Term expansion":  
![Example of Term expansion in Apache Lucene](word-image-2298-9.jpeg)

## Retrieval Augmented Generation (RAG)

RAG is Lucene's answer to ChatGPT. Lucian points out that ChatGPT has no real-time knowledge.
For example, the knowledge of ChatGPT 3.5 stops in January 2022; it does not know LangChain4j, which is too recent.
These LLMs are programmed to generate words, hence the hallucinations. They force themselves to answer.

One solution is retrieval-augmented text generation.  
RAG combines a search engine and an LLM.

![Diagram of RAG (Retrieval-Augmented Generation) combining a search engine and an LLM](word-image-2298-10.jpeg)

With User Queries, full-text search is no longer used.

## **RAG time workshop**

The Hands-On Lab [RAGtime : Discuter avec vos propres données](https://www.devoxx.fr/en/schedule/talk/?id=29366)
(RAGtime: chatting with your own data) was devoted to the buzzword of 2024.

![RAG time slide: the question and the business data feed the prompt sent to the LLM](word-image-2298-11.jpeg)

## Resources

To wrap up on Lucene, here are some resources recommended by Lucian:

- The book [AI Powered Search](https://www.manning.com/books/ai-powered-search), Trey Grainger, Doug Turnbull, Max Irwin (Manning)
- Articles from the blog of the company Adelean
  - [Diving into NLP with the Elastic Stack](https://www.adelean.com/en/blog/20230401_nlp_for_search/), Pietro Mele
  - [From voice to text, the power of the Open Source ecosystem - return on the OSXP conference](https://www.adelean.com/en/blog/20211201_voice_to_text_opensource_experience/),
    Lucian Precup
  - [Understanding the differences between sparse and dense semantic vectors](https://www.adelean.com/en/blog/20240131_vectors_sparse_and_dense/), Pietro Mele
  - [NLP in OpenSearch](https://www.adelean.com/en/blog/20230618_nlp_for_opensearch/), Pietro Mele
