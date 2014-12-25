## What is it?

A distributed tracing Akka extension based on Twitter's [Zipkin](http://twitter.github.io/zipkin/), which can be used as performance diagnostics and debugging tool.

It allows you to:
- trace call hierarchies inside an actor system;
- debug request processing pipelines (you can log to traces, annotate them with custom key-value pairs);
- see dependencies between derived requests and their contribution to resulting response time;
- find and analyse slowest requests in your system.

Distributed tracing approach used by Zipkin synergise with akka-remote and akka-cluster. Extension provides integration with [Play framework](https://github.com/levkhomich/akka-tracing/wiki/Play-integration) and [Spray toolkit](https://github.com/levkhomich/akka-tracing/wiki/Spray-integration).


It is better to see once:

[![trace example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/timeline.png)](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/timeline.png)


## 0.4 changes

**New features**

* Play framework support (and [activator template](http://typesafe.com/activator/template/activator-play-tracing) to demonstrate it);
* tracing flags support;
* `akka.pattern.ask` wrapper to simplify ask tracing;
* collector unavailability handling preventing excessive memory usage.

**Improvements**

* reusable thrift transport to reduce GC overhead;
* better interoperation with spray-json formats;
* improved test coverage;
* improved error handling and reporting;
* now extension doesn't produce any (internal messaging) overhead if disabled;
* improved automated http request annotating in Play and Spray integration modules;
* [bug fixes](https://github.com/levkhomich/akka-tracing/issues?labels=bug&milestone=4&page=1&state=closed).