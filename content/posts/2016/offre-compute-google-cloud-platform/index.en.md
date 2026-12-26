---
author: Antoine Rey
categories:
  - conference
date: "2016-07-04T17:09:05+00:00"
toc: true
thumbnail: logo-google-cloud.webp
featureImage: Didier-Girard-à-la-formation-Google.jpg
featureImageAlt: "Didier Girard at the Google training course"
usePageBundles: true
summary: |-
  I had the opportunity to attend an introductory day on Google's **Cloud** platform.
  Held at Google's Paris offices, this one-day training course was led by **Didier Girard**, Google Developer Expert and Deputy CEO of Sfeir.
  It was a chance to discover the diversity of the services offered by the **Google Cloud Platform** and to compare them with the better-publicized ones
  from other web giants such as Amazon (AWS) and Microsoft (Azure).

  The broad range of Google Cloud Platform services is divided into 4 offerings:

  - **Compute**: App Engine, Container Engine, Compute Engine
  - **Storage**: Bigtable, Cloud Storage, Cloud SQL, Cloud Datastore
  - **Big Data**: BigQuery, Pub/Sub, Dataflow, Dataproc, Datalab
  - **Machine Learning**: Vision API, Machine Learning, Speech API, Translate API

  This article will focus on the **Compute offering**. But before going any further, let's pause for a moment on
  one of the strengths of Google's Cloud platform: its infrastructure.

  ![Didier Girard at the Google training course](/2016/07/offre-compute-google-cloud-platform/Didier-Girard-à-la-formation-Google.jpg)
tags:
  - cloud
  - docker
  - google
title: The Google Cloud Platform Compute offering
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2016/07/google-cloud-platform-compute-offering/

---
I had the opportunity to attend an introductory day on Google's **Cloud** platform.
Held at Google's Paris offices, this one-day training course was led by **Didier Girard**, Google Developer Expert and Deputy CEO of Sfeir.
It was a chance to discover the diversity of the services offered by the **Google Cloud Platform** and to compare them with the better-publicized ones
from other web giants such as Amazon (AWS) and Microsoft (Azure).

The broad range of Google Cloud Platform services is divided into 4 offerings:

- Compute: App Engine, Container Engine, Compute Engine
- Storage: Bigtable, Cloud Storage, Cloud SQL, Cloud Datastore
- Big Data: BigQuery, Pub/Sub, Dataflow, Dataproc, Datalab
- Machine Learning: Vision API, Machine Learning, Speech API, Translate API

This article will focus on the **Compute offering**. But before going any further, let's pause for a moment on
one of the strengths of Google's Cloud platform: its infrastructure.

## Google's infrastructure

Although Docker put containerization technology in the spotlight 2 years ago, Google has very long experience in this field.
For example, Google App Engine has been based on **containers** since the beginning. Google does not use VMs.
Google also has undeniable expertise in managing containers at scale.
In its data centers, 2 billion containers are stopped and started every week.
Drawing on its internal system, [Borg](https://www.quora.com/What-is-Borg-at-Google), Google has in fact open sourced
the [**Kubernetes**](http://kubernetes.io/) container orchestration system.

Google's technical infrastructure is one of the most powerful in the world. It rests on 3 pillars:

1. **Data Center**: among Cloud providers, Google does not have the most data centers. But it is going to drastically step up their construction.
   By the end of 2017, Google will open more than 10 new regions. A data center is planned in France for 2018.
   Since 2015, the 2 infrastructures, internal and external, have been converging.
   So your application deployed on Google's Cloud will run on the same machines as, for example, Google Docs.
   Only Gmail will keep running on an internal infrastructure.
2. **Backbone**: since 2008, Google has been co-financing the deployment of the Internet network across the planet.
   All of Google's data centers are connected by optical fiber.
3. **Edge Caching**: for its services, Google needs many "points of presence".
   Cache systems are set up at the points of presence (this is a CDN). This cache is available free of charge on App Engine and Compute Engine.

Finally, Google's Cloud infrastructure is divided into **zones** (one data center) and **regions** (several zones).

Google's Compute offering brings together 3 services that let you deploy your applications on Google's Cloud:

1. App Engine
2. Container Engine
3. Compute Engine

## Google App Engine

**Google App Engine** (GAE) is a highly scalable platform dedicated to web applications, games and mobile application backends.
Didier started beta testing it in 2008, and mentioned several references:

1. **A bon entendeur** (roughly "a word to the wise"): developed by Didier, this Android application that detects danger zones
   reached 1 million downloads and peaks of 10,000 simultaneous users. Under heavy load, it costs only $2 a month.
2. **Snapchat**: its backend runs on App Engine. In 2015, out of 20 people, they had no Ops. Technically, Google's Ops do the job.
   Today, Snapchat has more users than Twitter.
3. **Conférence des évêques de France** (the French Bishops' Conference): every year, on December 24 between noon and 4 pm,
   traffic on their site for looking up Mass times is multiplied by 100.
   Economically, migrating to GAE was far more cost-effective ($30 a month) than renting 100 machines.
4. **Google Street Art**: featured on the Google Search home page, the website has to support 50 million visitors in 24 hours.
   For high-traffic applications, Didier points out that you need to check the quotas of all the APIs used
   (e.g. an exemption is needed for Google Maps, which is limited to 1)
5. A customer with a worldwide presence and lots of micro-apps (e.g. expense reports).
   For response time reasons, these applications must be deployed in several data centers.
   The development cost of the migration to Google Apps is expected to pay for itself within 2 years.
   The ROI is very high because **28 hours of CPU per day are free**.

Didier points out that it is **difficult to port an existing application to App Engine**.
If the application is not designed for this type of architecture, the cost will be prohibitive.
To the question _"Why isn't GAE used more?"_, Didier answers that Google App Engine is too far ahead of its time
and suffers from a vocabulary problem (e.g. instance vs container).

Natively, Google App Engine offers **4 managed runtimes**: Python 2.7, Java 7, Go and PHP. Didier shares some feedback on the first 3:

- **Python**: fast to start but slow to execute. Good for web applications with caching.
- **Java**: slow to start, but fast to execute. Instances can be pre-warmed to absorb traffic.
- **Go**: the best of both worlds: it starts and runs fast. Uber's geolocation service was rewritten in Go.
  To give you an idea, Go can consume 10 times less than Python.

Using one of these 4 runtimes gives you pre-warmed runtimes that can quickly absorb the load.
During a demo, a Go application was put online in a few ms.
**Version history** is one of GAE's flagship features: up to 10 versions of the same application are kept.
All versions can be used through dedicated URLs. GAE offers traffic splitting. For example, 3% of the traffic goes to a new version.
This lets you measure the business impact. Of course, logs are split by version.

Didier makes us aware that GAE takes a very purist approach to the Cloud. As a result, writing to the filesystem is forbidden.
And there are no web sessions. You need to use storage solutions. Moreover, installing third-party libraries on the OS is forbidden.
To overcome these limitations, you can use **Flexible Machines**.
They replace Managed VMs and let you create your own containers with a `Dockerfile`. This makes it possible to run a **Java 8** application in GAE.
This customization comes at a cost: a Flexible Machine is priced like a Compute Engine instance.

## Google Container Engine

Halfway between IaaS and PaaS, **Google Container Engine** lets you run your own Docker containers on Google's infrastructure.
Container Engine is, in a way, the managed version of **Kubernetes**.

Using Container Engine requires knowing the following architecture concepts:

- **Container**: the basic unit
- **Pod**: a coherent set of containers. This is what you work with in Kubernetes. A pod is not public.
  You can expose it through a service (mapping a port to a pod).
- **Node**: a Google Compute Engine instance
- **Master**: supervises the operation of the nodes
- **Replication Controller**: from a pod template, this controller can create pods to absorb the load.

Note that Google lets you host **private Docker images** through its **Google Container Registry**.

## Google Compute

**Google Compute** is Google's **IaaS** (virtual machines) solution. Machines are custom-built:

- CPU
- Boot image, either preinstalled (Ubuntu, Windows ...) or customized
- Preemptible or not: Google can take it back from you at any time in exchange for a better price.
- Disk size (64 TB max) and type: Standard, SSD, local SSD
- Deletion or not of the boot disk along with the instance. This feature was used during a demo to create an image of the disk with an Apache server installed
- Disk shareable between several machines

There are many features:

- Snapshots (disk versioning)
- Hot disk resizing
- Startup scripts (file hosted on Cloud Storage)
- Auto-scaling
- Per-minute billing (from the 10th minute).

On the **network** side, you can create/manage VPN, DNS, Load Balancing (HTTP, UDP, TCP), CDN and fiber interconnection with the Google data center.
Everything is there to recreate your network infrastructure in Google's data centers.

Finally, Compute Engine comes with tools:

- **Cloud Functions**: small pieces of JS code (running on Node.js)
- **Stackdriver**: monitoring dashboards for the Google and Amazon Clouds
- **Source Repositories**: Git repository, debugging in production to retrieve variable values.

## Conclusion

I had already [tested and enjoyed Google App Engine in 2012](/en/2012/04/introduction-to-google-app-engine-at-devoxx/),
so this training course was mostly a chance for me to discover the other services of the Compute offering.
Based on Docker, Flexible Machine and Container Engine are my favorites.

One topic I have not covered, but which is crucial for decision makers: the platform's pricing.
Note that there is **no specific contract**. Prices are public. Discounts apply automatically.
Of course, the further you go down towards custom and dedicated resources, the higher the prices.
Conversely, the more you use Google's managed services, the lower the bill, the simpler the platform is to use (fewer Ops) and the easier it is to scale.

Finally, products such as App Engine and BigQuery allow a company to go **serverless**. No need to worry about servers.

![Google Cloud logo](logo-google-cloud.webp)
