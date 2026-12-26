---
author: Antoine Rey
categories:
  - experience-report
thumbnail: azure-fundamentals-600x600-1.png
usePageBundles: true
date: "2020-02-08T18:35:40+00:00"
toc: true
summary: |-
  Delivered by a Microsoft trainer, the "Microsoft Azure Fundamentals" training course takes one day and prepares you for the
  **[AZ-900 "Microsoft Azure Fundamentals" certification](https://docs.microsoft.com/fr-fr/learn/certifications/exams/az-900)**.
  At the end of the course, each participant is given a voucher and encouraged to take the certification exam right away.

  The course is divided into 4 modules.
  The notes below helped me earn [my certification](https://www.youracclaim.com/earner/earned/badge/e18659c6-5f65-4efa-becd-c4293079ea4b)
  on the first try. I hope they will help you prepare for it. The keywords, concepts and product names to learn by heart are shown in red.

tags:
  - azure
  - cloud
title: Microsoft Azure Fundamentals certification
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2020/02/microsoft-azure-fundamentals-certification/

---
[![Microsoft Azure Fundamentals certification badge:left](azure-fundamentals-600x600-1.png)](https://www.youracclaim.com/earner/earned/badge/e18659c6-5f65-4efa-becd-c4293079ea4b)
Delivered by a Microsoft trainer, the "Microsoft Azure Fundamentals" training course takes one day and prepares you for the
**[AZ-900 "Microsoft Azure Fundamentals" certification](https://docs.microsoft.com/fr-fr/learn/certifications/exams/az-900)**.
At the end of the course, each participant is given a voucher and encouraged to take the certification exam right away.

The course is divided into 4 modules.
The notes below helped me earn [my certification](https://www.youracclaim.com/earner/earned/badge/e18659c6-5f65-4efa-becd-c4293079ea4b)
on the first try. I hope they will help you prepare for it. The keywords, concepts and product names to learn by heart are shown in red.

## AZ-900 certification

AZ-900 certification: a mandatory step before all the other Azure certifications (e.g. AZ-203: Developing Solutions for Microsoft Azure)
Duration: 1 hour
Passing score: >= 700 / 1000
Between 40 and 44 questions
First 5 to 7 questions: you cannot go back and change your answers
The exam is available in English, Chinese or Japanese.
To prepare for it, you can follow the ["Azure fundamentals" learning path.](https://docs.microsoft.com/fr-fr/learn/paths/azure-fundamentals/)

### Module 1 - Cloud concepts

Why: agility, scalability / elasticity, security, high availability (SLA), fault tolerance, on-demand self-service,
accessibility / global reach (accessible from anywhere), disaster recovery, customer latency capabilities,
cost control / predictive cost considerations

**Moving from the CapEx model to OpEx**

- CapEx: Capital Expenditure: a model based on capital / servers, a set of servers and Ops people => On-premises
- OpEx: Operational Expenditure: the cloud computing model. Customers no longer buy machines, they buy services

**Consumption-based model**
You only pay for what you use: pay-as-you-go: you pay for the services you consume. When you stop a VM, you still pay for the storage.
When scaling, you stop paying for the resources you no longer use.
In every model, responsibility is shared by both parties: Microsoft and the customer
Access to the Azure portal: [portal.azure.com](https://portal.azure.com/#home) **Comparison of cloud models**

- Public cloud:
  - Owned by the provider
  - Accessible from the Internet
- Microsoft's private cloud: Azure Stack
  - Supplied by the cloud provider
  - The physical security of the resources is managed by the customer
  - Not accessible from the Internet
  - Use case: heightened security needs (e.g. Ministry of Defense)
- Hybrid cloud:
  - Combination of public and private clouds
  - E.g. website on a public cloud and database on a private cloud
  - Customers manage security

In our trainer's experience, 90% of customers combine on-premises and cloud with several providers.

**Types of services**

Responsibilities:

- IaaS (VM): Microsoft manages the storage, the network and the hardware. The customer manages the OS and the applications
- PaaS (Azure Function or Azure Web App): Microsoft handles OS updates, the customer manages the data,
  the access rights (on-premises AD or Azure AD) and the application
- SaaS (Office 365): applications hosted in Azure that the customer has to configure: the admin must configure access to Outlook and Teams

### Module 2 - Core Azure services

**Regions**

A region = a collection of data centers
54 regions covering 140 countries

There is a data center and a region in France and in Germany (not the case in Belgium)

Recommendation: use the regions closest to the user because of network latency and **cost** **Region pairs**

Each region is paired with another region to provide failover in case of an outage (except Brazil).

**Geographies**

5 geographic areas

**Availability options**

- 99.9% SLA: single VM with Premium storage (managed by Microsoft)
- 99.95% SLA: create availability sets
- VM SLA: 99.99%: create availability zones

Availability sets: when you create a VM, a good practice is to create it in an availability set within the same data center to get:

- Update domains (UD): software updates
- Fault domains (FD): power supply issues, handles physical problems

Availability zones: protect you from a problem affecting a data center. You stay within the same region

**Resource groups**

- Used to organize projects. Unrelated to scalability
- Containers for resources (e.g. web app, VM, storage)
- Required when creating a resource
- A resource exists in only one resource group. You can move it from one resource group to another
- The resources of a group **can be created in different regions**. Useful when a service does not exist in your preferred region
- Lets you define permissions on a resource group: **Role Based Access Control** (RBAC). Permissions are defined through roles.
  A person has the same permissions on all the resources of the group

**Azure Resource Manager**

- Lets you deploy several identical resources simultaneously using an ARM template (in JSON format): to deploy 50 VMs,
  you deploy the template 50 times.
- Terraform lets you deploy the templates across multiple clouds
- Lets you automate the creation of resources
- Subscriptions: to work on Azure, you need an Azure account. This account is linked either to a work account or to a personal address.
  Under the Azure account, there are 1 or more subscriptions. The subscription covers the contractual side.
  Some customers have one subscription per department (e.g. finance, IT). It is used to manage billing.
  Each subscription is billed separately. The administrator manages the subscriptions.
- Management groups: Azure services that grant different permissions on different subscriptions

**Azure Compute**

- Virtual machines
- Virtual machine scale sets: VM scalability, lets you increase the number of VM instances.
  You define the conditions for increasing the number of instances based on CPU and/or RAM usage. This can be configured in the ARM template
- Function App: serverless, a piece of code executed with no server behind it, one piece of code per feature
  (e.g. sign-up, booking, payment, sending a confirmation email). A function's execution is triggered by an event (trigger).
  Example: a row added to a database. Event-based serverless architecture.
  Cost savings: a customer on the sign-up page will not use the booking feature.
- App Services: PaaS for hosting a web app in Azure
- Kubernetes Services
- Availability sets: availability, update domain, fault domain
- Disks

**Container services**

2 PaaS services:

- Azure Container Instances
- Azure Kubernetes Services (AKS)

**Azure network services**

- Azure Virtual Network (VNet): mandatory, enables communication between VMs, whether on-premises or in Azure.
  When you create a VM, you must place it in a VNet. A VNet contains subnets. By default, a VNet is created with one subnet.
  Security is provided by NSGs
- Azure Load Balancer: distributes the load and provides HA
- VPN Gateway: enables communication with on-premises
- Azure Application Gateway: manages the traffic of a web application
- Content Delivery Network: redirects users to the nearest storage point in order to serve them static resources (images, videos). Caching system

**Azure data categories**

- Structured data: schema, RDBMS
- Semi-structured data: NoSQL, key/value data
- Unstructured data: photos, videos

**Azure storage services**

- IaaS: for VMs, there are 2 options: Premium Storage (managed by Microsoft) or another one when migrating a VM (.vhd)

  - Disks: persistent disk for IaaS VMs. Options: SSD or not, lift and shift operations
  - Files: files shared over SMB and REST. Azure File Share. By default, 3 copies of the file in the same data center
- PaaS
  - Containers: unstructured data placed in blobs within a storage space. Several types of storage.
    The size of a storage account is limited (2 PiB in Europe and the US, 500 TiB elsewhere). The number of storage accounts is limited by the subscription.
    You can ask Azure Support to increase the number of storage accounts allowed for a subscription.
    - Block blobs: text or binary data (e.g. image, PDF)
    - Page blobs: random access files (e.g. VHD disks of VMs)
    - Append blobs: optimized for appending data (e.g. logs)
  - Tables: for NoSQL data, going to be removed from the Azure roadmap and replaced by Azure Cosmos DB
  - Queues: asynchronous message handling

The cost of a storage account is based on the storage capacity, the replication level (4 levels) and the access tier (hot, cold, archive)

**Azure database services**

- Azure Cosmos DB: globally distributed database. Latency is managed by Cosmos.
- Azure SQL Database: latency is managed manually through data duplication/synchronization.
  Database compatible with Microsoft SQL Server 2012
- Azure Database Migration: lets you migrate the schema and the data (e.g. SQL Server or Oracle) to Azure SQL Database

**Azure Marketplace**

- Applications developed by Microsoft partners or other companies
- The apps on the marketplace are validated by Microsoft.

**Internet of Things**

- Azure IoT Central: SaaS solution for building demos around IoT: data collection, monitoring, reporting.
- Azure IoT Hub: used to ingest data. Uses two-way communication between the IoT application and the devices.

**Big data and analytics**

- Azure SQL Data Warehouse: PaaS service for **parallel processing** of large volumes of data (TB and **petabytes**).
  Based on SQL Server. 99.99% SLA. Deployed on HP7 servers?
- Azure HDInsight: Azure's PaaS big data service, using open source frameworks such as Hadoop and Spark. Billed on compute and storage.
- Azure Data Lake Analytics: PaaS service developed by Microsoft for big data. Microsoft-specific language.

**Artificial intelligence**

- Azure Machine Learning service: PaaS environment for doing AI: developing algorithms, training, testing, deploying, managing
- Azure Machine Learning studio: collaborative environment that lets you drag and drop ready-made features
- Databricks: service used to prepare data for machine learning

**Serverless computing**

- Azure Functions: code running on event-based infrastructure. Handles the events itself.
- Azure Logic Apps: service used to automate and orchestrate tasks, BPM processes and workflows.
  Example: sending emails is a common feature. A piece of code used as a black box.
- Azure Event Grid: works hand in hand with Azure Logic Apps to route events between logic apps.

**DevOps**

- Azure DevOps Services: Microsoft's solution for collaborating on the JSON deployment template. Formerly TFS.
  Tools including Git repositories, Kanban boards and cloud-based load testing.
- Azure DevTest Labs: lets you quickly provision environments, usually for developers

**Azure App Service**

- Service for hosting a web application
- Supports several languages and frameworks: PHP, .NET, Ruby, Python and even Java
- DevOps optimization
- Global scale with high availability
- Connection to SaaS and on-premises platforms
- Application templates: WordPress,
- API and mobile features
- Serverless code

**Azure management tools**

- Azure portal
- Azure PowerShell: Windows shell used to create resources
- Azure Command-Line Interface (CLI): a different language from Azure Command-Line. Created in 2015 because PowerShell was not
  compatible with macOS. In 2020, both tools work on every OS: Windows, macOS... Beware, the two languages have different syntaxes.
- Azure Cloud Shell: installed directly in the portal. You can choose the language: PowerShell or Bash.
  On an iPhone, you can use the Azure portal or Cloud Shell
- Azure mobile app: iPhone or Android application
- Azure REST API: for developers

**Azure Advisor**

- Gives recommendations on HA, security, performance and cost.
- Identifies opportunities to reduce costs by stopping / deleting unused VMs

### Module 3 - Security, privacy

**Shared security**

Security shared by Microsoft and the customer

**Azure Firewall**

- Filters inbound and outbound traffic at the VNet level

**Network Security Groups (NSGs)**

- Used to secure VMs
- Component in which you declare security rules.
- Rules are defined at the NSG level. The NSG can be attached to the subnet. All the VMs in the subnet are protected.
  Recommendation: one NSG per subnet.

**Azure Distributed Denial of Service (DDoS) protection**

- Service enabled by default in Azure in basic mode
- Optionally, the "Standard service" mode provides an audit report

**Authentication and authorization**

- Authentication: checking that the person is in the directory
- Authorization: checking the permissions

**Azure Active Directory (AD)**

- Basic authentication feature
- Single sign-on (SSO)
- Application management: behind Office 365, there is an Azure AD. The administrator has given us the right to use Teams.
- B2B: lets 2 ADs communicate: Generali and a partner
- B2C: lets the user of a mobile application register in an AD specific to the app
- Device management: lets you use an AD for BYOD
- The AD Connect tool synchronizes the Azure AD and the on-premises AD

**Azure Multi-Factor Authentication (MFA)**

- Strengthens login / password authentication
- Azure: code sent to the user, phone call or application
- Available on the free LDAP

**Azure Security Center**

- Portal providing recommendations on the security of your resources (e.g. NSG configuration)

**Azure Key Vault**

- Used to store certificates, encryption keys and passwords

**Azure Advanced Threat Protection (Azure ATP)**

- Portal that detects threats targeting identities (Active Directory)
- Uses sensors
- Sends a weekly report by email

**Azure Policy**

- Enforcement of a company's policy
- The administrator sets up policies to restrict what can be done:
  - Ex. 1: a policy of only storing data in French data centers
  - Ex. 2: developers only work with PaaS services
  - Ex. 3: limiting user permissions

**Implementing Azure Policy**

- Create a policy definition -> assign the definition to resources -> review the evaluation effects
- Detects the resources that are not aligned with the policy

**Resource locks**

- 2 types of locks:
  - CanNotDelete: Read, Update (no deletion)
  - ReadOnly: Read

A lock can be applied to a subscription, a resource group or a resource. CanNotDelete is always set on the subscription.
It protects Azure resources from accidental deletion.

In Azure, the Admin role can be delegated or transferred

**Azure Blueprints**

- Lets you create a template of Azure policies to reuse it in other environments

**Subscription governance**

The subscription makes administrative tasks easier:

- Billing: one invoice generated per subscription
- Access control: role-based access control
- You can move resources from one subscription to another

**Tags**

- Metadata set on resources and resource groups
- Help you find your way around and manage **billing**
- Consist of a key/value pair
- Examples: owner:joe, environment:production, department:marketing

**Azure Monitor**

- Free service used to collect and analyze what is happening on all your resources (VMs or others)
- Each resource created has an Azure Monitor
- Activity Logs: Azure Monitor component providing logs of the actions performed on the machine: creation, update, configuration change...
- Keeps the machine's metrics: performance, consumption...

**Log Analytics**

Used in multi-cloud environments: Azure, AWS and on-premises.
This tool relies on the data reported by Azure Monitor.
In the other clouds, you need to add Log Analytics agents

**Azure Service Health**

- Service showing the health of Azure services. Problems coming from Microsoft, not from the customer's resources.
- Several components:
  - Azure Status: global overview of Azure
  - Service Health: personalized dashboard
  - Azure Resource Health: helps diagnose Azure problems

**Monitoring applications and services**

- Azure Application Insights: similar to Google Analytics, intended for web applications
- Azure Alerts: a good practice that should always be applied. Example: if there is a problem on a VM, you can send an email, stop a VM...:
  for the actions, you can use Logic Apps, Azure Functions or PowerShell
- Visualization: you can use Power BI (data visualization tool)

**Trust Center**

- Page independent of Azure that explains how privacy is managed

**Compliance terms and requirements**

- GDPR: European
- ISO: international

**Microsoft privacy statement**

Document signed by the customer and Microsoft

**Compliance Manager**

- Tool that gives a score to assess compliance
- Relies on Azure policies to calculate the scores

**Azure Government services**

- Part of Azure dedicated to American people and companies

**Azure China 21Vianet**

- Contracts are signed between 21Vianet and the customer. Azure cloud instance located in China

**Azure Information Protection**

- Used to encrypt emails

### Module 4 - Azure pricing and support

**Azure subscriptions**

- Example: one Azure subscription per environment: dev, test, production
- Makes billing and other administrative tasks easier

**Subscription offers**

- Several offers: Free, Pay-as-you-go, Enterprise Agreement, Student
- Free offer:
  - Free subscriptions have no SLA
  - Limited: $200 credit valid for the first 30 days and a limited quantity of free services for 12 months, not all services are available
  - Once you have used up this quota, the VM is blocked
- EA offer
  - Generali (an insurance company) is a tier 1 customer
  - Tier 2 customers go through partners (e.g. Capgemini)

**Management groups**

- Managing people's permissions on different subscriptions

**Purchasing Azure products and services**

- From a partner or directly from Microsoft
- Public IP addresses are not free

**Factors affecting costs**

- Resource type: storage is the cheapest service
- Services: partners set their own prices
- Location

**Zones for billing purposes**

- 90% of inbound traffic is free (e.g. on-premises VM -> VM in Azure)
- All outbound traffic is charged, and the price depends on the zone
  - Zone 1: West US, East US, West Europe and others => the cheapest zone
  - Zone 2:
  - Zone 3:
  - DE Zone 1: Germany => the most expensive

**Pricing calculator**

- Calculator for estimating the cost of a project
- The cost of a VM depends on several factors (e.g. OS, location...)

**Total cost of ownership calculator**

- Tool for estimating the migration of large workloads to Azure

**Minimizing costs**

Recommendations:

- Use Azure Advisor, which tells you how to reduce costs
- Use spending limits: e.g. $200 for the Free offer, fixed
- Use Azure Reservations: lets you reserve a VM for 1 or 3 years, which gives you a 35% discount. Offer restricted to tier 1 customers
- Choose low-cost locations and regions
- Use tags to identify low-cost resources

**Azure Cost Management**

- Tool built into Azure for tracking costs
- Available to tier 1 customers

**Support plan options**

- Basic support
- Developer support: trial and non-production **environments**: available by email from the Azure portal during business hours.
  Response within 8 hours
- Standard support: for production environments, contact by email and phone 24/7. Response within 2 hours.
- Professional Direct: direct applications. 24/7 support, response within 15 minutes by email or phone
- Premier support: like Professional Direct, with a CSA (architect)

**Alternative support channels**

- MSDN Azure forums
- Stack Overflow
- ...
- Knowledge center: knowledge base

**Service Level Agreement**

- 99.99%
- Refund to your bank account if the SLA is not met

**Composite SLAs**

- You multiply all the SLAs
- Project SLA: .9995 (web app) **x** .9999 (database) = 99.94%

**Public and private preview features**

- Private preview: resource available to some customers and/or a community (e.g. MVPs), Microsoft testers...
- Public preview: available to everyone, not recommended in production, no SLA. Beta version
- General Availability: final version

Azure updates lets you know when a resource reaches GA

**Postscript (December 2026)**: these notes date from February 2020 and several services have been renamed since then.
[Azure Active Directory is now called Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/new-name),
Azure Security Center has become Microsoft Defender for Cloud, and Azure ATP Microsoft Defender for Identity.
Prices, quotas and SLAs may also have changed: check them in the Azure documentation before taking the exam.
