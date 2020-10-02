Welcome to the LogStash wiki!

Logstash is an open source data collection engine with real-time pipelining capabilities. Any type of event can be enriched and transformed with a broad array of input, filter, and output plugins, with many native codecs further simplifying the ingestion process. Logstash accelerates your insights by harnessing a greater volume and variety of data.

Horizontally scalable data processing pipeline with strong Elasticsearch and Kibana synergy
Pluggable pipeline architecture :Mix, match, and orchestrate different inputs, filters, and outputs to play in pipeline harmony. Over 200 plugins available, plus the flexibility of creating and contributing your own.
Easily ingest a multitude of web logs like Apache, and application logs like log4j for Java
Capture many other log formats like syslog, networking and firewall logs, and more
Enjoy complementary secure log forwarding capabilities with Filebeat.
Collect metrics from Ganglia, collectd, NetFlow, JMX, and many other infrastructure and application platforms over TCP and UDP
Transform HTTP requests into events

Consume from web service firehoses like Twitter for social sentiment analysis
Webhook support for GitHub, HipChat, JIRA, and countless other applications
Enables many Watcher alerting use cases

Create events by polling HTTP endpoints on demand

Universally capture health, performance, metrics, and other types of data from web application interfaces
Perfect for scenarios where the control of polling is preferred over receiving


Better understand your data from any relational database or NoSQL store with a JDBC interface
Unify diverse data streams from messaging queues like Apache Kafka, RabbitMQ, and Amazon SQS

Logstash is the common event collection backbone for ingestion of data shipped from mobile devices to intelligent homes, connected vehicles, healthcare sensors, and many other industry specific applications.


Clean and transform your data during ingestion to gain near real-time insights immediately at index or output time. Logstash comes out-of-box with many aggregations and mutations along with pattern matching, geo mapping, and dynamic lookup capabilities.

Grok is the bread and butter of Logstash filters and is used ubiquitously to derive structure out of unstructured data. Enjoy a wealth of integrated patterns aimed to help quickly resolve web, systems, networking, and other types of event formats.
Expand your horizons by deciphering geo coordinates from IP addresses, normalizing date complexity, simplifying key-value pairs and CSV data, fingerprinting(anonymizing) sensitive information, and further enriching your data with local lookups or Elasticsearch queries.
Codecs are often used to ease the processing of common event structures like JSON and multiline events.


Choose Your Stashedit
Route your data where it matters most. Unlock various downstream analytical and operational use cases by storing, analyzing, and taking action on your data.

Analysis

Elasticsearch
Data stores such as MongoDB and Riak
Archiving

HDFS
S3
Monitoring

Nagios
Ganglia
Zabbix
Graphite
Datadog
CloudWatch
Alerting

Watcher with Elasticsearch
Email
Pagerduty
IRC
SNS


Stashing Your First Event
First, let’s test your Logstash installation by running the most basic Logstash pipeline.

A Logstash pipeline has two required elements, input and output, and one optional element, filter. The input plugins consume data from a source, the filter plugins modify the data as you specify, and the output plugins write the data to a destination.

`bin/logstash -e input { stdin { } } output { stdout {} }`


The -e flag enables you to specify a configuration directly from the command line. Specifying configurations at the command line lets you quickly test configurations without having to edit a file between iterations. The pipeline in the example takes input from the standard input, stdin, and moves that input to the standard output, stdout, in a structured format.
Logstash adds timestamp and IP address information to the message. 

The Filebeat client is a lightweight, resource-friendly tool that collects logs from files on the server and forwards these logs to your Logstash instance for processing. Filebeat is designed for reliability and low latency. Filebeat has a light resource footprint on the host machine, and the Beats input plugin minimizes the resource demands on the Logstash instance.

to get list of plugins installed with logstash:
`logstash-plugin list`



