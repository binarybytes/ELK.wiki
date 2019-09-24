# Welcome to the ELK wiki!

![](https://www.guru99.com/images/tensorflow/082918_1504_ELKStackTut1.png)

**[E]lasticsearch (ES)** - like the google for searching data
* -optimizes searches
* -uses rest API to request the data
* -can use many diff databases
* -databases (e.g postgreSQL) are only used to store data

**[L]ogstash (LS)** - data processing pipeline + data enrichment
* -process logs and sends to ES
* -data processing pipeline
* -data is handled as events (log file entries, ecommerce orders, chat messages, etc)
* -events are then processed by LS + shipped off to other destinations (ES, kafka queue, email message, HTTP endpoint, etc)
* -LS pipeline has 3 stages:
1. `inputs: can make use of a "plugin"  (e.g, a file, LS will read events from a file, sending events over HTTP, look up rows in a relational database, listen to a kafka queue, etc)`

1. `filters: all about processing events; can parse CSV, XML, JSON format + data enrichment (looking up IP and resolving geolocation or look up data in a relational database)`

1. `outputs (stashes): where events are sent. `

* -in a nutshell, LS receives events from 1 or more inputs, processes events, and sends them to stashes-
* -scalability > horizontally
* -designed in proprietart markup format similar to JSON
* -NOT only a markup language as we can add conditional statements and make a pipeline dynamic


**e.g  1: processing access logs from a web server**

![pic1](https://user-images.githubusercontent.com/31395956/65475363-50be2f00-de4d-11e9-8256-a52ea61d0c68.png)

we can instruct LS to process to read the access log, line by line, and process each line as an event.
there is an input plugin we can use called "file".
However, we can use a tool named **Beats** which is better designed for this task.

once LS has received a line, we can process it.

a line from an access log, has various pieces in it. BUT LS just receives the line as a **text string**.


so, we need to parse this text string to make sense of it (_structuring this unstructured data_)

We can do this buy writing a **Grok** pattern. This is like a **Regex** (regular expressions)

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR52EV6AttLFuQP4zWmzw6M8S2o9jSVFGkba57CDEORWTBG3d_tmg)

This helps _match pieces of text_, and store them within fields.

This means we can have a unique field for the status code, request path, the IP address, etc.

![](https://static-www.elastic.co/v3/assets/bltefdd0b53724fa2ce/bltd908f368097df15a/5d0d59ed970556dd5800ed8b/diagram-logstash-filters.svg)


This is great because we don't want to send a long text string off to the stashes!

**[K]ibana (KBN)**
* -used for visualizations and dashboards,
* metrics, KPIs
* -calls the data using rest API 


