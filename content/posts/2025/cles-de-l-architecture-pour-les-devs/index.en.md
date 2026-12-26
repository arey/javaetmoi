---
author: Antoine Rey
categories:
  - experience-report
date: "2025-04-22T17:54:32+00:00"
thumbnail: logo/logo-devoxx-france.png
featureImage: word-image-2508-1.jpeg
usePageBundles: true
summary: |-
  Conference: [Devoxx France 2025](https://www.devoxx.fr/)<br>
  Date: April 17, 2025<br>
  Speakers: [Cyrille Martraire](https://www.linkedin.com/in/martraire/?originalSubdomain=fr) (Arolla),
  [Eric Le Merdy](https://www.linkedin.com/in/eric-le-merdy-bb60704/?originalSubdomain=fr) (QuickSign)
  standing in for [Christian Sperandio](https://www.linkedin.com/in/christian-sperandio-25182a12) (Arolla)<br>
  Format: Conference talk (45 min) / [YouTube replay](https://www.youtube.com/watch?v=ZoYDxF_7LoI&t=528s)

  The **goal** of this talk is to **open doors** by handing us the **keys to architecture**.
  Eric had to replace Christian at very short notice to back up Cyrille. <br>
  It starts with an observation. Over the **last ten years**, **systems** have changed: they have become **modular** and more and more **distributed**.
  The modularity made possible by the cloud lets us spread the load.
  There are **more** **and more interconnections between application building blocks**. <br>
  **Architecture is always on the move**, constantly evolving. <br>
  ![Cyrille Martraire and Eric Le Merdy on stage at Devoxx France 2025](/2025/04/cles-de-l-architecture-pour-les-devs/word-image-2508-1.jpeg)

  What do we need to know? For a start, we will never know everything, and we will have to live with that. Nobody knows everything.
  Not even the most seasoned architect.

  As a common thread, Cyrille and Eric use a **real-life example** from the world of **telecommunications**. <br>
  As for the requirements, the client specifies that the **system** will **receive files every minute** and must **process them every 15 minutes**.
  Context: these files come from telecom equipment.
tags:
  - architecture
  - devoxx
title: The keys to architecture for developers
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2025/04/keys-to-architecture-for-developers/

---
Conference: [Devoxx France 2025](https://www.devoxx.fr/)  
Date: April 17, 2025  
Speakers: [Cyrille Martraire](https://www.linkedin.com/in/martraire/?originalSubdomain=fr) (Arolla),
[Eric Le Merdy](https://www.linkedin.com/in/eric-le-merdy-bb60704/?originalSubdomain=fr) (QuickSign)
standing in for [Christian Sperandio](https://www.linkedin.com/in/christian-sperandio-25182a12) (Arolla)  
Format: Conference talk (45 min) / [YouTube replay](https://www.youtube.com/watch?v=ZoYDxF_7LoI&t=528s)

The **goal** of this talk is to **open doors** by handing us the **keys to architecture**.
Eric had to replace Christian at very short notice to back up Cyrille.  
It starts with an observation. Over the **last ten years**, **systems** have changed: they have become **modular** and more and more **distributed**.
The modularity made possible by the cloud lets us spread the load.
There are **more** **and more interconnections between application building blocks**.  
**Architecture is always on the move**, constantly evolving.

What do we need to know? For a start, we will never know everything, and we will have to live with that. Nobody knows everything.
Not even the most seasoned architect.

As a common thread, Cyrille and Eric use a **real-life example** from the world of **telecommunications**.  
As for the requirements, the client specifies that the **system** will **receive files every minute** and must **process them every 15 minutes**.
Context: these files come from telecom equipment.

First question to ask: "Is it possible to synchronize the timing?"  
The client's answer: "No, it isn't."  
The central building block is named **Aggregator**.  
![C4 context diagram of the system](word-image-2508-2.png)

The corresponding [C4 context diagram](https://c4model.com/diagrams/system-context):

![C4 context diagram of the application](word-image-2508-3.png)

The **first key** given in this talk: start by **identifying the problem**.  
How to apply it: what is the goal? Here, it is to aggregate the data received.  
This first key may seem obvious: think about the problem before thinking about the solution.
The well-known adage applies: "a problem well stated is a problem half solved".

Once the problem is clearly identified, the next step is to take into account the many
[**Software** **Quality Attributes**](https://softwaremill.com/the-importance-of-software-quality-attributes/),
which include cost, performance, security and even developer sourcing.
The full list is available in [arc42-templates](http://github.com/arc42/arc42-template) and [FAQ C-1-2](https://faq.arc42.org/questions/C-1-2/).

Let's now look at the constraints of the system.  
1st constraint: **availability**  
Always up to receive data. Data computed every 15 minutes.

2nd constraint: **performance**  
The initial requirement mentioned receiving one file per minute. Questioning the business reveals that there is one file per piece of equipment.
Given that there are 50 pieces of equipment, that would make 50 files. Not quite, since each piece of equipment has 40,000 sensors.
In total, that is 400 million data points per minute, or **6 billion data points** that the system will have to aggregate every 15 minutes.  
![Quality Attributes Clusters](word-image-2508-4.png)  
The aggregation formula is complicated; it is not just simple additions.  
The business would like the computation to be instantaneous. By playing on the financial cost of such a requirement,
Eric managed to negotiate a processing time of 2 minutes max with the client.
This duration is acceptable given the need: anticipating failures and raising alerts.

The **second key** given in this talk: **negotiate**, **study** and **educate** people.  
There is no need to systematically put transactional consistency everywhere.

Technical constraints guide us in defining the technical architecture. This approach is not at odds with **DDD**.
In our example, there is a correlation between the technical constraints and the split into subdomains.  
We can identify **2 subdomains**: parsing during ingestion, and computing statistics.

We are given a **third key**: **think modular** to tackle the problem.

Let's now see how to implement these 2 subdomains.  
We could go for 2 services. But as a first step, Eric suggests **starting with a single service**, which is **simpler** and **easier to implement** and ship.
However, to prepare for a possible future decoupling, we use the pragmatic **modular monolith** approach.
A fine exercise in **frugality**: a distributed solution is replaced by a monolith.

![Modular monolith](word-image-2508-5.png)

Architecture is thought out at different levels, and by several people.  
![Architectural perspectives](word-image-2508-6.png)  
Enterprise architects often have a global, big-picture view. Developers, for their part, take more interest in the technologies.  
A piece of advice, keep this goal in mind: get along well with everyone.

The different types of architecture all have their pros and cons. Here are the ones that could have been chosen:

1. **Microservices**: modularity all the way
1. **Modular monolith**: makes it easier to split into microservices
1. **Function as a Service**
1. [**Big Ball of Mud**](https://www.laputan.org/mud/mud.html): a monolith with a spaghetti architecture

Among the technical constraints, the real **risk** is keeping the **data aggregation processing time** under 2 minutes.
The first step is to remove this risk. We need to remove it and start developing.

![Integration options between modules 1](word-image-2508-7.png)

![Integration options between modules 2](word-image-2508-8.png)

Being **reversible**, **architecture no. 2 is selected**, with a **hexagonal** approach.
We stay pragmatic: the two subdomains talk to each other through function calls within the same JVM.
Cyrille points out that hexagonal architecture requires writing a little more code,
but the 30 seconds it takes to create an interface are not going to slow them down.
It provides cheap options for being reversible and changing the architecture along the way. Decisions are reversible.

![Diagram of the hexagonal architecture selected for the project](word-image-2508-9.png)

A first version of the application is deployed to production. 1 minute goes by, then 2, then 5. We shut everything down. Too long. It doesn't work.
Cyrille invites us to celebrate this finding: **we know that it doesn't work**. And we found out very quickly.

The cause is quickly identified: the monolith's aggregator is single-threaded. 3 solutions are considered:  
**1\. Solution 1**: **single instance** with **multi-threading**. More vCPUs, worker pools.  
![Solution 1: single instance with multi-threading to remove the bottleneck](word-image-2508-10.png)  
**2\. Solution 2**: **multi-instance with pub-sub**. Nothing to do. We rely on a service from the cloud provider.
Key: we recognize the hard problems and delegate them to managed middleware.  
![Solution 2: multi-instance with a pub-sub architecture](word-image-2508-11.png)  
**3\. Solution 3**: combines multi-threading and multi-instance: too complicated and too expensive. Combines all the drawbacks. To be avoided.

Chosen approach: solution 2. Architecture is the art of the **tradeoff**.

![Tradeoff scale between the 3 solutions, with a preference close to the 2 cloud-managed services](word-image-2508-12.png)

The selected solution means the **end of the modular monolith**. We have to move to **microservices**: 2 services, 2 deployments and N instances.

Let's now think about what could go wrong with an **asynchronous pipe**: messages delivered two or three times, lack of resources, lost messages...  
![What could go wrong with pub-sub: quota exceeded, lost, duplicate or out-of-sequence messages](word-image-2508-13.png)  
The cloud provider's guarantees cover some of these problems.  
Cyrille reminds us that a consumer must be **idempotent** to handle duplicate messages.

![Pubsub architecture tradeoffs](word-image-2508-14.png)

Before choosing how to implement the adapter and persist the data (e.g. PostgreSQL vs Redis),
**Eric suggests staying in memory to test quickly in production**. This **makes it possible** to save time and **to** **check the hypotheses**.  
We are going to ship a mock to production. No shame in that. A real trial on real machines with the real data. We use production, the real environment.

![Diagram of a mock deployed to production to quickly validate the hypotheses](word-image-2508-15.png)  
The computation takes less than 2 minutes: the hypothesis is validated. The adapter can now be implemented with Redis.

The underlying message: **architecture is evolutionary**. It should not be put in place from the very start. Architecture is dynamic. Everything moves.

The application is made up of 2 systems that have to talk to each other. A JSON contract is defined between the dispatcher and the aggregator.
The contract is very explicit about units.  
Cyrille points out a typo in one of the fields: latency**y**\_ms with 2 letter y's

![JSON contract between the dispatcher and aggregator services](word-image-2508-16.png)

Renaming it would be possible, but the recommendation is to provide 2 fields in order to honor the contract.

![Example of a JSON contract with a renamed field and a backward compatibility field](word-image-2508-17.png)  
Another key: **you don't change a contract**. Once it is published, you have to stay on the same major version forever.
Contracts are forever. You must not break existing clients.

Cyrille reminds us of the tools that are useful in the age of AI:  
\- **Architectural Decision Records** (**ADR)**: template  
\- **ArchUnit**: try architecture tests

![ADR template for documenting architectural decisions](word-image-2508-18.png)

Cyrille suggests other keys to **constructive meetings**.  
Start by **time-boxing meetings**. Use a whiteboard, physical or digital.  
Alternate between individual thinking and team thinking:

1\. Everyone goes off on their own to think about the same problem  
2\. Everyone then comes back to explain their architecture. We try to depersonalize our solutions.
This exercise lets us learn from our colleagues and find out what they pay attention to.

**Remember**:

- **The system = the software + the people**
- **Baby steps**: we learn progressively, in small steps, quickly => reduces risk in a world full of uncertainty
- **Keep it simple**
- **Books**: all these attitudes that architecture requires have not changed in 30 years: coupling and cohesion, contracts, modularity, APIs...
  This learning lasts, so it is worth the effort. The books recommended by Cyrille will remain timeless.

![3 books recommended by Cyrille Martraire](word-image-2508-19.png)
