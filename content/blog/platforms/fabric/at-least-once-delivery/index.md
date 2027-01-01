+++
date = '2027-01-01T22:51:35Z'
draft = false
title = "At-least-once delivery: I love an optimistic name!"
+++

I have to admit that I love some of the optimistic names we use in the technology industry.

We have _SQL Server **Always On**_, which may occasionally be off. We have _Serverless_, which still runs on servers. And those of us coming from the SQL Server world probably remember discovering that _NOLOCK_ doesn't actually mean no locks! LOL

Today, I want to talk about another one of my favorites: **At-least-once delivery**, a term you will find in the [Fabric Eventstream doc](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/overview).

It sounds reassuring, right? But there is a small detail that you, as a data engineer, should be aware of: **the same event may be delivered more than once**.

Would something like **"Duplicates may occur"** be more explicit? Probably. Not as charming, though :)

Imagine an event representing a €100 sale. Your Eventstream delivers the event to its destination, but a failure results in a retry. The same event is delivered again, and your dashboard now shows €200 in sales. Good news for the sales team, perhaps. Not so good for the data engineering team.

To be fair, we can't blame an Eventstream PM for this one. The terminology has been around for decades. Apache Kafka uses it, and even the [MQTT 3.1 specification from 2010](https://public.dhe.ibm.com/software/dw/webservices/ws-mqtt/mqtt-v3r1.html) already described this delivery model.

And there is a good reason for the name: **it describes what the system aims to guarantee**, rather than the potential side effect. Retrying delivery to avoid losing an event can result in duplicates.

So... if you're still looking for a New Year's resolution for 2027, here's a suggestion: don't assume how a feature works just because its name sounds intuitive. Take a few minutes to check the product documentation, and design your solution accordingly. Your future self will thank you. :)

For this particular **at-least-once delivery** case, think about event deduplication and idempotent processing before your pipeline goes into production.

Happy New Year!
