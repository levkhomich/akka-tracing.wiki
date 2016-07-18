## What is it?

A distributed tracing Akka extension based on Twitter's [Zipkin](http://twitter.github.io/zipkin/), which can be used as performance diagnostics and debugging tool.

It allows you to:
- trace call hierarchies inside an actor system;
- debug request processing pipelines (you can log to traces, annotate them with custom key-value pairs);
- see dependencies between derived requests and their contribution to resulting response time;
- find and analyse slowest requests in your system.

Distributed tracing approach used by Zipkin synergise with akka-remote and akka-cluster. Extension provides integration with [Akka HTTP](https://github.com/levkhomich/akka-tracing/wiki/Akka-HTTP-integration), [Play framework](https://github.com/levkhomich/akka-tracing/wiki/Play-integration) and [Spray toolkit](https://github.com/levkhomich/akka-tracing/wiki/Spray-integration).

It is better to see once:

[![trace example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/timeline.png)](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/timeline.png)

## Getting started

Project's activator templates are the good starting points:
- [Akka Tracing](http://typesafe.com/activator/template/activator-akka-tracing) - shows general features, Java API and Spray integration;
- [Play Tracing](http://typesafe.com/activator/template/activator-play-tracing) - demonstrates Play framework integration.