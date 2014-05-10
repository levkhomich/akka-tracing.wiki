## What is it?

It is an Akka distributed tracing extension which can be used as performance diagnostics and debugging tool. Distributed nature of Twitter's [Zipkin](http://twitter.github.io/zipkin/) (which it is based on) provides synergy with akka-remote and akka-cluster. Extension [integrates with Spray toolkit](https://github.com/levkhomich/akka-tracing/wiki/Spray-integration) and Finagle services.

Sampled traces can contain not only timing info, but custom annotations and key-value pairs, which, in turn, can be used as filtering parameters in Zipkin's Web UI. It's better to see once:

![trace example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/timeline.png)
![annotations example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/annotations.png)

Navigate to [Zipkin online demo](http://zipkin.io) to see it in action.

If you want to see actual code, [project's activator template](https://github.com/levkhomich/activator-akka-tracing) is a good starting point. It setups local Zipkin infrastructure and demonstrates common use cases.

