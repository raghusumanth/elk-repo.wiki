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

To Verify configuration:
logstash -f logstashconfig.conf --config.test_and_exit

To enable automatic config reloading.
logstash -f logstashconfig.conf --config.reload.automatic


The geoip plugin configuration requires you to specify the name of the source field that contains the IP address to look up. In this example, the clientip field contains the IP address.

Since filters are evaluated in sequence, make sure that the geoip section is after the grok section of the configuration file and that both the grok and geoip sections are nested within the filter section.

The Logstash pipeline can index the data into an Elasticsearch cluster. 

output {
    elasticsearch {
        hosts => [ "localhost:9200" ]
    }
}




### How LogStash Works:
The Logstash event processing pipeline has three stages: inputs → filters → outputs. Inputs generate events, filters modify them, and outputs ship them elsewhere. Inputs and outputs support codecs that enable you to encode or decode the data as it enters or exits the pipeline without having to use a separate filter.

Input: file, syslog,redis, beats
Filters: grok, mutate, drop, clone, geoip etc
grok: parse and structure arbitrary text. Grok is currently the best way in Logstash to parse unstructured log data into something structured and queryable. With 120 patterns built-in to Logstash, it’s more than likely you’ll find one that meets your needs!
mutate: perform general transformations on event fields. You can rename, remove, replace, and modify fields in your events.
drop: drop an event completely, for example, debug events.
clone: make a copy of an event, possibly adding or removing fields.
geoip: add information about geographical location of IP addresses (also displays amazing charts in Kibana!)
Output: elasticsearch, file, graphite, statsd
Codecs: basically stream filters that can operate as part of an input or output.Codecs enable you to easily separate the transport of your messages from the serialization process. Popular codecs include json, msgpack, and plain (text).

json: encode or decode data in the JSON format.
multiline: merge multiple-line text events such as java exception and stacktrace messages into a single event.


### Execution Model:
The Logstash event processing pipeline coordinates the execution of inputs, filters, and outputs.

Each input stage in the Logstash pipeline runs in its own thread. Inputs write events to a central queue that is either in memory (default) or on disk. Each pipeline worker thread takes a batch of events off this queue, runs the batch of events through the configured filters, and then runs the filtered events through any outputs. The size of the batch and number of pipeline worker threads are configurable (see Tuning and Profiling Logstash Performance).

By default, Logstash uses in-memory bounded queues between pipeline stages (input → filter and filter → output) to buffer events. If Logstash terminates unsafely, any events that are stored in memory will be lost. To help prevent data loss, you can enable Logstash to persist in-flight events to disk. See Persistent Queues for more information.

### Processing Details:
Event orderingedit
By design and by default, Logstash does not guarantee event order. Reordering can occur in two places:

Events within a batch can be reordered during filter processing.
In-flight batches can be reordered when one or more batches are processed faster than others.
When maintaining event order is important, use a single worker and set pipeline.ordered ⇒ true. This approach ensures that batches are computed one-after-the-other, and that events maintain their order within the batch.

pipeline.ordered settingedit
The pipeline.ordered setting in logstash.yml gives you more control over event ordering for single worker pipelines.

auto automatically enables ordering if the pipeline.workers setting is also set to 1. true will enforce ordering on the pipeline and prevent logstash from starting if there are multiple workers. false will disable the processing required to preserve order. Ordering will not be guaranteed, but you save the processing cost required to preserve order.

Java pipeline initialization time
The Java pipeline initialization time appears in the startup logs at INFO level. Initialization time is the time it takes to compile the pipeline config and instantiate the compiled execution for all workers.

Reserved fields in Logstash eventsedit
Some fields in Logstash events are reserved, or are required to adhere to a certain shape. Using these fields can cause runtime exceptions when the event API or plugins encounter incompatible values.
@metadata: Java-based Plugin API: value is an org.logstash.ConvertedMap.

In serialized form (such as JSON): a key/value map where the keys must be strings and the values are not constrained to a particular type.
 @timestamp: An object holding representation of a specific moment in time, Java-based Plugin API: value is a java.time.Instant.In serialized form (such as JSON) or when setting with Event#set: an ISO8601-compliant String value is acceptable.

@version: A string, holding an integer value.

tags: An array of distinct strings

Logstash Configuration Files:
Logstash has two types of configuration files: pipeline configuration files, which define the Logstash processing pipeline, and settings files, which specify options that control Logstash startup and execution.




Settings Filesedit
The settings files are already defined in the Logstash installation. Logstash includes the following settings files:
logstash.yml, pipelines.yml, jvm.options, log4j2.properties, startup.options



Logging APIs:
Retrieve list of logging configurations:
http://localhost:9600/_node/logging?pretty

Updating logging levels without restarting logstash dynamically:
`curl -XPUT 'localhost:9600/_node/logging?pretty' -H 'Content-Type: application/json' -d'
{
    "logger.logstash.outputs.elasticsearch" : "DEBUG"
}`

To reset dynamic changes of logging: All logging levels will revert to the values specified in the log4j2.properties file.
`curl -XPUT 'localhost:9600/_node/logging/reset?pretty'`

Slowlog:  adds the ability to log when a specific  event takes an abnormal amount of time to make its way through the pipeline. 

What happens during a controlled shutdown:
Logstash performs several steps before it can safely shutdown. It mush:
Stop all input, filter and output plugins
Process all in-flight events
Terminate the Logstash process.

Following can affect the shutdown process:
An input plugin receiving data at slow pace.
A slow filter like a Ruby filter executing sleep(10000) or an Elasticsearch filter that is executing a very heavy query.
A disconnected output plugin that is waiting to reconnect to flush in-flight events.


Logstash has a stall detection mechanism that analyzes the behavior of the pipeline and plugins during shutdown. This mechanism produces periodic information about the count of inflight events in internal queues and a list of busy worker threads.

To enable Logstash to forcibly terminate in the case of a stalled shutdown, use the --pipeline.unsafe_shutdown flag when you start Logstash.


Unsafe shutdowns, force-kills of the Logstash process, or crashes of the Logstash process for any other reason may result in data loss (unless you’ve enabled Logstash to use persistent queues). Shut down Logstash safely whenever possible.


The persistent queue directory is self-contained and can be read by a new Logstash instance running the same pipeline. You can safely shut down the original Logstash instance, spin up a new instance, and set path.queue in the logstash.yml settings file to point to the original queue directory.
Keep in mind that only one Logstash instance can write to path.queue. You cannot have the original instance and the new instance writing to the queue at the same time.


