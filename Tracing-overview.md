The main feature of tracing is ability to record "logs" attached to incoming request. Requests can form hierarchies: for example when you split processing into two pipelines which work independently, or you delegate some part of processing to underlying service. Such request hierarchy is represented in Zipkin by a trace, where each request has it's own span, or a bar on time diagram:

[![trace example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/timeline.png)](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/timeline.png)

You can see any "logs" written to a specific span by clicking on it:

[![annotations example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/annotations.png)](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/annotations.png)


These "logs" are called basic and binary annotations in terms of Zipkin. Basic annotations contain timestamp and description and can be displayed on a timeline. Binary annotations are key-value pairs attached to trace itself. 

### Sampling

Before each trace is created, incoming request needs to pass sampling phase. This mechanism allows to trace only some part of requests reducing overhead when used in production environment. Sample rate can be set using application config (see [[Instrumentation]]).

Another way of sampling is using trace propagation mechanism. Basically, you can pass [tracing headers](http://zipkin.io/pages/instrumenting.html#communicating-trace-information) from external system to initiate (or continue, if it was already started) tracing.


### Submitting

All tracing data are stored on host system until tracing extension is notified that corresponding incoming request processing was finished, or if submit timeout occurs. Any annotations written to already submitted trace are lost.