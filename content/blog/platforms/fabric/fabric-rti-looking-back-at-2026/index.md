+++
date = '2026-12-31T11:08:40Z'
draft = false
title = "Fabric RTI: Looking back at 2026"
+++

December 31st, 2026. While I'm having my morning coffee and reflecting on this year, I thought it would be a good time to look back at some of the most interesting improvements we had in Microsoft Fabric Real-Time Intelligence (RTI).

RTI has been my main focus at Microsoft throughout 2026. Working closely with PMs, engineering teams, and Support Engineers, I had the opportunity to follow the evolution of RTI from different perspectives, from new feature development to the challenges customers face in real-world scenarios. Looking back at these past 12 months, I think there is something particularly interesting happening here.

Fabric is becoming not only a platform for analyzing real-time data but also a platform for building **event-driven** solutions.

Today, I want to share some of the improvements that caught my attention in 2026 :)

## 1. Business Events: From raw data to meaningful business signals

If I had to pick one of the most significant additions to Real-Time Intelligence in 2026, **Business Events** would certainly be at the top of my list.

When I first learned about Business Events, I must confess that I didn't immediately understand why I needed them.

Let's say I'm collecting temperature readings from thousands of refrigerators. If I want to trigger a notebook whenever a refrigerator operates above its acceptable temperature for more than 15 minutes, I can already achieve this using Eventstream and Activator. So, what exactly would Business Events bring to the table?

The point I was missing was that I was thinking about a specific action rather than a business occurrence that could be **relevant to multiple applications**.

Instead of configuring Activator to trigger a specific notebook, I could configure it to publish a business event called `RefrigeratorTemperatureExceeded`. The event communicates what happened without defining what should happen next.

The maintenance team could consume this event to create a maintenance request, another team could use it to trigger a notebook to investigate recurring equipment failures, and the operations team could analyze these events in Eventhouse.

More importantly, as new requirements emerge, additional consumers can subscribe to this event without requiring changes to the original publisher.

Once I understood this separation between publishers and consumers, the value of Business Events became much clearer to me.

With [Business Events reaching General Availability in September](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/fabric-september-2026-feature-summary/5325825#community-5325825-mcetoc_1k3kj91s5_49), and [native publishing and consumption through Eventstream reaching GA in November](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/publish-and-consume-business-events-with-eventstream-generally-available/5410767), Fabric now provides several interesting possibilities for building this type of architecture.

Notebooks, User Data Functions, Activator, and Eventstream can all participate as event publishers.

## 2. Real-Time Hub: More than a place to discover streams

Initially, one of the easiest ways to explain [Real-Time Hub](https://learn.microsoft.com/en-gb/fabric/real-time-hub/real-time-hub-overview) was to describe it as a central place to discover streaming data across Fabric.

Throughout 2026, we saw some interesting improvements that further extended this experience:

- [**Integration with Spark Notebooks**](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/bringing-together-fabric-real-time-intelligence-notebook-and-spark-structured-st/5172339)**:** Discover and consume streaming data directly from notebooks, with automatically generated PySpark code to get started with Spark Structured Streaming.    
- [**Discovery of Mirrored Database Change Feeds**](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/fabric-april-2026-feature-summary/5176490)**:** Discover supported mirrored databases with Change Data Feed enabled and connect them to Eventstream.    
- [**Capacity Overview Events (GA)**](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/capacity-overview-events-in-real-time-hub-generally-available/5356729)**:** Consume events related to capacity utilization and state changes, enabling proactive monitoring and automated responses.    
- [**Business Events (GA)**](https://learn.microsoft.com/en-us/fabric/real-time-hub/business-events-page)**:** Discover business events, explore their payloads, and configure publishers and consumers.    

I think this is an important aspect of Real-Time Hub's evolution: it is becoming not only a place to discover and consume external streaming data, but also a starting point for building solutions that monitor and react to what is happening within Fabric.

## 3. Eventstream: A more mature stream processing platform

We also had quite an interesting year for Eventstream, with several [Eventstream connectors](https://learn.microsoft.com/en-gb/fabric/real-time-intelligence/event-streams/add-manage-eventstream-sources) reached General Availability throughout 2026, including:

- Apache Kafka    
- Azure Service Bus    
- MongoDB CDC    
- SAP Datasphere    
- Mirrored Database Change Feed    

We also saw the introduction of an [Oracle Database CDC connector](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/add-source-oracle-database-change-data-capture) in Preview.

Coming from a database background, one of the additions I find particularly interesting is the integration between Fabric Mirroring and Eventstream.

With this integration, Eventstream can consume row-level changes directly from the Delta Change Data Feed of supported mirrored databases, eliminating the need to develop a custom solution to continuously check for changes and this opens interesting scenarios where database changes can directly drive analytics, alerts, etc.

You can find more details about this integration here: [Add Mirrored Database Change Feed source to an Eventstream](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/add-source-mirrored-database-change-feed).

### SQL-based stream processing

The [Eventstream SQL operator](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/process-events-using-sql-code-editor) reached General Availability in 2026.

Although I appreciate the simplicity of the no-code transformation experience, there are scenarios where expressing transformation logic in SQL is simply more convenient, especially for those of us who have spent years working with databases.

Filtering, aggregations, time windows, and routing logic can be implemented using SQL directly within an Eventstream.

### Event Schema Registry and Schema-aware Eventstreams

If you've been working with data integration for a while, you probably know the kind of headaches we can have when producers and consumers don't agree on the structure of the data :)

One important milestone in 2026 was the GA of the [Event Schema Registry](https://learn.microsoft.com/en-gb/fabric/real-time-intelligence/schema-sets/schema-registry-overview) in September.

By centrally defining event schemas, we can establish a common contract between publishers and consumers and reuse these schemas across Eventstreams and Business Events.

But things are not always that simple. In practice, a single stream may contain different types of events, different versions of the same schema, or even events without a predefined schema.

This is where [Schema-aware Eventstreams](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/schema-aware-eventstreams-overview), currently in Preview, come into play.

With this new experience, we can:

- Classify incoming events based on specific fields.    
- Process events with different schemas, including events without a predefined schema, within the same Eventstream.    
- Explore events using the improved data preview experience.    

I'm quite curious to see how this feature evolves in 2027, especially considering the challenges organizations face when dealing with different event structures and schema changes.

### Security and observability

Two areas that may not generate as much excitement during a product demonstration, but become extremely important once you move a solution into production.

During 2026, we saw significant improvements in these areas, including:

- [Connectivity to sources hosted in private networks/on-premises](https://learn.microsoft.com/en-gb/fabric/real-time-intelligence/event-streams/streaming-connector-private-network-support-guide).    
- [Custom Certificate Authority (CA) and mutual TLS support](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/fabric-april-2026-feature-summary/5176490).    
- [Workspace identity for Azure Event Hubs sources](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/add-source-azure-event-hubs) (Preview).    
- [Integration with Workspace Monitoring, including granular control over which Eventstreams generate monitoring telemetry](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/monitor-your-eventstreams-with-workspace-monitoring-%E2%80%94-now-with-per-eventstream-c/5331185) (Preview).    

When Workspace Monitoring and Eventstream activity logging are enabled, having access to historical performance metrics, errors, and node status information through KQL makes it much easier to understand what was happening when an issue occurred.

If you are running Eventstreams in your environment and haven't explored this capability yet, take a look at [how to enable Workspace Monitoring for Eventstreams](https://learn.microsoft.com/fabric/real-time-intelligence/event-streams/enable-fabric-workspace-monitoring).

## 4. Activator: Going beyond notifications

When explaining Activator, we often use simple examples, such as sending an email or a Teams message when a certain threshold is reached. While these are good examples to introduce the product, they don't really reflect everything we can do with it.

Throughout 2026, we saw several improvements that expanded the possibilities for automating workflows across Fabric.

Here are some that I would like to highlight:

- [**Additional Fabric item actions (GA)**](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/data-activator/activator-trigger-fabric-items)**:** Triggering Copy Jobs, Dataflows, and User Data Functions directly from Activator rules.    
- [**Passing parameter values to Fabric items (Preview)**](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/data-activator/activator-trigger-fabric-items)**:** Passing contextual information from Activator to the Fabric items it triggers.    
- [**Dynamic thresholds (GA)**](https://learn.microsoft.com/en-us/fabric/data-activator/data-activator-detection-conditions)**:** Using another object property as the threshold value instead of relying on a fixed value.    
- [**KQL and SQL query visibility (GA)**](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/fabric-september-2026-feature-summary/5325825)**:** Inspecting the underlying query associated with supported alerts directly from the Activator interface.       

Dynamic thresholds is a feature I particularly like. Going back to our refrigerator example, what if each refrigerator has a different acceptable temperature limit? Rather than creating multiple rules to accommodate these different thresholds, we can now create a single rule that evaluates each refrigerator's temperature against its own configured limit.

Combining these improvements with Business Events, I think Activator is becoming an increasingly important component when building event-driven solutions across Fabric.

## 5. A quick mention of Eventhouse and Real-Time Dashboards

Although I decided to focus this post on event processing and automation, it wouldn't be fair to finish a Real-Time Intelligence retrospective without mentioning some of the improvements on the analytical side.

Among the highlights we had in 2026:

- [New design and KPI capabilities in Real-Time Dashboards (GA)](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/build-clearer-more-expressive-real-time-dashboards-with-new-design-and-kpi-capab/5377578).    
- [Copilot-assisted dashboard creation and AI-native custom visual builder (Preview)](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/fabric-september-2026-feature-summary/5325825).
- [Entity diagrams for KQL databases](https://learn.microsoft.com/en-gb/fabric/real-time-intelligence/database-entity-diagram).    
- [Workspace Outbound Access Protection for Eventhouse](https://learn.microsoft.com/fabric/security/workspace-outbound-access-protection-eventhouse).    
- [Customer-managed encryption keys for Eventhouse](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/eventhouse-encryption).    

## Looking forward to 2027

Taking a quick look at the [public RTI roadmap](https://learn.microsoft.com/en-us/fabric/release-plan/real-time-intelligence), it seems we have another interesting year ahead of us.

Some of the improvements I'm particularly looking forward to include:

- General Availability of [Schema-aware Eventstreams](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/schema-aware-eventstreams-overview) and [DeltaFlow](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/delta-flow-output-transformation), both currently in Preview.    
- Further evolution of the [integration between Copy Job and Eventstream](https://learn.microsoft.com/en-us/fabric/data-factory/copy-job-eventstream), bringing batch and streaming workloads closer together.    
- Live delivery insights in Eventstream, providing better visibility into event delivery.    
- Workspace-level Business Continuity and Disaster Recovery for Eventstream.    

Well, that's enough RTI for one coffee. Time to get another one :)

Happy New Year, everyone! See you in 2027!

