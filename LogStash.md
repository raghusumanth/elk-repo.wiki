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

Configuring Logstashedit
To configure Logstash, you create a config file that specifies which plugins you want to use and settings for each plugin. You can reference event fields in a configuration and use conditionals to process events when they meet certain criteria. When you run logstash, you use the -f to specify your config file.

Logstash reads the specified configuration file and outputs to both Elasticsearch and stdout. Note that if you see a message in stdout that reads "Elasticsearch Unreachable" that you will need to make sure Elasticsearch is installed and up and reachable on port 9200. Before we move on to some more complex examples, let’s take a closer look at what’s in a config file.

Structure of a Config File:
A Logstash config file has a separate section for each type of plugin you want to add to the event processing pipeline. For example:

`# This is a comment. You should use comments to describe
# parts of your configuration.
input {
  ...
}

filter {
  ...
}

output {
  ...
}`

Each section contains the configuration options for one or more plugins. If you specify multiple filters, they are applied in the order of their appearance in the configuration file.


### Plugin Configuration:
The configuration of a plugin consists of the plugin name followed by a block of settings for that plugin.
`input {
  file {
    path => "/var/log/messages"
    type => "syslog"
  }

  file {
    path => "/var/log/apache/access.log"
    type => "apache"
  }
}`

Value Typesedit
A plugin can require that the value for a setting be a certain type, such as boolean, list, or hash. The following value types are supported.


Arrayedit
This type is now mostly deprecated in favor of using a standard type like string with the plugin defining the :list => true property for better type checking. It is still needed to handle lists of hashes or mixed types where type checking is not desired.

Example:

  users => [ {id => 1, name => bob}, {id => 2, name => jane} ]
Listsedit
Not a type in and of itself, but a property types can have. This makes it possible to type check multiple values. Plugin authors can enable list checking by specifying :list => true when declaring an argument.

Example:

  path => [ "/var/log/messages", "/var/log/*.log" ]
  uris => [ "http://elastic.co", "http://example.net" ]
This example configures path, which is a string to be a list that contains an element for each of the three strings. It also will configure the uris parameter to be a list of URIs, failing if any of the URIs provided are not valid.

Booleanedit
A boolean must be either true or false. Note that the true and false keywords are not enclosed in quotes.

Example:

  ssl_enable => true
Bytesedit
A bytes field is a string field that represents a valid unit of bytes. It is a convenient way to declare specific sizes in your plugin options. Both SI (k M G T P E Z Y) and Binary (Ki Mi Gi Ti Pi Ei Zi Yi) units are supported. Binary units are in base-1024 and SI units are in base-1000. This field is case-insensitive and accepts space between the value and the unit. If no unit is specified, the integer string represents the number of bytes.

Examples:

  my_bytes => "1113"   # 1113 bytes
  my_bytes => "10MiB"  # 10485760 bytes
  my_bytes => "100kib" # 102400 bytes
  my_bytes => "180 mb" # 180000000 bytes
Codecedit
A codec is the name of Logstash codec used to represent the data. Codecs can be used in both inputs and outputs.

Input codecs provide a convenient way to decode your data before it enters the input. Output codecs provide a convenient way to encode your data before it leaves the output. Using an input or output codec eliminates the need for a separate filter in your Logstash pipeline.

A list of available codecs can be found at the Codec Plugins page.

Example:

  codec => "json"
Hashedit
A hash is a collection of key value pairs specified in the format "field1" => "value1". Note that multiple key value entries are separated by spaces rather than commas.

Example:

match => {
  "field1" => "value1"
  "field2" => "value2"
  ...
}
# or as a single line. No commas between entries:
match => { "field1" => "value1" "field2" => "value2" }
Numberedit
Numbers must be valid numeric values (floating point or integer).

Example:

  port => 33
Passwordedit
A password is a string with a single value that is not logged or printed.

Example:

  my_password => "password"
URIedit
A URI can be anything from a full URL like http://elastic.co/ to a simple identifier like foobar. If the URI contains a password such as http://user:pass@example.net the password portion of the URI will not be logged or printed.

Example:

  my_uri => "http://foo:bar@example.net"
Pathedit
A path is a string that represents a valid operating system path.

Example:

  my_path => "/tmp/logstash"
Stringedit
A string must be a single character sequence. Note that string values are enclosed in quotes, either double or single.

Escape Sequencesedit
By default, escape sequences are not enabled. If you wish to use escape sequences in quoted strings, you will need to set config.support_escapes: true in your logstash.yml. When true, quoted strings (double and single) will have this transformation:
\r , \n, \t ,\\ , \" , \'


Commentsedit
Comments are the same as in perl, ruby, and python. A comment starts with a # character, and does not need to be at the beginning of a line. 

Accessing Event Data and Fields in the Configurationedit
The logstash agent is a processing pipeline with 3 stages: inputs → filters → outputs. Inputs generate events, filters modify them, outputs ship them elsewhere.

All events have properties. For example, an apache access log would have things like status code (200, 404), request path ("/", "index.html"), HTTP verb (GET, POST), client IP address, etc. Logstash calls these properties "fields."

Some of the configuration options in Logstash require the existence of fields in order to function. Because inputs generate events, there are no fields to evaluate within the input block—​they do not exist yet!

Because of their dependency on events and fields, the following configuration options will only work within filter and output blocks.

Field References: The basic syntax to access a field is [fieldname]. If you are referring to a top-level field, you can omit the [] and simply use fieldname. To refer to a nested field, you specify the full path to that field: [top-level field][nested field].
For example, the following event has five top-level fields (agent, ip, request, response, ua) and three nested fields (status, bytes, os).
`{
  "agent": "Mozilla/5.0 (compatible; MSIE 9.0)",
  "ip": "192.168.24.44",
  "request": "/index.html"
  "response": {
    "status": 200,
    "bytes": 52353
  },
  "ua": {
    "os": "Windows 7"
  }
}`
To reference the os field, you specify [ua][os]. To reference a top-level field such as request, you can simply specify the field name.
sprintf formatedit
The field reference format is also used in what Logstash calls sprintf format. This format enables you to refer to field values from within other strings. For example, the statsd output has an increment setting that enables you to keep a count of apache logs by status code:
`output {
  statsd {
    increment => "apache.%{[response][status]}"
  }
}`


Similarly, you can convert the timestamp in the @timestamp field into a string. Instead of specifying a field name inside the curly braces, use the +FORMAT syntax where FORMAT is a time format.

For example, if you want to use the file output to write to logs based on the event’s date and hour and the type field:

`output {
  file {
    path => "/var/log/%{type}.%{+yyyy.MM.dd.HH}"
  }
}`

Conditionalsedit
Sometimes you only want to filter or output an event under certain conditions. For that, you can use a conditional.

Conditionals in Logstash look and act the same way they do in programming languages. Conditionals support if, else if and else statements and can be nested.

`if EXPRESSION {
  ...
} else if EXPRESSION {
  ...
} else {
  ...
}`

You can use the following comparison operators:

equality: ==, !=, <, >, <=, >=
regexp: =~, !~ (checks a pattern on the right against a string value on the left)
inclusion: in, not in
The supported boolean operators are:

and, or, nand, xor
The supported unary operators are:

!

Expressions can be long and complex. Expressions can contain other expressions, you can negate expressions with !, and you can group them with parentheses (...).

For example, the following conditional uses the mutate filter to remove the field secret if the field action has a value of login:

`filter {`
  `if [action] == "login" {`
    `mutate { remove_field => "secret" }`
  `}`
`}`

You can specify multiple expressions in a single condition:

output {
  # Send production errors to pagerduty
  if [loglevel] == "ERROR" and [deployment] == "production" {
    pagerduty {
    ...
    }
  }
}

You can use the in operator to test whether a field contains a specific string, key, or list element. Note that the semantic meaning of in can vary, based on the target type. For example, when applied to a string. in means "is a substring of". When applied to a collection type, in means "collection contains the exact value".


filter {
  if [foo] in [foobar] {
    mutate { add_tag => "field in field" }
  }
  if [foo] in "foo" {
    mutate { add_tag => "field in string" }
  }
  if "hello" in [greeting] {
    mutate { add_tag => "string in field" }
  }
  if [foo] in ["hello", "world", "foo"] {
    mutate { add_tag => "field in list" }
  }
  if [missing] in [alsomissing] {
    mutate { add_tag => "shouldnotexist" }
  }
  if !("foo" in ["hello", "world"]) {
    mutate { add_tag => "shouldexist" }
  }
}










